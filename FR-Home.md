# Tournure

**Tournure** rédige des articles SEO qui sonnent comme votre marque. C'est une application web Next.js + Supabase qui apprend le profil de votre marque (ton, cible, offres, contraintes), propose un plan, rédige l'article avec Claude en calculant un score SEO en direct, puis le publie sur votre CMS.

Tournure est open source sous [licence MIT](https://github.com/THATMUCH/Open_tournure/blob/main/LICENSE).

🇬🇧 [English version](Home)

## Ce que fait Tournure

- Connexion sans mot de passe (lien magique, Supabase Auth).
- **Sites** (profils de marque) : création guidée à partir de l'adresse de votre site, puis édition par onglets (identité, business, contraintes SEO, sources de vérité, auteur, articles de référence).
- **Génération d'article** en trois temps : mot-clé, longueur et intention ; plan modifiable ; rédaction en streaming avec score SEO en direct (longueur, densité, lisibilité, intertitres, balises meta) et alertes « passage trop générique ».
- **Réécriture** d'un passage dans le ton de la marque.
- **Bibliothèque** d'articles avec export Markdown, HTML et Word (.docx).
- **Publication** sur WordPress (mot de passe d'application chiffré en AES-256-GCM) et Sanity, en brouillon ou en direct.
- En option : opportunités Google Search Console, textes pour les réseaux sociaux (LinkedIn, Instagram, Facebook, X), images de couverture et dans le texte, invitations d'équipe, abonnements Stripe avec quotas mensuels.

## Par où commencer

| Je veux... | Page |
|---|---|
| Lancer Tournure sur mon ordinateur | [Démarrage](FR-Getting-started) |
| Connaître toutes les variables d'environnement | [Configuration](FR-Configuration) |
| Comprendre l'organisation du code | [Architecture](FR-Architecture) |
| Le mettre en ligne | [Déploiement](FR-Deployment) |
| Contribuer ou ajouter une langue | [Contribuer et i18n](FR-Contributing-and-i18n) |
| Voir ce qui est prévu | [Feuille de route](FR-Roadmap) |
| Une réponse rapide | [FAQ](FR-FAQ) |

## Liens

- Dépôt : https://github.com/THATMUCH/Open_tournure
- Tickets : https://github.com/THATMUCH/Open_tournure/issues
- Failles de sécurité : utilisez le signalement privé du dépôt (onglet Security), jamais un ticket public.
