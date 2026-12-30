# Doc2APK — PDF ou DOC → application Android

**Doc2APK 224** est une application Android qui fabrique elle-même des APK, sur le téléphone, sans ordinateur et sans Internet.

Vous choisissez un document, vous donnez un nom à l'application, un nom d'éditeur et un logo : l'atelier produit un APK signé, prêt à installer.

## Ce que fait l'atelier

1. **Le document** : PDF (chaque page devient une image nette), Word **.docx** (texte, titres, gras, italique, listes, tableaux) ou **.txt**.
2. **Nom de l'application** : c'est le nom sous l'icône du téléphone.
3. **Nom de l'éditeur** : affiché « votre nom · Droits réservés » en bas de chaque page de l'application générée.
4. **Logo** : votre image devient l'icône de l'APK (5 tailles : 48, 72, 96, 144, 192 px). Sans image et pour un PDF, la première page du PDF sert d'icône ; pour un DOCX ou un TXT, le logo Doc2APK est utilisé.
5. **Générer l'APK** : l'application est compilée, signée, puis enregistrée dans **Téléchargements/Doc2APK**. Les boutons *Installer maintenant* et *Partager l'APK* apparaissent.

L'application générée fonctionne **hors ligne**, ne demande **aucune permission** (ni Internet, ni fichiers) et affiche le document en plein écran avec le titre en haut et l'éditeur en bas.

## Installation de Doc2APK

1. Ouvrez le lien de l'APK dans Chrome sur Android.
2. Téléchargez le fichier, puis « Installer ».
3. Si Android demande d'autoriser les sources inconnues, acceptez.
4. Android 6.0 (API 23) ou plus récent.

## Comment l'atelier compile-t-il ?

L'APK de l'atelier contient un **modèle** WebView minuscule (AndroidManifest binaire, resources.arsc, classes.dex) et le moteur écrit en Java :

- `AxmlStrings` — remplace le nom de l'application et le nom de paquet dans le manifeste binaire (AXML) sans aapt2 ;
- `ZipWriter` — réécrit l'archive APK (alignement 4 octets de `resources.arsc`) ;
- `V1Signer` — signe l'APK au format JAR v1 : `MANIFEST.MF`, `CERT.SF` et bloc PKCS#7 (DER construit à la main, RSA SHA-256) ;
- `ApkCore` — injecte le document, l'icône et la page HTML.

Chaque nom d'application donne un identifiant de paquet stable : deux compilations du même nom se mettent à jour l'une l'autre (même signature).

## Limites connues

- Le format **.doc** (Word 97-2003) n'est pas pris en charge : enregistrez-le en **.docx** ou en **PDF**.
- PDF : 400 pages maximum ; au-delà de 50 pages, la résolution est réduite pour garder un APK raisonnable.
- Les images incorporées dans un .docx ne sont pas reprises (le texte, les titres et les tableaux le sont).
- L'APK est signé en v1 (schéma JAR) ; il est accepté par Android 6 à Android 15 (targetSdk 29).
- Version 1.1 : correction de l'encodage des textes français de l'atelier, pied de page « Nom · Droits réservés », première page du PDF utilisée comme icône quand aucun logo n'est choisi.
- Version 1.2 : nouvelle icône Doc2APK (l'image envoyée par l'utilisateur) et signature « Edit BY Idrissa » en bas de l'atelier.
- Version 1.3 : l'application s'appelle désormais « Doc2APK 224 ».
- Version 1.6 : sélection du logo corrigée (sélecteur d'images compatible avec plus de téléphones, lecture robuste de l'image, messages clairs) et feuilletage du livre deux fois plus rapide (0,28 s).
- Version 1.5 : les PDF se feuillettent comme un livre (une page à la fois, animation de tourne-page, balayage du doigt, boutons ‹ et ›, page X / N) ; mention du bas corrigée en « Droits réservés ».
- Version 1.4 : nouvelle icône — robot Android sur un document PDF bleu (l'image envoyée par l'utilisateur), arrondie sur fond transparent.

## Vérifications faites avant livraison

- APK de l'atelier : `apksigner verify` OK, badging aapt2 OK, permissions : installation de paquets (API 26+) et écriture dans Téléchargements (API 23-28 uniquement).
- Moteur testé sur ordinateur (JVM) : un APK de démonstration a été généré, signé, puis vérifié : `apksigner verify` → « Verifies », schéma v1 vrai, nom « Mon Document de Test — Édition 2027 » et paquet patché correctement.


## Version HTML (web)

Doc2APK 224 existe aussi en version web, à ouvrir dans Chrome (téléphone ou PC) : https://issatenor2023-ui.github.io/doc2apk/

- Choisissez un PDF, un DOCX ou un TXT, puis un nom d'application, un nom d'éditeur et un logo (facultatif).
- L'application HTML autonome est fabriquée dans le navigateur : un PDF devient un livre numérique au feuilletage papier (la feuille se courbe, suit le doigt et projette son ombre), un DOCX garde titres, gras, italique, listes et tableaux, un TXT donne des paragraphes.
- Téléchargez le fichier .html obtenu, ouvrez-le hors ligne ou partagez-le ; le pied de page affiche « votre nom · Droits réservés ».
- Tout se passe dans le navigateur, aucune donnée n'est envoyée. Signature : Idrissdev 2027.


## Nouveau en 1.7 (versionCode 8) — feuilletage papier

- Les applications PDF se feuillettent comme un vrai livre : la feuille se plie et se courbe (moteur StPageFlip), avec ombre portée et page suivante révélée pendant le mouvement.
- Actions réelles : balayage rapide du doigt, glisser lent qui plie la feuille sous le doigt, clic/tap à droite ou à gauche, boutons ‹ › et flèches du clavier.
- Feuilletage rapide (environ une demi-seconde), file d'attente des appuis rapides, compteur Page X / N et pied de page « Nom de l'éditeur · Droits réservés ».
- La version HTML pour PC (https://issatenor2023-ui.github.io/doc2apk/ — https://tinyurl.com/2574cl37) embarque le même lecteur : téléchargez le fichier, double-cliquez-le dans Chrome, choisissez un PDF, DOCX ou TXT et générez une application HTML autonome à feuilleter. Testé sur PC (Chrome) : sélection réelle des fichiers, génération en moins d'une seconde, téléchargement et lecture. Signature : Idrissdev 2027.
