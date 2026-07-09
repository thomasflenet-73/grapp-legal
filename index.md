---
title: Politique de confidentialité
---

# Politique de confidentialité — Grapp'

*Dernière mise à jour : 10 juillet 2026*

Grapp' est une application mobile qui met en relation des voisins pour vendre ou donner les surplus de leurs jardins (fruits, légumes, herbes, plantes et graines). Cette politique explique, en français simple, quelles données nous collectons, pourquoi, combien de temps nous les gardons et quels sont vos droits.

Notre principe de départ : **collecter le strict minimum**. Pas de publicité, pas de revente de données, pas de traceurs, pas d'outils d'analyse tiers.

## 1. Qui est responsable de vos données ?

Le responsable du traitement est :

**Thomas Flenet** — éditeur de l'application Grapp'
Contact : **thomas.flenet73@gmail.com**

Pour toute question sur vos données ou pour exercer vos droits, écrivez à cette adresse.

## 2. Les données que nous collectons

### Votre compte
- **Adresse e-mail** et **mot de passe** (stocké uniquement sous forme chiffrée, nous ne pouvons pas le lire).
- **Pseudo** (visible des autres utilisateurs) et **photo de profil** (facultative).
- **Numéro de téléphone** : facultatif, et s'il est renseigné, **il n'est jamais visible d'aucun autre utilisateur**.
- **Quartier** : le nom et le point central de votre quartier (par exemple « Chambéry — Bissy »). **Jamais votre adresse, jamais votre position exacte.**

### Votre localisation — ce que nous ne stockons pas
La protection de votre position est notre priorité, parce que Grapp' organise des rencontres entre voisins :

- Votre position GPS sert uniquement, au moment où vous l'utilisez, à déterminer votre quartier ou à trier les annonces par distance. **Elle n'est jamais enregistrée.**
- Seul le point central de votre **quartier** est conservé — une zone, pas un point précis.
- Les distances affichées sont approximatives (« à ~1,2 km »), jamais un point sur une carte.
- Les photos que vous publiez sont **ré-encodées avant l'envoi : les métadonnées (dont les coordonnées GPS intégrées par votre téléphone) sont supprimées**.
- Votre adresse de retrait exacte n'existe nulle part dans nos bases : si vous choisissez de la donner, c'est vous qui l'écrivez librement dans la messagerie, à la personne de votre choix, après une réservation.

### Votre activité dans l'app
- **Annonces** : titre, description, photos, catégorie, poids, prix, quartier de publication.
- **Réservations** : annonce concernée, montants, dates, statut, code de retrait.
- **Messages** échangés avec les autres utilisateurs (texte uniquement). Ils ne sont lisibles que par les deux participants — et par la modération en cas de signalement.
- **Avis** : note (1 à 5) et commentaire éventuel, liés à une transaction réellement conclue.
- **Signalements** que vous déposez ou qui visent votre contenu, et les décisions de modération associées.
- **Blocages** : la liste des utilisateurs que vous avez bloqués (invisible pour eux).

### Notifications
- Un **jeton technique d'appareil** (fourni par Expo/Apple/Google) pour vous envoyer les notifications push : nouvelle réservation, nouveau message, rappels. Uniquement des notifications liées à votre activité — **jamais de publicité**. Il est supprimé quand vous vous déconnectez.

### Paiement en ligne — jamais chez nous
Le paiement en ligne est opéré par **Stripe**, notre prestataire de paiement :

