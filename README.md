# checklist-lancement-site

Un skill pour Claude Code qui vérifie 20 points sur un site web avant sa mise en ligne, et rend un rapport avec une preuve pour chaque point.

## À quoi ça sert

Un site peut tourner sans erreur en local et sortir avec une clé d'API dans le code livré au navigateur, un aperçu de partage vide ou la page 404 par défaut du framework. Ce skill fait passer la même liste à chaque lancement, pour que ces oublis soient trouvés avant les visiteurs.

## Les 20 points

| Thème | Points vérifiés |
|-------|-----------------|
| Légal et confiance | Politique de confidentialité, conditions générales et mentions légales, bandeau de consentement cookies |
| Sécurité | Aucun secret côté client, HTTPS imposé |
| Référencement et partage | Titres et descriptions meta, image d'aperçu social, favicon, sitemap et robots.txt |
| Images et performance | Texte alternatif, compression des images, vitesse de chargement |
| Accessibilité et affichage | Contrastes des couleurs, affichage mobile |
| Robustesse | Page 404 personnalisée, liens cassés, validation des formulaires, protection anti-spam |
| Mesure et conversion | Analytics, un seul appel à l'action clair |

## Installation

Cloner le dépôt dans le dossier des skills personnels de Claude Code :

```bash
git clone https://github.com/ludwigmrs/checklist-lancement-site.git ~/.claude/skills/checklist-lancement-site
```

Le skill est disponible dans tous les projets à la session suivante.

## Utilisation

Dans le dossier d'un site, taper :

```
/checklist-lancement-site
```

Claude le lance aussi de lui-même avant un déploiement, quand on demande si le site est prêt, ou à la fin d'un chantier qui modifie des pages publiques.

## Ce que le skill produit

Un rapport qui commence par le verdict, suivi d'un tableau des 20 points :

```
**Verdict : Prêt sous réserve** : 15 OK, 2 à corriger, 2 à confirmer en production, 1 sans objet.

| # | Point | Statut | Preuve |
|---|-------|--------|--------|
| 4 | Secrets côté client | ❌ À corriger | Clé `sk_live_…` dans `lib/paiement.ts:12` |
| 5 | HTTPS imposé | ⏳ À confirmer en prod | HSTS configuré, redirection non testable en local |
| 18 | Anti-spam | ➖ Sans objet | Aucun formulaire public |
```

Viennent ensuite les corrections, classées en trois listes : bloquantes, non bloquantes, à confirmer une fois en production.

## Règles suivies

- Chaque statut s'appuie sur une preuve : un fichier et sa ligne, la sortie d'une commande ou une mesure dans le navigateur.
- Les 20 points sont tous traités. Un point qui ne s'applique pas est marqué « Sans objet » avec la raison.
- L'audit complet est rendu avant toute modification du code.
- Les vérifications portent sur le site construit pour la production, pas seulement sur le code source.
- Aucun contenu juridique n'est inventé : si une page légale manque, le skill le signale et propose une structure à remplir.
- Un secret trouvé n'est jamais affiché en entier dans le rapport.

## Points bloquants

Quatre cas empêchent le verdict « Prêt » :

1. Un secret exposé côté client
2. Une page légale obligatoire absente
3. Des traceurs déposés sans consentement
4. Un formulaire sans validation côté serveur
