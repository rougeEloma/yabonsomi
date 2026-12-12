# Contexte du projet — Services ya Bonsomi

Marketplace de services pour Kinshasa (RD Congo). Les clients trouvent, comparent et contactent sur WhatsApp
des prestataires indépendants, qui fixent eux-mêmes leurs prix et conditions. Porté par le Collectif Fayae.

- Nom du site : **Services ya Bonsomi** · nom court : **yabonsomi**
- Dépôt : `rougeEloma/yabonsomi` · Netlify : projet `yabonsomi` (https://yabonsomi.netlify.app)
- Domaine `yabonsomi.com` : chez Hostinger, **pas encore connecté** à Netlify (prévenir le créateur au bon moment).
- Langue de l'interface : français. Devise affichée : USD.

## Identité visuelle (non négociable)

- Couleurs : marine `#013879`, bleu roi `#2B4E93`, moutarde `#EDB221`, crème `#FFF4DA`, jaune pâle `#FFDE8F`,
  marine profond `#041944`, nuit `#131E30`, gris anneau `#F3F3F3`, blanc. Sur fond jaune : texte marine, jamais blanc.
- Polices : Inter 700/800 (titres, souvent en capitales), Open Sans 400/600/700 (texte).
- Logo : `public/logo.png` / `logo.webp` (trois oiseaux, nœud papillon). Ne pas le modifier.
- Accroches officielles dans `src/core/config.ts`, reprises **telles quelles** (« cliques », « COMMENT CA MARCHE ? »
  compris) tant que le créateur n'a pas validé de correction.

## Décisions techniques

- Web : React (Vite + TypeScript). Mobile plus tard : React Native avec **Expo**.
  → Garder la logique, les types et l'accès aux données dans `src/core` (aucun import web) pour la partager.
  → Les pages publiques doivent être bien référencées (Google Ads + SEO « service + ville ») : prévoir un pré-rendu.
- Base de données / authentification / stockage : **Supabase**, organisation « ya bonsomi », projet `YABONSOMI`
  (ref `shpdggjmhgqfvxckzxnz`, région eu-west-1, offre gratuite). Ne jamais toucher au projet « AGEP Gestion ».
- E-mails : **Resend** (envoi depuis un sous-domaine, ex. `send.yabonsomi.com`, pour ne pas toucher aux boîtes Hostinger).
- Déploiement : **Netlify**.
- Les droits d'accès sont appliqués dans la base (RLS Supabase), pas seulement dans l'interface.

## Contacts et e-mails

- **Aucun numéro de téléphone de service client** sur le site pour l'instant (le +243 829 793 378 est à retirer).
- `client@yabonsomi.com` : relation client (des alias seront créés). Les nouveaux tickets du service client y sont
  aussi envoyés par e-mail.
- `gestion@yabonsomi.com` : administration.

## Comptes, rôles et pages

- Un seul compte par personne ; un client peut activer un profil prestataire.
- Rôles : client, prestataire, service client (2 personnes au début), super admin.
- **Contacter un prestataire ne demande pas de compte** (bouton WhatsApp libre). Le compte sert pour les avis,
  favoris et la publication de services.
- Pages : accueil (les 4 catégories les plus fournies + bouton vers toutes les catégories), catégories, services
  (catalogue + fiche), inscription/connexion, tableau de bord client/prestataire, tableau de bord service client,
  tableau de bord super admin.

## Authentification et notifications

- Objectif à terme : inscription et connexion **par WhatsApp** (code envoyé via l'API WhatsApp Cloud de Meta,
  puis inscription directement dans WhatsApp). Les Congolais ont rarement un e-mail.
- **Pour l'instant : tout doit être gratuit et simple** (tests, premiers prestataires). Pas de SMS ni de WhatsApp payant.
- Notifications prévues sur trois canaux : WhatsApp (plus tard), e-mail (Resend), dans l'application.
- Vérification des prestataires : carte d'électeur ou passeport, **plus tard**. Pour l'instant, pas de pièces demandées.

## Modèle économique

- **Gratuit pour tous pendant les 8 premiers mois de l'application web.** La date de départ sera fixée plus tard
  par le créateur : la garder configurable et afficher aux prestataires « Gratuit jusqu'au … ».
- Ensuite : **abonnement mensuel pour les prestataires**, trois formules : **2,99 $**, **5,99 $**, **9,99 $** par mois
  (contenu de chaque formule pas encore défini : ne pas l'inventer). Les clients restent gratuits.
- Paiement en ligne (abonnements, transactions) : **phase ultérieure** ; Stripe n'est probablement pas disponible
  pour un compte en RDC, prévoir le mobile money (M-Pesa, Orange Money, Airtel Money) via un agrégateur.

## Contraintes du marché

- Mobile d'abord, connexions lentes et chères : pages légères, images en WebP, peu de JavaScript.
- WhatsApp est le canal principal de contact et d'acquisition (pubs Click-to-WhatsApp, Google Ads).
- Objectif marketing : 800 nouveaux membres par mois → inscription la plus courte possible.
