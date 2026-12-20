# Plan de réalisation du plugin cuke

Statut : **proposé, en attente de validation**.

## 1. Le parcours

```mermaid
flowchart LR
  init["/cuke:init<br/>stack, langue, runner"] --> discover["/cuke:discover<br/>interview → .feature @à-valider"]
  discover --> refine["/cuke:refine<br/>relecture du Gherkin"]
  refine --> human{{"L'équipe passe le tag<br/>@à-valider → @validé"}}
  human --> build["/cuke:build<br/>boucle TDD"]
  build --> status["/cuke:status"]
  build --> arch["/cuke:arch<br/>C4 SVG + règles"]
  build --> audit["/cuke:audit<br/>perf, sécu, mutation"]
```

Ce schéma montre l'ordre des commandes et le seul moment où l'humain intervient : le passage du tag. Claude n'a jamais le droit de poser `@validé` (voir §4).

## 2. Arborescence du dépôt

```
claude-plugin-cuke/
├── .claude-plugin/marketplace.json     # marketplace "cuke", source "./plugin"
├── plugin/                             # le plugin seul : c'est ce qui est installé
│   ├── .claude-plugin/plugin.json
│   ├── skills/                         # une skill par commande /cuke:<nom>
│   │   ├── init/SKILL.md
│   │   ├── discover/SKILL.md
│   │   ├── refine/SKILL.md
│   │   ├── build/SKILL.md
│   │   ├── status/SKILL.md
│   │   ├── arch/SKILL.md
│   │   └── audit/SKILL.md
│   ├── agents/
│   │   ├── gherkin-reviewer.md
│   │   ├── tdd-implementer.md
│   │   ├── architect.md
│   │   ├── perf-auditor.md
│   │   ├── security-auditor.md
│   │   └── test-critic.md
│   ├── hooks/hooks.json
│   ├── scripts/
│   │   ├── lib/                        # json, yaml (sous-ensemble), chemins, horodatage, config
│   │   ├── hooks/                      # tdd-guard, validation-gate, arch-refresh, final-gate, session-status
│   │   ├── detect-stack.sh
│   │   ├── feature-index.sh            # .feature → JSON (scénarios, tags, lignes)
│   │   ├── run-tests.sh                # lance le runner, normalise le rapport dans .cuke/state/
│   │   ├── status.sh
│   │   └── arch/                       # graphe de dépendances → C4-PlantUML → SVG, règles
│   ├── bin/cuke                        # point d'entrée unique, sur le PATH de l'outil Bash
│   ├── adapters/                       # une stack = un dossier ; le cœur ne connaît aucune stack
│   │   ├── node-ts/adapter.yml
│   │   ├── python/adapter.yml
│   │   ├── jvm/adapter.yml
│   │   └── go/adapter.yml
│   └── templates/                      # config.yml, budgets.yml, architecture.yml, ADR, step NFR
├── tests/
│   ├── bats/                           # un fichier par script de hook et par lib
│   ├── fixtures/                       # entrées JSON de hook, projets factices par stack
│   └── helpers/
├── examples/catalogue-api/             # petite API de bout en bout
├── .github/workflows/ci.yml
├── README.md                           # pour l'équipe non-dev, en français
└── CONTRIBUTING.md                     # pour les devs
```

Le plugin vit dans `plugin/` et non à la racine : sinon l'installation copierait aussi `tests/` et `examples/` dans le cache de chaque utilisateur.

## 3. Ce que l'initialisation crée dans le projet cible

```
.cuke/
├── config.yml          # langue, tags, stack, commandes, chemins prod/tests, fenêtre TDD
├── budgets.yml         # budgets NFR versionnés
├── architecture.yml    # couches et dépendances autorisées
└── state/              # généré, ignoré par git : derniers résultats, scénario en cours, verrous
features/
docs/architecture/      # *.puml générés + *.svg
docs/adr/               # 0001-adopter-cuke.md, …
docs/reports/
```

Extrait de `config.yml` :

```yaml
language: fr
tags:
  pending: "@à-valider"     # en : "@to-approve"
  approved: "@validé"       # en : "@approved"
  nfr: ["@performance", "@sécurité", "@accessibilité"]
stack: node-ts
commands:
  bdd: "npx cucumber-js --format json:.cuke/state/bdd.json"
  unit: "npx vitest run --reporter=json --outputFile=.cuke/state/unit.json"
paths:
  production: ["src/**"]
  tests: ["tests/**", "features/**", "**/*.test.ts"]
tdd:
  red_window_minutes: 15
```

## 4. Mécanismes des gates

| Hook | Événement | Règle | Réponse |
|---|---|---|---|
| TDD guard | PreToolUse `Write\|Edit\|MultiEdit` | Un fichier sous `paths.production` ne s'écrit que si (a) l'appelant est l'agent `cuke:tdd-implementer` (champ `agent_type` de l'entrée du hook) et (b) le dernier passage de `cuke test`, de moins de `red_window_minutes`, a un test rouge lié à ce fichier, ou bien il est vert et le scénario en cours est en phase refactor. « Lié » : le test en échec correspond au fichier par la convention de nommage de l'adapter, ou c'est un step du scénario en cours. | `permissionDecision: deny` et un message qui dit quoi faire : « Aucun test rouge pour src/cart.ts depuis 15 min. Écris d'abord tests/cart.test.ts, lance `cuke test`, puis réessaie. » |
| Gate de validation | PreToolUse `Write\|Edit\|MultiEdit` | (1) Aucune écriture de step definition ou de code de production si le scénario en cours (`cuke start <fichier>:<ligne>`) n'est pas `@validé`. (2) Claude ne peut ni ajouter le tag `@validé` dans un `.feature`, ni modifier le corps d'un scénario déjà validé : un changement du contrat repasse par l'équipe. | deny + message |
| Archi incrémentale | PostToolUse `Write\|Edit` sur la production | Marque le composant touché comme modifié, puis régénère en tâche de fond (`async: true`) après un délai sans nouvelle édition (debounce, verrou dans `.cuke/state/`). | rien de bloquant |
| Gate final | Stop | Bloque si un scénario `@validé` est rouge, si une règle d'archi est violée, si un budget est dépassé, ou si du code de production a changé depuis le dernier `cuke test` (résultats périmés). Lit seulement `.cuke/state/` : il ne lance pas les tests. Si `stop_hook_active` est vrai et que rien n'a changé depuis le blocage précédent, il laisse finir avec un avertissement, pour éviter la boucle. | `decision: block` + raison |
| Résumé | SessionStart | Affiche le résumé compact de `cuke status`. | `additionalContext` |

