---
name: website-launch-checklist
description: Passe un site web au crible d'une checklist de 20 points avant mise en ligne (mentions légales et confidentialité, CGU/CGV, secrets côté client, HTTPS, bandeau cookies, balises meta, image de partage, favicon, sitemap et robots.txt, textes alt, poids des images, vitesse, contrastes, mobile, page 404, liens cassés, validation et anti-spam des formulaires, analytics, appel à l'action unique). À utiliser à chaque fois qu'un site ou une page publique va être déployé, publié, mis en production, mis en bêta ou poussé vers un hébergeur, quand on demande un audit, une vérification « avant lancement », « est-ce que le site est prêt ? », « on peut mettre en ligne ? », et aussi de soi-même à la fin de tout chantier qui crée ou modifie des pages publiques d'un site, même si personne ne cite le skill.
---

# Checklist de lancement d'un site

Un site peut fonctionner parfaitement en local et échouer sur des détails que personne ne regarde avant la mise en ligne : une clé d'API dans le bundle, un aperçu de partage vide, une 404 par défaut. Ces 20 points sont ceux qui coûtent cher quand on les découvre après. Le but est de les vérifier **tous, à chaque fois**, avec une preuve, pas de mémoire.

## Règles de travail

- **Vérifier, ne pas supposer.** Chaque point se conclut par une preuve : un fichier et sa ligne, une commande et sa sortie, une mesure dans le navigateur. « Ça a l'air bon » n'est pas un statut.
- **Passer les 20 points, dans l'ordre.** Un point qui ne s'applique pas (pas de formulaire, pas de cookies) est marqué « Sans objet » avec la raison, jamais sauté en silence. C'est ce qui permet au lecteur de faire confiance au rapport.
- **Auditer d'abord, corriger ensuite.** Dresser le rapport complet avant de toucher au code, pour que l'utilisateur voie l'état réel. Ensuite, corriger ce qui est demandé ou ce qui entre clairement dans la tâche en cours ; le reste est proposé, pas imposé.
- **Vérifier le site construit, pas seulement le code source.** Lancer le build de production et le servir en local (ou utiliser l'URL de préproduction). Beaucoup de points (meta, sitemap, 404, en-têtes) ne se jugent que sur ce qui est réellement servi.
- **Ne rien inventer de juridique.** Si une page légale manque, le signaler et proposer une structure ; les informations réelles (raison sociale, SIRET, hébergeur, finalités de traitement) viennent de l'utilisateur.

## Les 20 points

### Légal et confiance

1. **Politique de confidentialité.** Une page existe, elle est liée depuis le pied de page de toutes les pages, et son contenu correspond à ce que le site fait vraiment (formulaires, analytics, cookies, sous-traitants). Comparer le texte au code : une politique qui dit « aucun cookie » alors qu'un script tiers en dépose est un échec.
2. **Conditions générales / mentions légales.** Page présente et liée. Pour un site français : mentions légales (éditeur, hébergeur, contact) ; CGV si quelque chose est vendu ; CGU si un service est proposé.
3. **Bandeau de consentement cookies.** Lister les cookies et scripts tiers réellement chargés (onglet réseau, `document.cookie`, stockage). S'il y a des traceurs non essentiels, un bandeau doit les bloquer **avant** consentement et offrir un refus aussi simple que l'acceptation. S'il n'y a aucun traceur non essentiel : « Sans objet », et le dire.

### Sécurité

4. **Aucun secret côté client.** Chercher dans le code source **et** dans le build livré au navigateur : clés d'API, jetons, mots de passe, URL de base de données, clés privées. Vérifier les variables d'environnement exposées (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`…) : tout ce qui porte ce préfixe est public. Vérifier que `.env*` est ignoré par git et absent de l'historique. Une clé publique par conception (clé « publishable ») est acceptable, à noter comme telle.
5. **HTTPS imposé.** Redirection HTTP → HTTPS, en-tête `Strict-Transport-Security`, aucune ressource chargée en `http://` (contenu mixte). En local, vérifier la configuration (en-têtes, redirections de l'hébergeur) et marquer « À confirmer en production » ce qui ne peut se tester que sur le domaine réel.

### Référencement et partage

6. **Titres et descriptions meta.** Chaque page a un `<title>` et une `meta description` uniques, parlants, de longueur raisonnable (titre ~50-60 caractères, description ~120-160). Relever les doublons et les valeurs par défaut du framework.
7. **Image d'aperçu social.** `og:image` (1200×630), `og:title`, `og:description`, `twitter:card`. L'URL de l'image doit être absolue et répondre 200.
8. **Favicon.** Présente, servie en 200, avec `apple-touch-icon` ; pas l'icône par défaut du framework.
9. **Sitemap et robots.txt.** `/sitemap.xml` liste bien toutes les pages publiques avec l'URL de production (pas `localhost`, pas zéro entrée) ; `/robots.txt` autorise l'indexation voulue et pointe vers le sitemap. Vérifier qu'aucun `noindex` de développement ne traîne.

### Images et performance

10. **Texte alternatif.** Toute image porteuse de sens a un `alt` descriptif ; les images décoratives ont `alt=""`. Lister les `<img>` sans attribut `alt`.
11. **Compression des images.** Formats modernes (WebP/AVIF), dimensions adaptées à l'affichage, pas de fichier de plusieurs centaines de Ko pour une vignette. Lister les images les plus lourdes avec leur poids.
12. **Vitesse de chargement.** Mesurer sur le build de production (Lighthouse si disponible, sinon timings de navigation et poids des ressources). Donner les chiffres : LCP, CLS, poids total de la page, taille du JS. Signaler ce qui bloque le rendu.

### Accessibilité et affichage

13. **Contrastes.** Texte normal ≥ 4,5:1, grand texte et éléments d'interface ≥ 3:1 (WCAG AA), en clair **et** en sombre si le site a les deux thèmes. Calculer les ratios sur les couleurs réelles, pas à l'œil.
14. **Mobile.** Tester à 375 px, 768 px et en bureau : pas de défilement horizontal, texte lisible, zones cliquables assez grandes (~44 px), menu utilisable, balise `viewport` présente.

### Robustesse

15. **Page 404 personnalisée.** Une URL inexistante renvoie bien un **statut 404** (pas 200) et une page aux couleurs du site avec un lien de retour.
16. **Liens cassés.** Parcourir tous les liens internes et les ancres ; tester les liens externes. Lister chaque lien en erreur avec la page où il se trouve. Relever aussi les `href="#"` et liens factices.
17. **Validation des formulaires.** Côté client (champs requis, formats, messages d'erreur clairs et associés au champ) **et** côté serveur : la validation navigateur se contourne, c'est celle du serveur qui protège. Tester un envoi vide, un envoi invalide, un envoi valide.
18. **Protection anti-spam.** Chaque formulaire public a au moins une défense : champ piège (honeypot), limitation de débit, délai minimal, ou captcha. Sans formulaire : « Sans objet ».

### Mesure et conversion

19. **Analytics.** Un outil de mesure est installé, se charge réellement en production, et il est cohérent avec les points 1 et 3 (déclaré dans la politique, soumis au consentement si nécessaire). Si l'utilisateur a choisi de ne pas mesurer, le noter comme une décision, pas comme un échec.
20. **Un seul appel à l'action clair.** Sur chaque page clé, identifier l'action principale attendue du visiteur. Elle doit être visible sans défiler, formulée par un verbe, et ne pas être en concurrence avec deux ou trois boutons de même poids visuel. Citer le texte exact du bouton.

## Format du rapport

Commencer par le verdict en une ligne, puis le tableau des 20 points, puis les corrections à faire, classées.

```
# Checklist de lancement : [nom du site] ([date])

**Verdict : [Prêt / Prêt sous réserve / Pas prêt]** : X OK, Y à corriger, Z à confirmer en production, W sans objet.

| # | Point | Statut | Preuve |
|---|-------|--------|--------|
| 1 | Politique de confidentialité | ✅ OK | `app/confidentialite/page.tsx`, liée dans le pied de page |
| 4 | Secrets côté client | ❌ À corriger | Clé `sk_live_…` dans `lib/paiement.ts:12` |
| 5 | HTTPS imposé | ⏳ À confirmer en prod | HSTS configuré, redirection non testable en local |
| 18 | Anti-spam | ➖ Sans objet | Aucun formulaire public |

## À corriger avant la mise en ligne (bloquant)
1. [Point n°] : problème, fichier:ligne, correction proposée

## À améliorer (non bloquant)
1. …

## À confirmer une fois en production
1. …
```

Les quatre statuts possibles : ✅ OK, ❌ À corriger, ⏳ À confirmer en production, ➖ Sans objet. Sont **bloquants** : un secret exposé (point 4), une page légale obligatoire absente (1, 2), des traceurs sans consentement (3), un formulaire sans validation serveur (17). Le reste se classe selon l'impact réel sur le visiteur.

Ne jamais afficher un secret en entier dans le rapport : montrer les premiers caractères et l'emplacement suffit.

## Après les corrections

Revérifier chaque point corrigé avec la même preuve qu'à l'audit, puis redonner le tableau mis à jour. Un point n'est « OK » qu'après cette revérification.
