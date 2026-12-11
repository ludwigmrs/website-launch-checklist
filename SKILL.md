---
name: website-launch-checklist
description: Passe un site web au crible d'une checklist de 38 points avant mise en ligne (mentions légales et confidentialité, CGU/CGV, secrets côté client, HTTPS, bandeau cookies, balises meta, image de partage, favicon, sitemap et robots.txt, textes alt, poids des images, vitesse, contrastes, mobile, page 404, liens cassés, validation et anti-spam des formulaires, analytics, appel à l'action unique, et résistance aux abus comme accès admin, données d'autrui, prix modifié, faux paiement, XSS, injection SQL, envoi de fichiers, détournement de l'IA, réglages des comptes, du dépôt et du domaine). À utiliser à chaque fois qu'un site ou une page publique va être déployé, publié, mis en production, mis en bêta ou poussé vers un hébergeur, quand on demande un audit, une vérification « avant lancement », « est-ce que le site est prêt ? », « on peut mettre en ligne ? », et aussi de soi-même à la fin de tout chantier qui crée ou modifie des pages publiques d'un site, même si personne ne cite le skill.
---

# Checklist de lancement d'un site

Un site peut fonctionner parfaitement en local et échouer sur des détails que personne ne regarde avant la mise en ligne : une clé d'API dans le bundle, un aperçu de partage vide, une 404 par défaut, un prix modifiable depuis le navigateur. Ces 38 points sont ceux qui coûtent cher quand on les découvre après. Le but est de les vérifier **tous, à chaque fois**, avec une preuve, pas de mémoire.

## Règles de travail

