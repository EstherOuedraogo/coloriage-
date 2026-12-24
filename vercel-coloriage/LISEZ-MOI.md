# Livre de coloriage de Noël — version Vercel

100 dessins, 10 musiques, galerie personnelle et galerie partagée entre tous les enfants.

## Mettre en ligne (environ 15 minutes, gratuit)

1. Créez un compte gratuit sur **github.com** et sur **vercel.com** (connectez-vous à Vercel avec GitHub).
2. Sur GitHub : **New repository**, nommez-le `coloriage-noel`, puis **Add file → Upload files** et glissez-y le contenu de ce dossier (les dossiers `public` et `api` et les fichiers `vercel.json` et `package.json`). Validez avec **Commit changes**.
3. Sur Vercel : **Add New → Project**, choisissez le dépôt `coloriage-noel`, laissez les réglages par défaut (Framework : *Other*), puis **Deploy**.
4. **Base de données de la galerie** : dans votre projet Vercel, ouvrez l'onglet **Storage** (ou **Marketplace**), choisissez **Upstash Redis** (offre gratuite), créez-la et connectez-la au projet. Vercel ajoute tout seul les variables `KV_REST_API_URL` et `KV_REST_API_TOKEN`.
5. **Settings → Environment Variables**, ajoutez :
   - `ADMIN_KEY` : un mot de passe de votre choix (c'est votre clé animateur) ;
   - `MODERATE` = `1` (recommandé) : chaque dessin partagé attend votre approbation avant d'apparaître.
6. **Deployments → ⋯ → Redeploy** pour que les variables soient prises en compte.
7. Ouvrez votre lien (par exemple `https://coloriage-noel.vercel.app`). C'est ce lien que vous donnerez sur Chariow.

## Pour les parents (à mettre dans le guide du produit)
- Ouvrir le lien sur la tablette. Sur iPad : bouton Partager → **Sur l'écran d'accueil**. Sur Android (Chrome) : menu ⋮ → **Ajouter à l'écran d'accueil** / **Installer l'application**.
- Après la première ouverture, les dessins et les musiques fonctionnent aussi sans Internet. Seule la galerie de tous demande une connexion.

## Mode animateur (vous)
Ouvrez `https://votre-lien/#admin`, allez dans **Galerie de tous**, saisissez votre clé : vous voyez les dessins en attente, vous pouvez les **approuver** ou les **retirer**.

## Sécurité des enfants
- Aucun compte, aucune photo, aucun texte libre : seulement le prénom (20 lettres max) et les couleurs.
- Un enfant ne partage qu'après confirmation (« à faire avec l'accord d'un parent »).
- Maximum 12 partages par heure et par connexion. Une liste de mots interdits bloque les prénoms grossiers (elle n'est pas exhaustive : gardez `MODERATE=1`).

## Contenu
- `public/` : le site (page, dessins, musiques, installation sur tablette).
- `api/gallery.js` : la galerie partagée (Upstash Redis).
