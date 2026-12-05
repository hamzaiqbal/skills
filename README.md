# Skills personnels de Hamza Iqbal

Collection de mes skills personnels pour [Claude Code](https://claude.com/claude-code), distribuée sous forme de plugin.

## Installation

Dans Claude Code :

```text
/plugin marketplace add hamzaiqbal/skills
/plugin install redaction@hamza-iqbal-skills
/plugin install analyse-texte@hamza-iqbal-skills
```

## Structure du dépôt

```text
.
├── .claude-plugin/
│   └── marketplace.json        # Catalogue des plugins
├── plugins/
│   └── <nom-du-plugin>/
│       ├── .claude-plugin/
│       │   └── plugin.json     # Manifeste du plugin
│       └── skills/
│           └── <nom-du-skill>/
│               └── SKILL.md    # Un dossier par skill
├── LICENSE
└── README.md
```

## Plugins et skills

| Plugin | Skill | Rôle |
| --- | --- | --- |
| `redaction` | `humanizer` | Retire les marqueurs de texte généré par IA pour un rendu plus naturel. |
| `redaction` | `langage-clair` | Réécrit ou évalue un texte en langage clair. |
| `redaction` | `linkedin-post` | Rédige des posts LinkedIn dans le style de Hamza Iqbal. |
| `analyse-texte` | `structure-transcript` | Nettoie et structure une transcription vocale ou une dictée. |
| `analyse-texte` | `tldr` | Résume un document, un texte ou une page web en français. |

`linkedin-post` appelle `humanizer` : ils restent dans le même plugin.

## Ajouter un skill

1. Créer un dossier `plugins/<plugin>/skills/<nom-du-skill>/` (nom en minuscules, avec des tirets).
2. Y ajouter un fichier `SKILL.md` avec un en-tête YAML :

   ```markdown
   ---
   name: nom-du-skill
   description: Quand et pourquoi utiliser ce skill. Soit précis sur les déclencheurs.
   ---

   # Nom du skill

   Instructions détaillées pour Claude.
   ```

3. Si besoin, ajouter à côté de `SKILL.md` des fichiers de référence, scripts ou modèles.
4. Incrémenter la `version` dans `plugins/<plugin>/.claude-plugin/plugin.json`.

## Bonnes pratiques

- **Une description claire** : c'est elle qui permet à Claude de décider quand activer le skill.
- **Un skill, une responsabilité** : mieux vaut plusieurs skills ciblés qu'un seul fourre-tout.
- **Détails à la demande** : garder `SKILL.md` concis et déporter le reste dans des fichiers annexes.
- **Pas de secrets** dans le dépôt.

## Licence

[MIT](LICENSE)