- **Vérifier, ne pas supposer.** Chaque point se conclut par une preuve : un fichier et sa ligne, une commande et sa sortie, une mesure dans le navigateur. « Ça a l'air bon » n'est pas un statut.
- **Passer les 38 points, dans l'ordre.** Un point qui ne s'applique pas (pas de formulaire, pas de cookies) est marqué « Sans objet » avec la raison, jamais sauté en silence. C'est ce qui permet au lecteur de faire confiance au rapport.
- **Auditer d'abord, corriger ensuite.** Dresser le rapport complet avant de toucher au code, pour que l'utilisateur voie l'état réel. Ensuite, corriger ce qui est demandé ou ce qui entre clairement dans la tâche en cours ; le reste est proposé, pas imposé.
- **Vérifier le site construit, pas seulement le code source.** Lancer le build de production et le servir en local (ou utiliser l'URL de préproduction). Beaucoup de points (meta, sitemap, 404, en-têtes) ne se jugent que sur ce qui est réellement servi.
- **Ne rien inventer de juridique.** Si une page légale manque, le signaler et proposer une structure ; les informations réelles (raison sociale, SIRET, hébergeur, finalités de traitement) viennent de l'utilisateur.

## Les 38 points

### Légal et confiance

1. **Politique de confidentialité.** Une page existe, elle est liée depuis le pied de page de toutes les pages, et son contenu correspond à ce que le site fait vraiment (formulaires, analytics, cookies, sous-traitants). Comparer le texte au code : une politique qui dit « aucun cookie » alors qu'un script tiers en dépose est un échec.
2. **Conditions générales / mentions légales.** Page présente et liée. Pour un site français : mentions légales (éditeur, hébergeur, contact) ; CGV si quelque chose est vendu ; CGU si un service est proposé.
3. **Bandeau de consentement cookies.** Lister les cookies et scripts tiers réellement chargés (onglet réseau, `document.cookie`, stockage). S'il y a des traceurs non essentiels, un bandeau doit les bloquer **avant** consentement et offrir un refus aussi simple que l'acceptation. S'il n'y a aucun traceur non essentiel : « Sans objet », et le dire.

### Sécurité

4. **Aucun secret côté client.** Chercher dans le code source **et** dans le build livré au navigateur : clés d'API, jetons, mots de passe, URL de base de données, clés privées. Vérifier les variables d'environnement exposées (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`…) : tout ce qui porte ce préfixe est public. Vérifier que `.env*` est ignoré par git et absent de l'historique. Une clé publique par conception (clé « publishable ») est acceptable, à noter comme telle ; vérifier qu'elle est limitée au domaine ou à l'application du projet quand le service le permet (cartes, par exemple).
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
18. **Protection anti-spam.** Chaque formulaire public, **inscription comprise**, a au moins une défense : champ piège (honeypot), limitation de débit, délai minimal, ou captcha. Sans formulaire : « Sans objet ».

### Mesure et conversion

19. **Analytics.** Un outil de mesure est installé, se charge réellement en production, et il est cohérent avec les points 1 et 3 (déclaré dans la politique, soumis au consentement si nécessaire). Si l'utilisateur a choisi de ne pas mesurer, le noter comme une décision, pas comme un échec.
20. **Un seul appel à l'action clair.** Sur chaque page clé, identifier l'action principale attendue du visiteur. Elle doit être visible sans défiler, formulée par un verbe, et ne pas être en concurrence avec deux ou trois boutons de même poids visuel. Citer le texte exact du bouton.

### Résistance aux abus

Ce que le premier curieux essaiera. Le principe commun : tout ce qui vient du navigateur est falsifiable, seule la vérification côté serveur compte. Pour chaque point, lire le code serveur concerné **et** tenter l'abus quand un environnement de test le permet, selon les règles de la section « Tester les abus sans dégât ».

21. **Accès à l'administration.** Ouvrir `/admin` et les routes équivalentes sans être connecté, puis avec un compte ordinaire. Le rôle doit être vérifié côté serveur sur la page **et** sur chaque route d'API ou action serveur qu'elle appelle. Cacher le lien ou rediriger en JavaScript ne protège rien.
22. **Données d'un autre utilisateur.** Avec deux comptes de test, remplacer l'identifiant dans l'URL et dans les appels d'API, en lecture, modification et suppression. Le serveur doit vérifier que la ressource appartient à l'utilisateur connecté (règles RLS actives et correctes sur chaque table exposée avec Supabase). Un identifiant difficile à deviner ne remplace pas ce contrôle.
23. **Rôle choisi à l'inscription.** Ajouter `role: "admin"` ou `isAdmin: true` à la requête d'inscription et à celle de mise à jour du profil. Le serveur n'accepte qu'une liste explicite de champs et fixe lui-même le rôle. Avec Supabase, aucun droit ne doit dépendre de `user_metadata`, modifiable par l'utilisateur.
24. **Force brute sur la connexion.** Mots de passe, codes reçus par mail ou SMS et réinitialisation : nombre d'essais limité par compte et par IP, code à usage unique et à durée de vie courte (~10 min). Vérifier que la limite est appliquée par le serveur.
25. **Fichiers sensibles servis.** Demander `/.env`, `/.env.local`, `/.git/HEAD`, `/.git/config`, ainsi que les sauvegardes et exports de base. Juger le **contenu** de la réponse, pas seulement le statut : certains sites renvoient leur page d'accueil en 200 pour toute URL. Un secret trouvé ici doit être révoqué, pas seulement masqué.
26. **Prix modifié avant paiement.** Le client envoie l'identifiant du produit, jamais un prix qui fasse foi. Le serveur relit prix, remises et frais de port dans sa propre source et recalcule le total.
27. **Quantités absurdes.** Envoyer -1, 0, 1,5, un nombre énorme et du texte. Le serveur n'accepte qu'un entier compris entre 1 et un maximum défini, et le total ne peut jamais devenir négatif.
28. **Fausse confirmation de paiement.** Ouvrir directement la page de succès et envoyer un webhook sans signature valide : aucune commande ne doit être validée. La validation vient d'un webhook dont la signature est vérifiée (ou d'une relecture auprès du prestataire), avec contrôle du montant et de la devise. Un même événement reçu deux fois n'est traité qu'une fois.
29. **Coupon réutilisé.** Appliquer le même code plusieurs fois, à la suite **et** en requêtes simultanées. La limite doit tenir en base (contrainte d'unicité ou mise à jour atomique) ; une lecture suivie d'une écriture laisse passer les requêtes parallèles.
30. **Script dans un champ texte (XSS).** Enregistrer `<img src=x onerror=alert(1)>` comme pseudo, puis regarder partout où il s'affiche, y compris l'administration et les mails. Chercher `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `{@html}` et les liens `javascript:`. Une `Content-Security-Policy` est un filet de sécurité supplémentaire, pas la protection principale.
31. **Fichier envoyé qui n'est pas une photo.** Envoyer un `.html`, un `.svg` contenant un script et un fichier renommé en `.jpg`. Le serveur vérifie le contenu réel (pas l'extension ni le `Content-Type` annoncé), limite la taille, renomme le fichier et le stocke là où il ne peut pas s'exécuter.
32. **Injection SQL.** Saisir `'` puis `' OR '1'='1` dans la recherche, les filtres et les paramètres d'URL. Dans le code, chercher les requêtes construites par concaténation ou interpolation, y compris les échappatoires des ORM (`$queryRawUnsafe`, `sql.raw`…). Seules les requêtes paramétrées sont acceptables ; un nom de colonne ou un tri dynamique passe par une liste autorisée.
33. **IA détournée de ses instructions.** Demander à l'assistant du site d'ignorer ses consignes, de révéler son prompt, d'agir pour un autre utilisateur ; glisser aussi une consigne dans un contenu qu'il lit. Aucune formulation de prompt ne bloque tout : vérifier surtout que le prompt ne contient aucun secret, que les outils de l'IA ont les droits de l'utilisateur connecté et pas davantage, que ses réponses sont échappées à l'affichage, et que l'usage est plafonné pour limiter la facture.

Sans compte utilisateur, sans paiement, sans envoi de fichier ou sans IA, les points correspondants sont « Sans objet ». Le point 25 s'applique à tous les sites.

### Réglages des services

Ces points se jouent souvent dans un tableau de bord (authentification, hébergeur, GitHub, registrar, paiement) et non dans le code. Lire le réglage avec les outils disponibles (fichier de configuration, CLI, connecteur). S'il est inaccessible, le statut est « À confirmer » : indiquer à l'utilisateur le réglage exact à regarder et où le trouver. Ne modifier aucun réglage sans son accord.

34. **Réglages des comptes.** Adresse mail confirmée avant l'accès aux fonctions sensibles, longueur minimale de mot de passe (8 caractères au moins, 12 de préférence), refus des mots de passe déjà divulgués quand le service le propose, sessions qui expirent après une durée définie. Sans compte utilisateur : « Sans objet ».
35. **Redirections limitées au site.** Tester les paramètres `next`, `redirect`, `returnTo`, `callbackUrl` avec `https://example.com`, `//example.com` et `/\example.com`, surtout après la connexion : le visiteur ne doit jamais quitter le site. Dans le service d'authentification, la liste des URL de retour ne contient que les domaines du projet, sans joker trop large ni `localhost` en production.
36. **Stockage de fichiers.** Lister les espaces de stockage et leur visibilité. Les images publiques du site peuvent être publiques ; tout fichier privé (facture, document, pièce jointe) doit être refusé à un visiteur non connecté **et** à un autre utilisateur connecté. Vérifier aussi que personne ne peut lister le contenu d'un espace ni y écrire sans autorisation.
37. **Dépôt de code.** Détection de secrets activée, branche principale protégée (pas de push forcé ni de suppression), alertes sur les dépendances vulnérables. Sur GitHub, `gh api` permet de lire ces réglages ; certains dépendent de l'offre ou de la visibilité du dépôt, le préciser. Lancer aussi l'audit du gestionnaire de paquets (`npm audit` ou équivalent) et relever les failles graves.
38. **Domaine et paiement.** Verrou contre le transfert du domaine actif (statut `clientTransferProhibited` dans le WHOIS/RDAP, quand l'extension le gère) et renouvellement automatique. Si le site encaisse : contrôles antifraude du prestataire de paiement activés. Un site sur un sous-domaine d'hébergeur n'est pas concerné par la partie domaine.

## Tester les abus sans dégât

- **Uniquement le site de l'utilisateur**, en local ou en préproduction, avec des comptes et des données de test et le mode test du prestataire de paiement. Vérifier d'abord que cet environnement n'écrit pas dans la base de production.
- **En production**, se limiter à des lectures simples : `/.env`, `/.git/HEAD`, `/admin` sans être connecté. Les autres essais demandent l'accord explicite de l'utilisateur.
- **Force brute et coupons** : une dizaine d'essais suffit à prouver que la limite existe ou manque. Ne jamais saturer un service.
- **Sans environnement de test**, juger sur le code serveur et l'écrire dans la colonne Preuve : « vérifié par lecture du code, non testé ».
- Supprimer les comptes et contenus de test créés.

## Format du rapport

Commencer par le verdict en une ligne, puis le tableau des 38 points, puis les corrections à faire, classées.

```
# Checklist de lancement : [nom du site] ([date])

**Verdict : [Prêt / Prêt sous réserve / Pas prêt]** : X OK, Y à corriger, Z à confirmer, W sans objet.

| # | Point | Statut | Preuve |
|---|-------|--------|--------|
| 1 | Politique de confidentialité | ✅ OK | `app/confidentialite/page.tsx`, liée dans le pied de page |
| 4 | Secrets côté client | ❌ À corriger | Clé `sk_live_…` dans `lib/paiement.ts:12` |
| 5 | HTTPS imposé | ⏳ À confirmer en prod | HSTS configuré, redirection non testable en local |
| 18 | Anti-spam | ➖ Sans objet | Aucun formulaire public |
| 22 | Données d'un autre utilisateur | ❌ À corriger | `GET /api/commandes/42` renvoie la commande d'un autre compte, `app/api/commandes/[id]/route.ts:8` |

## À corriger avant la mise en ligne (bloquant)
1. [Point n°] : problème, fichier:ligne, correction proposée

## À améliorer (non bloquant)
1. …

## À confirmer (en production ou dans les réglages)
1. …
```

Les quatre statuts possibles : ✅ OK, ❌ À corriger, ⏳ À confirmer (testable seulement en production, ou réglage auquel Claude n'a pas accès), ➖ Sans objet. Sont **bloquants** : un secret exposé (point 4), une page légale obligatoire absente (1, 2), des traceurs sans consentement (3), un formulaire sans validation serveur (17), tout abus des points 21 à 33 qui aboutit ou que le code laisse clairement passer, une redirection ouverte (35) ou un fichier privé accessible (36) avérés. Une simple défense supplémentaire absente (une CSP, par exemple) n'est pas bloquante. Le reste se classe selon l'impact réel sur le visiteur.

Ne jamais afficher un secret en entier dans le rapport : montrer les premiers caractères et l'emplacement suffit.

## Après les corrections

Revérifier chaque point corrigé avec la même preuve qu'à l'audit, puis redonner le tableau mis à jour. Un point n'est « OK » qu'après cette revérification.
