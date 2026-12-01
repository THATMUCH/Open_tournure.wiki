# Contribuer et i18n

🇬🇧 [English version](Contributing-and-i18n)

Merci de votre aide ! Les règles complètes sont dans `CONTRIBUTING.md` du dépôt. Cette page en est la version courte, avec le guide de traduction.

## Parcours de contribution

1. Ouvrez ou choisissez un ticket (les labels `good first issue` et `help wanted` sont un bon début). Les tickets, pull requests et messages de commit sont rédigés en **anglais**.
2. Forkez, créez une branche, faites votre changement.
3. Lancez `npm run lint`, `npm run typecheck`, `npm test` et `npm run build`.
4. Ouvrez une pull request. Elle demande une CI verte et une relecture ; elle est fusionnée en **squash**.
5. Ne commitez jamais de secret. Utilisez `.env.example` pour les valeurs fictives. Signalez les failles en privé (onglet Security).

## Comment fonctionne la traduction de l'interface

- Les textes de l'interface sont dans des **catalogues de messages** : `messages/en.json` (référence), `messages/fr.json`, et un fichier par langue supplémentaire.
- Les clés sont groupées par fonctionnalité (`common`, `auth`, `dashboard`, `sites`, `articles`, `connections`, `team`, `account`, `billing`, `errors`).
- Les valeurs utilisent la syntaxe ICU pour les pluriels et les variables (par exemple `{count, plural, one {# article} other {# articles}}`). Gardez des variables identiques dans toutes les langues.
- N'écrivez jamais de texte visible en dur dans les composants ; utilisez les hooks de traduction.
- Un test automatique vérifie que chaque langue a exactement les mêmes clés et variables que `en.json`, et que le fichier anglais ne contient pas de français.

## Ajouter une langue

1. Copiez `messages/en.json` vers `messages/<code>.json` (par exemple `es`, `de`, `pt-BR`, `it`) et traduisez toutes les valeurs. Gardez les clés.
2. Déclarez le code dans la liste des langues (configuration `i18n`) avec son nom d'affichage.
3. Ajoutez les éléments de **langue du contenu** pour pouvoir rédiger des articles dans cette langue : un module de prompts, une fonction de lisibilité et une liste de mots vides (voir le ticket « language-aware » pour le point d'extension).
4. Lancez `npm test`. Corrigez les écarts de clés ou de variables signalés par le test i18n.
5. Ouvrez une pull request intitulée `i18n: add <langue>` et demandez la relecture d'un locuteur natif.

Langues prévues : espagnol (es), allemand (de), portugais du Brésil (pt-BR), italien (it). Voir la [feuille de route](FR-Roadmap).

## Langue de l'interface et langue des articles

Elles sont indépendantes. La langue de l'interface est une préférence de l'utilisateur. La langue des articles est un réglage de chaque site (profil de marque). Changer l'une ne change jamais l'autre ni les articles existants.

## Documentation et wiki

La documentation est d'abord en anglais, avec des versions françaises. Un changement de doc dans une langue doit venir avec l'autre, ou avec une note dans la pull request.
