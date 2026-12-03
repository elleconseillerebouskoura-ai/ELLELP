# ELLE Bouskoura — Landing offre de fin d'année (V4)

Offre : **6 500 DH — 12 mois + 3 mois offerts (15 mois)**, du 4 au 30 décembre 2026 · « 2027, c'est votre année. Commencez par vous. »
Même structure, couleurs et système que la V3 validée : noir, rose du logo (#EE529B), or rosé en détails, Montserrat + Allura.
Photo du haut : les 4 coachs, recadrée avec un léger étalonnage (contraste, teinte rose douce dans les ombres, fondu vers le noir).

## Contenu (20 fichiers)

```
site/                       ← dossier publié par Netlify
  index.html                landing (formulaire en premier)
  merci.html                remerciement + redirection WhatsApp
  admin/index.html          admin : statistiques + leads
  politique-de-confidentialite.html
  config.js                 réglages : URL Apps Script, WhatsApp, Meta Pixel
  favicon.png · apple-touch-icon.png · robots.txt
  img/                      images WebP optimisées + logo + image de partage
apps-script/Code.gs         sauvegarde du script Google (déjà en place, rien à recoller)
netlify.toml                config Netlify
```

Admin : https://ellebouskoura.com/admin/ — mot de passe `ElleDuo-3699`.

## Mise en ligne

1. **GitHub** : envoyer le contenu du zip à la racine du repo (`site`, `apps-script`, `netlify.toml`, `README.md`), en remplaçant les fichiers existants. Netlify republie tout seul.
2. **Apps Script** : rien à faire. Le script Google déjà en ligne fonctionne tel quel avec cette version.
3. **Nettoyage conseillé sur GitHub** (facultatif) : supprimer les anciens fichiers inutilisés : dans `site/img/` tous les `.jpg` sauf `og-fin-annee.jpg`, plus `duo-1254.webp`, `og-pink-friday.jpg`, `logo-elle.png` ; et `site/favicon.svg`.

## Optimisation

- Poids de la page : ~110 Ko au premier affichage (photo 33 Ko, logo 12 Ko en WebP), ~420 Ko page entière, photos du club chargées au défilement.
- Aucune librairie JavaScript, aucun framework.

## Suivi

Meta Pixel 1930646244551236 : PageView, ViewContent, LeadFormStart, ClicCTA, **Lead** (page merci, avec eventID, valeur 6 500 MAD), Contact (WhatsApp / appel).
