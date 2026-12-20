# e-DIPLÔMES — Authentification de diplômes (MESRS, Côte d'Ivoire)

Application web statique (un seul fichier `index.html`) : **espace public** de vérification par numéro de diplôme et **espace administrateur** protégé par mot de passe (code **2019**).

## Contenu
- `index.html` — l'application complète (public + administrateur, attestation A4, cachet, QR code)
- `schema.sql` — tables, règles d'accès (RLS) et fonction de vérification publique pour Supabase
- `.nojekyll`, `.gitignore` — pour l'hébergement GitHub Pages

## 1. Base de données en ligne (Supabase, gratuit)
1. Créez un projet sur supabase.com, ouvrez *SQL Editor*, collez `schema.sql` et exécutez.
2. *Authentication > Users > Add user* : e-mail `admin@e-diplomes.ci`, mot de passe `2019-MESRS-eDiplomes` (code d'accès + `PIN_SUFFIX`), cochez « Auto Confirm User ».
3. Exécutez : `insert into public.admins(email) values ('admin@e-diplomes.ci');`
4. Désactivez les inscriptions publiques (*Authentication > Providers > Email > Allow new users to sign up*).
5. Dans `index.html`, renseignez `SUPABASE_URL` et `SUPABASE_ANON_KEY` (*Project Settings > API*). La clé « anon » est publique par conception : la sécurité repose sur les règles RLS du schéma.

Sans ces deux valeurs, l'application fonctionne en **mode démo** (données locales au navigateur ; code administrateur : 2019).

## 2. Hébergement sur GitHub Pages (gratuit)
1. Créez un dépôt GitHub (ex. `e-diplomes`), puis *Add file > Upload files* et déposez **le contenu** de ce dossier (le fichier `index.html` doit être à la racine).
2. *Settings > Pages* : Source = « Deploy from a branch », branche `main`, dossier `/ (root)`, **Save**.
3. Après 1 à 2 minutes, le site est disponible sur `https://VOTRE-COMPTE.github.io/e-diplomes/`.
4. Dans Supabase (*Authentication > URL Configuration*), ajoutez cette adresse comme « Site URL ».

Les liens de vérification partagés ont la forme `https://VOTRE-COMPTE.github.io/e-diplomes/#v-NUMERO`.

## 3. Alternatives : Netlify ou Vercel
Glissez-déposez le dossier sur Netlify Drop, ou lancez `vercel --prod`. Aucun build n'est nécessaire.

## Attestation et cachet
- Mise en page calquée sur l'attestation de référence (A4). Export PDF : bouton « Télécharger / Imprimer en PDF », puis « Enregistrer au format PDF » (A4, marges : aucune).
- Champs vides remplis depuis l'espace administrateur : nom du pays (en-tête), nom du ministère (en-tête et cachet ; la phrase sous le titre le reprend aussi, avec un champ facultatif pour l'écrire autrement), nom du directeur, ainsi que tous les champs du diplôme.
- Le cachet reprend le cachet scanné d'origine ; seul le nom du ministère (bande extérieure) est écrit dynamiquement. Un cachet personnalisé peut être téléversé depuis le tableau de bord.

## Sécurité
Un code à 4 chiffres reste faible : choisissez de préférence un mot de passe plus long (modifiez le mot de passe du compte technique dans Supabase et adaptez `PIN_SUFFIX`).

## Mise à jour d'une base existante
Si la table `diplomes` existe déjà, exécutez la commande `alter table` indiquée en bas de `schema.sql`, puis ré-exécutez la fonction `verifier_diplome`.