- **Votre numéro de carte ne touche jamais nos serveurs** : il est saisi directement dans le module de paiement Stripe.
- Pour les vendeurs qui activent le paiement en ligne : la vérification d'identité (KYC) et l'IBAN sont collectés **directement par Stripe**, qui agit alors aussi comme responsable de traitement selon sa propre politique de confidentialité ([stripe.com/fr/privacy](https://stripe.com/fr/privacy)).
- Nous ne conservons que les références techniques des transactions (identifiants, montants, statuts) — jamais de données bancaires.

### Données techniques
- Journaux techniques (logs) des serveurs, conservés 30 jours, sans contenu de messages, sans position et sans données bancaires.

## 3. Pourquoi nous utilisons ces données

| Utilisation | Base légale |
|---|---|
| Fournir le service : compte, annonces, recherche par quartier, réservations, messagerie, avis, notifications liées à votre activité | Exécution du contrat (nos conditions d'utilisation) |
| Traiter les paiements en ligne, les remboursements et les virements aux vendeurs | Exécution du contrat |
| Conserver les traces comptables des ventes en ligne | Obligation légale |
| Modérer les contenus, traiter les signalements, prévenir la fraude et les abus (limite de tentatives sur le code de retrait, plafonds d'activité, filtre de contenus) | Intérêt légitime (sécurité et confiance entre utilisateurs) |
| Sécuriser le service (journaux techniques) | Intérêt légitime |

Nous ne prenons **aucune décision entièrement automatisée** ayant des effets juridiques sur vous : les décisions de modération sont prises par un humain.

## 4. Combien de temps nous gardons vos données

Les durées ci-dessous sont appliquées automatiquement par des purges quotidiennes :

| Donnée | Durée de conservation |
|---|---|
| Compte et profil | Tant que le compte est actif, puis **suppression après 3 ans d'inactivité** (sans connexion) |
| Annonces expirées et leurs photos | **12 mois** |
| Messages | **12 mois** après le dernier message de la conversation |
| Réservations sans paiement en ligne | **12 mois** après leur clôture |
| Réservations payées en ligne | **5 ans** (durée de prescription légale) — en cas de suppression de compte, elles sont **anonymisées** : les montants et dates restent comme écriture comptable, votre identité en est coupée |
| Notifications envoyées | **30 jours** |
| Journaux techniques | **30 jours** |
| Données bancaires (carte, IBAN, pièces d'identité) | **Jamais stockées chez nous** — conservées par Stripe selon ses obligations légales propres |

## 5. Qui a accès à vos données

Vos données ne sont **ni vendues, ni louées, ni partagées à des fins publicitaires**. Elles sont traitées par trois prestataires techniques (sous-traitants), chacun lié par un contrat de protection des données :

| Prestataire | Rôle | Localisation |
|---|---|---|
| **Supabase** | Hébergement de la base de données, des photos et de l'authentification | Union européenne (Paris) |
| **Stripe** | Paiements, remboursements, virements, vérification d'identité des vendeurs | Voir la politique Stripe (transferts encadrés par des clauses contractuelles types) |
| **Expo** (avec Apple et Google) | Acheminement des notifications push | États-Unis (transferts encadrés par des clauses contractuelles types) |

Les autres utilisateurs voient uniquement : votre pseudo, votre photo de profil, votre quartier, vos annonces publiées, votre note moyenne et vos avis publiés. Vos coordonnées (e-mail, téléphone) ne sont jamais visibles.

Nous pouvons enfin être amenés à communiquer des données aux autorités lorsque la loi l'exige.

## 6. Vos droits

Vous disposez des droits suivants sur vos données : **accès, rectification, effacement, limitation, opposition et portabilité**.

- **Supprimer votre compte** : directement dans l'app, Profil → « Supprimer mon compte ». La suppression est immédiate et définitive : profil, annonces, photos, messages et blocages sont effacés. Deux exceptions prévues par la loi : les traces comptables des ventes en ligne sont conservées **anonymisées** (5 ans), et les avis que vous avez laissés à d'autres restent affichés sous « Utilisateur supprimé », sans lien avec vous.
- **Modifier vos informations** : pseudo, photo, téléphone et quartier se modifient directement dans l'app.
- **Pour tout le reste** (copie de vos données, opposition, question) : écrivez-nous à l'adresse de contact indiquée en section 1. Nous répondons sous un mois au plus.

Si vous estimez que vos droits ne sont pas respectés, vous pouvez adresser une réclamation à la **CNIL** ([cnil.fr](https://www.cnil.fr)).

## 7. Sécurité

- Chaque donnée n'est accessible qu'à son propriétaire ou aux personnes concernées (règles d'accès appliquées directement par la base de données et testées automatiquement).
- Connexions chiffrées de bout en bout entre l'app et nos serveurs (HTTPS).
- Mots de passe chiffrés, jamais lisibles, avec vérification contre les mots de passe compromis connus.
- Codes de retrait générés aléatoirement côté serveur, avec blocage après 5 tentatives erronées.

## 8. Âge minimum

Grapp' n'est pas destinée aux moins de 15 ans. L'activation du paiement en ligne (vente) est réservée aux personnes majeures, conformément aux conditions de Stripe.

## 9. Évolutions de cette politique

Si cette politique évolue de manière substantielle, la date de mise à jour en tête de document sera modifiée et vous en serez informé·e dans l'app. La version en ligne fait foi.
