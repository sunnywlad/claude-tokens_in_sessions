# claude-tokens_in_sessions

Un plafond de consommation par tâche dans Claude Code, pour les abonnés qui ne veulent pas qu'une seule session vide leur fenêtre de 5 heures. [English version](README.md)

```
count:25 corrige les tests qui échouent dans src/api
```

La session sait alors qu'elle dispose de 25 % de la fenêtre. La ligne d'état affiche `task 12/25`.

## Le problème

Claude Code montre ce que vous avez consommé, mais une session longue ne s'arrête pas d'elle-même. Avec un plafond :

- Claude reçoit un rappel à 50, 80 et 100 % du budget de la tâche.
- À 90 %, les outils sont refusés et la session vous demande quoi faire.
- Un second verrou, indépendant, arrête une session dont le contexte dépasse 150 000 tokens. Il est actif dès l'installation.

## Installer

Il faut Bash et `jq`.

```sh
git clone https://github.com/sunnywlad/claude-tokens_in_sessions.git
cd claude-tokens_in_sessions
cp count.sh statusline.sh ~/.claude/
```

Si vous avez déjà un `~/.claude/statusline.sh`, ne le remplacez pas : reprenez-y le bloc qui écrit `quota.json` et le bloc `task`.

Ajoutez ensuite ceci à `~/.claude/settings.json`, sans effacer vos hooks existants :

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh prompt", "timeout": 10 }] }
    ],
    "PreToolUse": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh pre", "timeout": 10 }] }
    ],
    "PostToolUse": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh tool", "timeout": 10 }] }
    ],
    "PostToolUseFailure": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh fail", "timeout": 10 }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh stop", "timeout": 10 }] }
    ]
  },
  "statusLine": { "type": "command", "command": "bash ~/.claude/statusline.sh", "refreshInterval": 60 }
}
```

## Utiliser

Ces mots se tapent au tout début d'un prompt.

| Vous tapez | Effet |
|---|---|
| `count:25` | Donne à la tâche 25 % de la fenêtre de 5 heures. Au verrou, fixe un nouveau plafond |
| `count:finish` | Au verrou, laisse finir l'étape en cours |
| `count:off` | Termine la tâche et retire le plafond |
| `unlock:` | Lève le verrou de contexte jusqu'au palier suivant (180 000, puis 220 000 tokens) |
| `unlock:free` | Retire la limite de contexte pour cette session |

`bash ~/.claude/count.sh ctx off` coupe le verrou de contexte pour toutes les sessions.

Une barre de boutons facultative au-dessus du prompt remplace la frappe :

```
/plugin install count-bar --marketplace sunnywlad/claude-tokens_in_sessions
```

## Comment c'est fait

1. `statusline.sh` reçoit l'usage de la part de Claude Code et l'écrit dans `~/.claude/quota.json`. La ligne d'état est le seul script à le recevoir.
2. `count.sh`, appelé par les hooks, compare cet usage à celui du début de la tâche, puis rappelle ou refuse.
3. Chaque session garde son état dans son propre fichier, sous `~/.claude/count/`.

## Tests et limites

`bash test-count.sh` lance 324 vérifications dans un dossier personnel temporaire. Votre configuration n'est pas touchée.

- L'usage est celui de tout le compte : une autre session ouverte en même temps fait aussi avancer votre tâche.
- L'usage se met à jour avec un léger retard, et un lot d'outils parallèles n'est pas interrompu. Une tâche peut dépasser un peu son plafond.
- L'usage est inconnu avant la première réponse d'une nouvelle fenêtre. Si la session dit qu'aucun plafond n'est posé, renvoyez `count:25`.
- Les messages envoyés à la session sont en français.

Les essais réels et les choix de conception sont dans les [notes de développement](docs/notes-de-developpement.md).