Tous les hooks ne font rien si le projet n'a pas de `.cuke/config.yml`. Si `jq` manque, ils avertissent (`systemMessage`) et laissent passer, sans planter.

**Limite connue** : le TDD guard voit Write et Edit, pas une écriture faite par l'outil Bash (`sed -i`, `cat >`). Je propose une détection au mieux des redirections vers un chemin de production dans PreToolUse `Bash`, sans promettre l'étanchéité. Le mutation testing de `test-critic` sert de second filet.

## 5. Choix techniques à valider

1. **Langage des scripts : bash compatible 3.2 + `jq`**. Raisons : bash 3.2 est celui de macOS, `jq` démarre en quelques millisecondes, et rien n'est à installer côté Node ou Python. Le YAML de `.cuke/config.yml` est lu par un parseur awk limité à un sous-ensemble documenté (clés, maps imbriquées, listes de scalaires), testé par bats. Les hooks ne lisent pas `budgets.yml` : le gate final lit les résultats JSON produits par l'audit.
2. **Adapters déclaratifs** : un `adapter.yml` par stack (fichiers de détection, runner BDD, test unitaire, mutation, extraction du graphe de dépendances, convention test ↔ fichier). Premier jeu :

   | Stack | BDD | Unitaire | Mutation | Graphe de dépendances |
   |---|---|---|---|---|
   | node-ts | @cucumber/cucumber (playwright-bdd si UI web) | vitest | Stryker | dependency-cruiser |
   | python | pytest-bdd | pytest | mutmut | grimp ou pydeps |
   | jvm | cucumber-jvm + JUnit 5 | JUnit 5 | PIT | jdeps |
   | go | godog | go test | gremlins | `go list -deps -json` |

3. **C4** : le graphe de dépendances réel fournit le diagramme de composants. Le contexte et les conteneurs viennent du code (manifestes, docker-compose, clients HTTP) complétés par l'agent `architect` dans un fichier source versionné. Le format source est C4-PlantUML (`.puml`), rendu en SVG par `plantuml` local, sinon par l'image Docker `plantuml/plantuml`, sinon avertissement. Les règles de dépendances de `.cuke/architecture.yml` sont vérifiées par le cœur sur la liste d'arêtes JSON fournie par l'adapter : même vérificateur pour toutes les stacks.
4. **NFR en Gherkin** : les steps citent une clé de budget et non un chiffre (« Alors le temps de réponse p95 reste dans le budget "catalogue.lecture" »). Les chiffres ne vivent que dans `budgets.yml`. `/cuke:init` installe les step definitions NFR de la stack, qui appellent k6, Lighthouse CI, ZAP baseline ou axe.
5. **Tags accentués** (`@à-valider`, `@validé`, `@sécurité`) : à vérifier dès l'étape 2 sur chaque runner (expressions de tags de cucumber-js, behave, godog). En cas d'échec, l'adapter traduit le tag au moment de l'appel, sans changer ce que l'équipe écrit.
6. **Comment l'équipe valide** : en éditant le tag elle-même (éditeur, interface web de GitHub sur une PR). La validation passe donc par la revue de la PR. Aucune commande Claude ne pose `@validé`.
7. **Exemple** : `examples/catalogue-api`, une API Node/TypeScript (Fastify) de catalogue de produits, avec un scénario `@performance` et un `@sécurité`.
8. **Tests du plugin** : bats-core (installé en CI par npm), shellcheck, `claude plugin validate --strict` ; CI sur `ubuntu-latest` et `macos-latest`, plus un job qui rejoue l'exemple de bout en bout.

## 6. Étapes et commits

| Étape | Contenu | Vérification |
|---|---|---|
| 1 | Ce plan | validation |
| 2 | Squelette, libs (json, yaml, chemins), `detect-stack`, adapters, `/cuke:init`, CI | bats sur la détection avec des projets factices par stack, `claude plugin validate` |
| 3 | `feature-index`, `/cuke:discover`, `/cuke:refine`, `gherkin-reviewer`, gate de validation | bats sur le gate (tag posé par Claude, scénario validé modifié, scénario non validé) |
| 4 | `run-tests`, `/cuke:build`, `tdd-implementer`, TDD guard, `test-critic` | bats sur le guard (pas de rouge, rouge non lié, rouge périmé, mauvais agent, refactor) |
| 5 | Graphe, vérification des règles, C4-PlantUML, SVG, `/cuke:arch`, `architect`, hook PostToolUse avec debounce | bats sur le debounce et les règles |
| 6 | `budgets.yml`, steps NFR, `/cuke:audit`, `perf-auditor`, `security-auditor`, gate final, SessionStart, `/cuke:status` | bats sur chaque cas de blocage du gate final et sur la sortie anti-boucle |
| 7 | Exemple de bout en bout, README, CONTRIBUTING | job CI e2e |

Chaque étape finit par un commit, puis j'attends le go.
