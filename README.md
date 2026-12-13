# 🎣 Hameçon — CTF phishing

CTF en français, jouable entièrement dans le navigateur, sur le thème du **phishing vu des deux côtés** : reconnaissance, analyse d'un vrai email malveillant, campagne de sensibilisation simulée et rapport de recommandations.

Tu es auditeur·rice junior chez **Nasse & Ligne**, mandaté·e par **Valdorne Logistique**, une PME de transport qui vient d'être visée par un email de phishing.

## Jouer

- En ligne : activer GitHub Pages sur la branche `main` puis ouvrir `https://vbenji23.github.io/hamecon-ctf/`
- En local : ouvrir `index.html` dans un navigateur. Rien à installer.

La progression est sauvegardée dans le navigateur (localStorage).

## Contenu

| Acte | Thème | Flags |
|---|---|---|
| I · Préparation | Règles d'engagement, OSINT, métadonnées, DNS (SPF / DKIM / DMARC), domaines sosies IDN | 5 |
| II · Analyse | En-têtes email, liens trompeurs, macro VBA obfusquée, quishing | 4 |
| III · Campagne | Choix d'un prétexte éthique, analyse des résultats | 2 |
| IV · Rapport | Recommandations de remédiation | 1 |

**12 flags, 1550 points.** Format : `HAMECON{...}` (insensible à la casse). Chaque défi propose un indice qui coûte 25 % de ses points.

## Outils conseillés

CyberChef, un décodeur punycode, un lecteur de QR code, un tableur, les outils de développement du navigateur.

## Notions abordées

OSINT · format d'adresses email · métadonnées de documents (exiftool) · SPF, DKIM, DMARC · homoglyphes et punycode · Certificate Transparency · lecture des en-têtes `Received` · redirections et encodages d'URL · macros Office (olevba, `Chr()`, `StrReverse`) · quishing · métriques d'une campagne de sensibilisation · MFA résistante au phishing · Mark of the Web.

## Avertissement

Tout est fictif : entreprise, personnes, domaines (`.example`) et adresses IP (plages de documentation RFC 5737). Le jeu ne contient aucune page de collecte d'identifiants ni aucun code malveillant fonctionnel. Il sert à apprendre à **reconnaître et contrer** le phishing.

Les flags sont vérifiés par empreinte SHA-256 : lire le code source ne donne pas les réponses.

---
Projet réalisé par Benjamin Vincenti — étudiant en cybersécurité à Guardia Cyber School.
