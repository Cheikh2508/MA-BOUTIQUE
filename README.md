# SEN INFORMATIQUE – Gestion de boutique

Application web de gestion (ventes, stock, clients, réparations) pour la boutique
SEN INFORMATIQUE, Mbour, Sénégal.

> Ce README est provisoire (étape 2). La version complète avec le guide GitHub et
> Vercel sera fournie à la dernière étape.

## Démarrage rapide (en local)

1. Créez un projet gratuit sur https://supabase.com
2. Dans Supabase : **SQL Editor > New query**, collez le contenu de `supabase/schema.sql`, puis **Run**.
3. Dans Supabase : **Authentication > Providers > Email** : désactivez « Allow new users to sign up »
   (seul l'admin créera les comptes).
4. Dans Supabase : **Authentication > Users > Add user** : créez votre compte (email + mot de passe,
   cochez « Auto Confirm User »). **Le premier compte créé devient automatiquement administrateur.**
5. Copiez `.env.example` en `.env.local` et remplissez les clés
   (Supabase > Project Settings > API).
6. Installez et lancez :

```bash
npm install
npm run dev
```

Ouvrez http://localhost:3000/connexion
