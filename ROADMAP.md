# IOZO / OSINT Curriculum — Roadmap V1.2

**1er décembre 2026 – 22 mai 2027** · 24 semaines d’enseignement · 144 unités pédagogiques · 480 h indicatives (20 h/semaine, pauses comprises) · marge de professionnalisation du 17 au 22 mai.

> La méthode et le droit ne sont pas des matières isolées : ils accompagnent chaque recherche, challenge et enquête.

[Accueil](README.md) · [Progression](PROGRESS.md) · [Méthodologie](METHODOLOGY.md) · [Éthique](ETHICS.md) · [Modèle de rapport](templates/investigation_template.md)

## 01 / Principes pédagogiques

- Théorie en micro-séquences de 5 à 15 minutes, suivie d’une démonstration ou d’une application immédiate ; pas de bloc théorique prolongé.
- Alterner méthodologie, droit, recherche documentaire, techniques, CTF et enquêtes. Réviser régulièrement les acquis (J+1, J+7, J+30).
- Chaque compétence est enseignée avant d’être évaluée. Les exercices précisent les outils autorisés, le périmètre, le livrable et le barème.
- Aucun indice ni correction d’un exercice évalué avant la remise ; distinguer les travaux guidés des travaux autonomes.
- Droit et éthique : contrôle avant collecte, avant conservation et avant diffusion. Si le cadre n’est pas clair, suspendre l’action et vérifier les textes applicables.
- Sources : privilégier les textes officiels, documents primaires, archives et références techniques ; citer précisément titre, auteur, URL, date, passage et limites. Vérifier les versions des textes juridiques lors de chaque leçon.
- CTF : commencer dès la semaine 1, avec des mini-challenges construits sur les acquis ; augmenter la difficulté sans sacrifier la méthode.
- Enquêtes : passer progressivement de corpus fictifs à des sujets documentaires réels d’intérêt public, puis à une investigation finale encadrée.
- Oz : intégrer une fonctionnalité seulement après maîtrise manuelle ; documenter et tester. Le développement reste au service de l’apprentissage.
- Publication : vérifier la confidentialité, les droits et les règles de chaque plateforme ; aucune donnée personnelle inutile, aucune solution de CTF interdite de publication.

## 02 / Cadence hebdomadaire

Rythme indicatif : 4 h par jour sur 5 jours, ajustable à la disponibilité et à la concentration. Une semaine peut être prolongée pour consolider des acquis ; aucun rattrapage massif obligatoire.

| Activité | Temps cible |
|---|---:|
| Micro-cours de méthode, droit et techniques | 3 h |
| Recherche, exercices et enquêtes | 8 h |
| CTF / mini-challenges | 3 h |
| Corrections, révisions et évaluations | 2 h |
| Documentation, portfolio et Oz | 1 h |
| Pauses | 3 h |
| **Total** | **20 h** |

Les 14 h actives autres que la théorie (pratique, CTF, correction et documentation) privilégient l’apprentissage par l’action. Environ 11 h sont consacrées directement à la recherche, aux exercices et aux CTF.

Une séance peut alterner : 10 min de théorie → 10 min de démonstration → 20 min d’application → 10 min de correction → 10 min de pause. Une enquête plus longue est découpée en objectifs courts. Le format n’est pas rigide.

| Jour type | Alternance proposée |
|---|---|
| J1 | Méthode + recherche + exercice court |
| J2 | Droit appliqué + CTF |
| J3 | Technique ou recherche de sources + enquête |
| J4 | Méthode appliquée + CTF ou enquête |
| J5 | Rapport, correction, révision, documentation et Oz |

Les CTF sont proposés au niveau des compétences acquises ; les examens de phase remplacent une partie des activités habituelles. Des jours de repos et de rattrapage sont possibles, notamment pendant les fêtes.

## 03 / Fils conducteurs

| Code | Compétence |
|---|---|
| F | Fondamentaux du renseignement |
| M | Méthodologie d’investigation et analyse |
| D | Droit français, RGPD, éthique et OPSEC |
| R | Recherche de sources et d’informations |
| T | Techniques et outils OSINT |
| I | Investigation et restitution |

Chaque semaine combine des unités numérotées et des activités pratiques. Les identifiants M01–M13 désignent les micro-leçons du socle de méthode ; M14 est son évaluation (incluse dans les activités de S04). Les identifiants de suivi vont de 01.01 à 24.06.

**Migration V1.0 → V1.1 :** la leçon 01.01 conserve son identifiant ; ses exercices déjà réalisés restent dans l’historique. La leçon méthodologique M01 déjà présentée correspond désormais à 01.02. Les autres unités non commencées sont réorganisées. Les résultats existants ne sont pas transformés en validations.

**Migration V1.1 → V1.2 (2026-12-03) :** réaudit accepté par l’apprenant. S01–S04 sont conservées à l’identique, y compris leurs identifiants, contenus, évaluations et exercices. Les unités non commencées à partir de S05 sont réorganisées. Les identifiants D01–D17 des leçons de droit déjà prévues sont conservés par thème ; de nouveaux rappels juridiques sont intégrés aux techniques.

| Semaines V1.1 | Correspondance V1.2 |
|---|---|
| S01–S04 | S01–S04, inchangées |
| S05 | S05 et S07 : conservation/OPSEC et DNS |
| S06 | S08 : infrastructures |
| S07 | S09–S11 : SOCMINT en trois semaines |
| S08–S09 | S12–S13 : documents et archives |
| S10–S12 | S14–S16 : IMINT, GEOINT et chronolocalisation |
| S13 | S18 : analyse et restitution |
| S14–S17 | S19–S22 : organisations, fraude, CTI, désinformation |
| S18–S19 | S23–S24 : autonomie et examen |

Nouvelles semaines dédiées : OPSEC (S05, séparation du volet preuves), exploitation des données (S06), deux semaines supplémentaires de SOCMINT (S10–S11), transports et environnement (S17). Aucun acquis, note ni tentative n’est effacé. Les changements de numérotation concernent uniquement des unités prévues et non commencées. L’atelier AT001 reste un atelier complémentaire, pas une validation anticipée de S12.

## 04 / Calendrier détaillé

### Phase I — Fondamentaux, méthode et droit (socle)

#### S01 — Apprendre à cadrer une recherche (1–6 déc. 2026)

- **01.01** — F — Définition et histoire de l’OSINT (déjà étudiée, validation en attente)
- **01.02** — M01 — Formuler une problématique neutre, définir le périmètre et les critères d’arrêt
- **01.03** — M02 — Décomposer une affirmation en éléments vérifiables
- **01.04** — D01 — Droit français : distinguer accès, collecte, traitement et publication ; limites du mandat
- **01.05** — M03 — Construire un plan de recherche et prioriser les pistes
- **01.06** — R01 — Trouver une information et un document officiel : moteurs, mots-clés, URL et dates

**Enquête / application :** Préparer une enquête fictive sans recherche ; puis rechercher une information historique publique simple. Validation de 01.01 par exercice inédit après enseignement des prérequis, sans effacer les essais diagnostiques.

**CTF :** Deux mini-CTF : retrouver un document institutionnel et identifier l’origine d’une affirmation simple, sur corpus fourni.

**Oz / portfolio :** Aucun développement obligatoire ; utiliser le modèle de rapport existant. Atelier OPSEC : vérifier la séparation des sessions, les comptes utilisés et les informations que les outils transmettent aux tiers.

#### S02 — Apprendre à trouver et qualifier les sources (7–13 déc. 2026)

- **02.01** — M04 — Journal de recherche : requêtes, résultats négatifs et piste suivante
- **02.02** — M05 — Sources primaires, secondaires et tertiaires ; provenance et auteur
- **02.03** — M06 — Pertinence, proximité, fiabilité, limites et authenticité d’une source
- **02.04** — D02 — Vie privée et données personnelles : RGPD, finalité, minimisation et base légale
- **02.05** — R02 — Reformuler une requête, filtrer par date et domaine, varier les moteurs
- **02.06** — R03 — Trouver la source originale : sites officiels, archives, registres, publications et bibliographies

**Enquête / application :** Retrouver l’origine d’une annonce publique historique et documenter les références avec le modèle.

**CTF :** Deux mini-CTF : remonter à une source primaire ; retrouver une référence documentaire manquante.

**Oz / portfolio :** Améliorer si nécessaire la fiche source et le journal de recherche. Mini-atelier de modélisation des menaces, empreinte numérique et stockage sécurisé dans Oz.

#### S03 — Recouper et vérifier les informations (14–20 déc. 2026)

- **03.01** — M07 — Indépendance des sources et origines communes
- **03.02** — M08 — Recoupement : corroboration, contradiction et matrice affirmation-source
- **03.03** — D03 — Accès autorisé, reconnaissance passive/active, limites des systèmes informatiques ; Code pénal 323-1 et suivants
- **03.04** — R04 — Indexation du Web, opérateurs de recherche et requêtes ciblées sur des contenus publics légitimes
- **03.05** — R05 — Moteurs spécialisés, catalogues et recherche documentaire avancée
- **03.06** — R06 — Premiers pas dans les archives Web : retrouver une ancienne publication

**Enquête / application :** Vérifier une affirmation composée de plusieurs éléments ; rechercher une source contradictoire et qualifier son indépendance.

**CTF :** Deux CTF documentaires : identifier une reprise de source commune ; retrouver un document archivé.

**Oz / portfolio :** Bibliothèque de requêtes et liens entre affirmations et sources.

#### S04 — Analyser, conclure et contrôler son rapport (21–27 déc. 2026)

- **04.01** — M09 — Distinguer fait observé, témoignage, déduction et hypothèse
- **04.02** — M10 — Biais cognitifs, hypothèses concurrentes et recherche contradictoire
- **04.03** — M11 — Niveaux de confiance et limites : éviter les pourcentages arbitraires
- **04.04** — M12 — Conclusion argumentée : répondre à chaque affirmation, y compris si indéterminée
- **04.05** — D04 — Droit d’auteur, citation courte, licences et diffusion des exercices
- **04.06** — M13 — Relecture de contrôle : dates, URL, orthographe des noms, cohérence et reproductibilité

**Enquête / application :** M14 / examen de phase 1 : investigation documentaire complète sur un sujet neutre ; noter séparément autonomie et travail assisté.

**CTF :** Deux CTF courts : piège de raisonnement et source contradictoire ; aucune solution avant remise.

**Oz / portfolio :** Checklist de rapport et contrôle de publication ; pas de chantier d’interface.

### Phase II — Environnement technique, collecte et sources numériques

#### S05 — OPSEC, sécurité opérationnelle et conservation des preuves (28 déc. 2026–3 janv. 2027)

- **05.01** — M — Cycle du renseignement, mandat, actifs à protéger, modèle de menace et critères d’arrêt
- **05.02** — D05 — Conservation des données, durée, sécurité, minimisation et risques de divulgation indirecte
- **05.03** — T — Cloisonnement des environnements, comptes de laboratoire, navigateur, permissions et traces de recherche
- **05.04** — T — Flux de données des outils : requêtes DNS/HTTP, services tiers, extensions et audit des autorisations
- **05.05** — T — Préservation des sources : captures, UTC, SHA-256, originaux, copies de travail et chaîne de conservation
- **05.06** — T — Chiffrement, sauvegardes, gestion des accès et contrôle avant export ou publication

**Enquête / application :** Construire un modèle de menace pour un dossier fictif ; produire une fiche de sécurité et un registre de preuves sur des fichiers de test. Vérifier les limites de l’isolation sans toucher aux données personnelles.

**CTF :** Deux mini-CTF : repérer les risques d’un environnement simulé ; vérifier l’intégrité et la provenance d’un lot de preuves.

**Oz / portfolio :** Évaluer les frontières de confiance de Workbench, la séparation des coffres, le stockage et les exports ; documentation et tests sans données réelles.

#### S06 — Unix, Web, API et exploitation des données (4–10 janv. 2027)

- **06.01** — T — Comprendre le Web : URL, HTTP/HTTPS, en-têtes, HTML, liens et contenu rendu
- **06.02** — D06 — Conditions d’utilisation, API, collecte proportionnée, droits de réutilisation et autorisation
- **06.03** — T — curl : lire les réponses et interroger une API documentée sur un service autorisé ou de laboratoire
- **06.04** — T — Recherche dans un corpus local : grep, ripgrep et expressions régulières ; repérer les faux positifs
- **06.05** — T — Données CSV et JSON : awk, sort, uniq, jq ; tri, filtres, normalisation et doublons
- **06.06** — T — Données structurées : SQL/SQLite, nettoyage avec OpenRefine et conservation des références

**Enquête / application :** Construire un corpus synthétique, extraire des champs, dédupliquer et documenter les transformations, sans perdre les originaux. Réaliser manuellement chaque opération avant toute automatisation.

**CTF :** Deux CTF : retrouver une information dans un corpus textuel ; recouper deux jeux de données fictifs.

**Oz / portfolio :** Évaluer de petits scripts Unix et des fonctions C compatibles avec les acquis du cours de C. Aucune compétence de programmation avancée n’est requise pour valider cette semaine.

#### S07 — DNS et reconnaissance passive de domaines (11–17 janv. 2027)

- **07.01** — M — Cadrer une reconnaissance passive : distinguer domaine, sous-domaine, adresse, service et attribution
- **07.02** — D — Revoir D03 et D06 : accès autorisé, requêtes DNS ordinaires, périmètre et limites de la collecte
- **07.03** — T — Architecture DNS, zones, délégation, résolution et enregistrements A, AAAA, CNAME, MX, TXT, NS
- **07.04** — T — dig et host : lecture, comparaison des résolveurs et interprétation des réponses
- **07.05** — T — RDAP/WHOIS : enregistrements publics, masquage, dates et limites de fraîcheur
- **07.06** — T — Certificate Transparency et certificats TLS : noms observés, dates et limites d’attribution

**Enquête / application :** Cartographier un domaine de laboratoire ou explicitement autorisé, avec un journal et des références vérifiables. Ne pas traiter les noms observés comme une preuve de propriété ou d’activité.

**CTF :** Deux CTF : interpréter des réponses DNS ; recouper des certificats et des enregistrements synthétiques.

**Oz / portfolio :** Module DNS passif, après pratique manuelle ; documenter les requêtes réellement émises.

#### S08 — Comprendre les infrastructures Internet (18–24 janv. 2027)

- **08.01** — M — Cartographier sans confondre adresse, service, hébergeur et propriétaire ; limites d’attribution
- **08.02** — T — IPv4/IPv6, ASN, BGP et routage ; lecture des sources publiques
- **08.03** — T — Hébergeurs, CDN, reverse proxies, infrastructures mutualisées et traces Web publiques
- **08.04** — T — Sources publiques d’infrastructure : Shodan et Censys, lecture d’index existants
- **08.05** — R — Vérifier l’actualité et la provenance des informations techniques ; recouper DNS, RDAP et index
- **08.06** — I — Reconstituer une infrastructure de laboratoire et expliquer ses limites dans un schéma

**Enquête / application :** Dossier technique d’une infrastructure de laboratoire ou autorisée ; aucune intrusion, aucun scan non autorisé. Appliquer D03/D06 et consigner les incertitudes.

**CTF :** Deux CTF : relier IP et ASN ; distinguer service et hébergeur sur données synthétiques.

**Oz / portfolio :** Fiches domaines, IP et ASN ; représentation des liens observés, sans attribution automatique.

#### S09 — SOCMINT I — Fondamentaux et identités numériques (25–31 janv. 2027)

- **09.01** — M — Social Media Intelligence : fonctionnement des plateformes, identifiants, pseudonymes, empreinte numérique et limites d’indexation
- **09.02** — D07 — Vie privée : Code civil art. 9, Code pénal art. 226-1 ; RGPD, données sensibles, mineurs, minimisation et OPSEC
- **09.03** — R — Rechercher des publications et des comptes publics institutionnels ; distinguer compte, auteur, publication et relais
- **09.04** — T — Homonymies et corrélations : comparer des identifiants, pseudos et indices sur profils fictifs ou consentants
- **09.05** — T — Vérifier l’authenticité d’un compte : provenance, historique public, cohérence et signes non concluants
- **09.06** — I — Dossier d’identité simulé : matrice d’indices, contradictions, attribution prudente et critères d’arrêt

**Enquête / application :** Désambiguïser des comptes fictifs, documenter les indices discriminants et formuler un verdict. Aucune recherche de coordonnées privées, de comptes cachés ou d’identité de personnes non consentantes.

**CTF :** CTF : désambiguïser deux profils fictifs en justifiant les limites de l’attribution.

**Oz / portfolio :** Préparer des fiches de comptes et de publications, avec provenance, niveau de confiance et minimisation.

#### S10 — SOCMINT II — Pratique des plateformes (1–7 févr. 2027)

- **10.01** — R — Facebook et Instagram : pages, groupes publics, publications, événements, légendes et provenance des images
- **10.02** — R — X / Twitter et Bluesky : recherche de publications publiques, conversations, fils et chronologie
- **10.03** — R — LinkedIn : organisations, pages institutionnelles et vérification de parcours professionnels rendus publics, sans ciblage privé
- **10.04** — T — TikTok et YouTube : provenance des vidéos, recherche de publications originales, contexte et dates
- **10.05** — R — Telegram, Discord et Reddit : contenus de canaux et communautés publiquement accessibles, fils et règles d’accès
- **10.06** — T — Mastodon et réseaux spécialisés : fédération, recherche, identifiants de publication et limites des plateformes

**Enquête / application :** Comparer les méthodes de recherche et de vérification sur un corpus de publications institutionnelles ou fictives. Pour chaque famille de plateformes, établir une fiche des fonctions disponibles, accès nécessaires, limites, conditions et données transmises aux services tiers. Vérifier ces points à la date du cours.

**CTF :** CTF : retrouver une publication d’origine et reconstituer sa circulation sur un corpus multiplateforme simulé.

**Oz / portfolio :** Catalogue de méthodes et références de publications ; pas de connexion automatique, d’aspiration massive ou de contournement des accès.

#### S11 — SOCMINT III — Analyse avancée des publications (8–14 févr. 2027)

- **11.01** — M — Usurpations de comptes, incohérences, contenus trompeurs et hypothèses concurrentes ; appliquer D07
- **11.02** — T — Archivage proportionné des publications : URL, identifiant, horodatage, contexte, intégrité et droit de conservation
- **11.03** — T — Reconstruire une chronologie de publications et distinguer date d’événement, publication, modification et reprise
- **11.04** — T — Analyse relationnelle : entités, interactions publiques et graphes sur corpus fictifs ou non sensibles
- **11.05** — T — Circulation d’un récit et indices de coordination : répétition, temporalité et sources communes sans attribution abusive
- **11.06** — I — Investigation SOCMINT complète : cadrage, collecte, corroboration, limites, contrôle juridique et rapport

**Enquête / application :** Produire le rapport SOCMINT de référence sur un sujet documentaire non sensible ou un corpus fictif. Évaluer les compétences de recherche multiplateforme, de vérification et de restitution, pas le volume collecté.

**CTF :** CTF : reconstruire une chronologie et les liens entre publications simulées.

**Oz / portfolio :** Journal des publications, liens entre sources et matrice de vérification ; n’intégrer que les techniques validées.

#### S12 — Métadonnées, courriels et documents (15–21 févr. 2027)

- **12.01** — M — Distinguer contenu, métadonnées et contexte ; consigner les transformations, limites et versions
- **12.02** — D08 — Confidentialité des correspondances et documents, secrets et réutilisation licite
- **12.03** — T — Formats, EXIF/XMP/IPTC/ICC, dates, champs déclaratifs et limites ; reprendre l’atelier AT001
- **12.04** — T — PDF et bureautique : extraction locale de texte avec pdftotext, métadonnées, documents numérisés et OCR avec Tesseract
- **12.05** — T — En-têtes et pièces jointes de courriels fictifs ou fournis avec autorisation ; distinguer transport et attribution
- **12.06** — T — ExifTool et CLI : groupes, copies, empreintes, extraction structurée et comparaison sur copies de travail

**Enquête / application :** Analyser des fichiers générés ou autorisés ; comparer le texte OCR à l’original, identifier les erreurs et distinguer indices techniques et faits. Préserver les originaux.

**CTF :** CTF : recouper les métadonnées et le texte d’un document ou d’une image synthétique.

**Oz / portfolio :** Consolider le module Métadonnées déjà expérimenté, après contrôle des acquis ; extraction locale en lecture seule et exports minimisés.

#### S13 — Archives et historique du Web (22–28 févr. 2027)

- **13.01** — M — Reconstruire un historique ; absence de capture ≠ absence d’événement
- **13.02** — D09 — Conservation et réutilisation des contenus archivés ; droits, données personnelles et limites
- **13.03** — T — Wayback Machine et index CDX : rechercher et qualifier les captures disponibles
- **13.04** — R — Comparer des versions et retrouver l’origine d’une publication modifiée
- **13.05** — T — Historique des infrastructures à partir de données publiques ; relier dates, domaines et sources
- **13.06** — I — Vérifier une affirmation historique avec archives, documents officiels, publications publiques et corroboration

**Enquête / application :** E02 / examen de phase 2 : dossier technique multi-sources combinant recherche documentaire, données structurées, archives et au moins un volet SOCMINT ou infrastructure, sur corpus adapté ; contrôle du périmètre et traçabilité.

**CTF :** CTF : retrouver une version ancienne de site public autorisé ou corpus archivé.

**Oz / portfolio :** Intégrer les références d’archives ; ne pas conserver inutilement les pages.

### Phase III — Intelligence visuelle, géographique et analyse

#### S14 — IMINT — Images, vidéos, audio et provenance (1–7 mars 2027)

- **14.01** — M — Grille d’observation : séparer description, hypothèse et interprétation
- **14.02** — D10 — Images, droits d’auteur, droit à l’image et vie privée ; droits des enregistrements
- **14.03** — T — Lecture méthodique d’une photographie et indices visuels, sans identification biométrique de personnes
- **14.04** — R — Recherche inversée d’images, provenance et vérification des reprises
- **14.05** — T — Vidéo et audio : extraire des images clés, comparer les séquences et vérifier une transcription ou son contexte
- **14.06** — T — Manipulations, contenus synthétiques et provenance ; limites des détecteurs et de leurs scores

**Enquête / application :** Déterminer l’origine et le contexte d’une image, vidéo ou séquence sonore d’exercice ou d’un événement public ; expliquer les limites. Aucun outil tiers ne reçoit un fichier sensible sans décision explicite et droits vérifiés.

**CTF :** CTF : vérifier le contexte d’une photographie ou d’une vidéo publique non sensible.

**Oz / portfolio :** Espace d’analyse visuelle, notes, empreintes et références ; contrôle des services externes.

#### S15 — GEOINT — Géolocalisation et cartographie (8–14 mars 2027)

- **15.01** — M — Hypothèses géographiques, indices discriminants et validation contradictoire
- **15.02** — D11 — Vie privée et géolocalisation : distinguer lieu public, scène historique et suivi de personnes
- **15.03** — T — Coordonnées, cartes, projections, échelles et précision géographique
- **15.04** — T — OpenStreetMap et Overpass Turbo sur lieux publics ; qualité, versions et limites des données
- **15.05** — T — Imagerie satellitaire et vues publiques ; dates, résolution, comparaison et introduction à QGIS
- **15.06** — I — Géolocalisation d’une scène non sensible : comparer plusieurs indices et représenter l’incertitude

**Enquête / application :** Confirmer un lieu public non sensible sur des images autorisées et présenter la méthode et les incertitudes, sans localiser une personne privée.

**CTF :** CTF : géolocaliser un bâtiment public non sensible sur image d’exercice.

**Oz / portfolio :** Cartographie des lieux publics, références et précision ; pas de suivi de personnes.

#### S16 — Chronolocalisation et reconstruction temporelle (15–21 mars 2027)

- **16.01** — M — Dater un événement : intervalle plausible, ordre et contradictions
- **16.02** — D12 — Horodatage, intégrité, valeur probante et limites ; collecte proportionnée
- **16.03** — T — UTC, fuseaux horaires, changements d’heure et horodatages
- **16.04** — T — Ombres et position du Soleil sur scènes non sensibles ; hypothèses et incertitude
- **16.05** — R — Archives météorologiques et documents contemporains ; pertinence des stations et dates
- **16.06** — I — Reconstruction et validation d’une chronologie à partir de sources distinctes

**Enquête / application :** Établir la période plausible d’un événement public ou simulé et documenter chaque date. Relier cette chronologie aux observations visuelles de S14–S15.

**CTF :** CTF : lieu public et période plausible d’une scène d’exercice.

**Oz / portfolio :** Chronologie et liens vers les sources ; distinguer dates observées, déclarées et estimées.

#### S17 — Transports et renseignement environnemental (22–28 mars 2027)

- **17.01** — M — Cadrer une étude historique de mobilité ou d’environnement ; distinguer données, identifiants, observation et attribution
- **17.02** — D — Revoir les règles de vie privée, de réutilisation, de géolocalisation et de sécurité ; exclure suivi de personnes et cibles sensibles
- **17.03** — T — Aviation : notions ADS-B, immatriculations et données historiques agrégées ou fictives ; couverture et erreurs
- **17.04** — T — Maritime : notions AIS, identification des navires sur corpus historiques non sensibles ; couverture, délais et limites
- **17.05** — R — Ferroviaire et transports publics : cartes, horaires historiques, données ouvertes et infrastructures publiques non sensibles
- **17.06** — T — Environnement : séries d’images satellitaires, occupation du sol, données géographiques ouvertes et évolution des territoires

**Enquête / application :** Étudier un changement historique de territoire ou un jeu de données de transport fictif/agrégé. Documenter la couverture, la résolution, les dates et les lacunes ; ne pas suivre en temps réel des individus, véhicules privés ou infrastructures sensibles.

**CTF :** CTF : comparer deux images de territoire à des dates différentes ou interpréter un corpus historique de transport.

**Oz / portfolio :** Fiches de sources géographiques et temporelles ; représentation d’incertitude, sans suivi opérationnel.

#### S18 — Analyse multidisciplinaire et restitution (29 mars–4 avr. 2027)

- **18.01** — M — Matrice d’hypothèses, biais, recoupement et niveaux de confiance (approfondissement)
- **18.02** — D13 — Présomption d’innocence, diffamation et formulation prudente des allégations
- **18.03** — T — Analyse relationnelle : entités, liens, dates et preuves ; visualisation avec Graphviz ou Gephi sur corpus autorisé
- **18.04** — R — Repérer les lacunes, rechercher des éléments contradictoires et distinguer les origines communes
- **18.05** — M — Rapport professionnel, synthèse et relecture contradictoire ; reproduire une analyse sans son auteur
- **18.06** — I — Défendre une conclusion sans dépasser les preuves, y compris lorsqu’elle est indéterminée

**Enquête / application :** E03 / examen de phase 3 : enquête combinant documents, archives, images et chronologie. Préparer le rapport visuel de référence avec géolocalisation d’une scène non sensible et datation argumentée.

**CTF :** CTF : relier plusieurs indices dans un dossier fictif.

**Oz / portfolio :** Graphe relationnel et traçabilité : distinguer liens prouvés et hypothèses.

### Phase IV — Techniques avancées et spécialisations

#### S19 — Organisations, registres publics et sources spécialisées (5–11 avr. 2027)

- **19.01** — M — Définir un mandat de veille ou de vérification d’organisation ; sélectionner les sources selon leur rôle
- **19.02** — D14 — Réutilisation des registres, données personnelles, accès aux documents administratifs et rôle de la CADA ; limites de diffusion
- **19.03** — R — Structures juridiques, SIREN, SIRET, INPI, BODACC, publications légales et registres étrangers accessibles
- **19.04** — R — Données ouvertes et sources administratives : data.gouv.fr, marchés publics, budgets et documents institutionnels
- **19.05** — R — Sources spécialisées : archives de presse, publications scientifiques, décisions de justice légalement accessibles et limites de réutilisation
- **19.06** — I — Participations et liens entre organisations à partir de documents publics ; due diligence documentaire, lecture élémentaire des comptes en option

**Enquête / application :** Produire une analyse d’organisation fondée sur son existence, son historique et des déclarations publiques pertinentes ; distinguer déclarant, document, date et affirmation. Comparer les sources officielles et leurs limites.

**CTF :** CTF : retrouver les informations institutionnelles d’une organisation fictive et qualifier les références.

**Oz / portfolio :** Module organisations et sources documentaires ; spécialisation financière approfondie facultative.

#### S20 — Fraude, escroqueries et vérification de sites publics (12–18 avr. 2027)

- **20.01** — M — Distinguer signal d’alerte, indice, preuve et accusation ; rechercher les explications concurrentes
- **20.02** — D15 — Limites d’une enquête privée, signalement et transmission ; ne pas se substituer aux autorités
- **20.03** — T — Typologies de fraude et escroqueries numériques ; analyser des scénarios fictifs
- **20.04** — R — Vérifier l’authenticité d’un site, d’une publication ou d’une communication institutionnelle avec des sources officielles
- **20.05** — T — Indicateurs financiers publics, IBAN/BIC et blockchain : notions et limites, option d’approfondissement sur données synthétiques
- **20.06** — I — Constituer un dossier de fraude simulée, protéger les données, établir les faits et préparer une synthèse transmissible

**Enquête / application :** Analyser une escroquerie fictive sans interaction avec de vrais suspects, en distinguant éléments vérifiés, manques et risques d’erreur.

**CTF :** CTF : faux site de laboratoire et éléments documentaires simulés.

**Oz / portfolio :** Relations entre preuves, chronologie et export anonymisé.

#### S21 — Cyber Threat Intelligence (19–25 avr. 2027)

- **21.01** — M — Distinguer observation, indicateur, attribution et niveau de confiance ; besoins en renseignement cyber
- **21.02** — D16 — Données compromises, signalement responsable et absence d’accès non autorisé ; notions du Dark Web, Tor, services onion et risques à partir de rapports publics autorisés uniquement
- **21.03** — T — Fondamentaux CTI et indicateurs de compromission ; interpréter des jeux d’indicateurs synthétiques
- **21.04** — T — Tactiques, techniques et procédures ; MITRE ATT&CK, lecture de rapports et limites d’attribution
- **21.05** — T — STIX, TAXII et MISP : concepts, structuration et lecture de données publiques ou simulées
- **21.06** — I — Comparer des rapports de menace publics et rédiger un bulletin CTI argumenté et sourcé

**Enquête / application :** Produire un bulletin de renseignement cyber sur corpus public ou simulé. Ne pas accéder à des marchés illicites, rechercher de données compromises, exécuter de code malveillant ou tester des cibles réelles.

**CTF :** CTF : interpréter des indicateurs de menace synthétiques et distinguer observation et attribution.

**Oz / portfolio :** Registre des indicateurs techniques, provenance et expiration, si la fonction est maîtrisée.

#### S22 — Désinformation, vérification et veille (26 avr.–2 mai 2027)

- **22.01** — M — Tester des hypothèses alternatives et qualifier l’indépendance des relais
- **22.02** — D17 — Publication responsable : diffamation, droits, confidentialité et correction d’erreurs
- **22.03** — R — Recherche de la publication originale et de son contexte ; réinvestir les méthodes SOCMINT
- **22.04** — T — Analyse des récits, reprises et indices de coordination ; distinguer similarité, amplification et preuve
- **22.05** — R — Organiser une veille thématique publique et documenter les changements, sans surveillance de personnes privées
- **22.06** — I — Rédiger un fact-check argumenté avec sources, contradictions, limites et décision de publication

**Enquête / application :** E04 / examen de phase 4 : vérifier une allégation publique non sensible ou un scénario fictif ; contrôler les risques avant diffusion et présenter des hypothèses concurrentes.

**CTF :** CTF : retracer la circulation d’une affirmation à partir d’un corpus fictif.

**Oz / portfolio :** Suivi des sources, des corrections et de la veille thématique.

### Phase V — Autonomie et professionnalisation

#### S23 — Investigations réelles encadrées (3–9 mai 2027)

- **23.01** — M — Mandat, problématique, plan, critères d’arrêt et risques
- **23.02** — D — Revue juridique avant collecte et avant publication ; minimisation, anonymisation et droits
- **23.03** — R — Recherche et collecte autonome de sources publiques autorisées, avec choix justifié des techniques
- **23.04** — M — Contre-vérification, hypothèses alternatives, contradictions et lacunes
- **23.05** — I — Rapport professionnel, synthèse et limites
- **23.06** — I — Relecture contradictoire, décision de publication et éventuelles corrections

**Enquête / application :** Enquête réelle d’intérêt public choisie et validée ensemble : sujet documentaire, événement public ou organisation ; exclure les données privées et les accusations non étayées. Poursuivre les rapports courts publiables commencés dans les phases précédentes.

**CTF :** Pas de quota CTF ; mini-challenge optionnel pour varier les activités.

**Oz / portfolio :** Utiliser les fonctions validées de Workbench ; aucun développement bloquant.

#### S24 — Examen final et autonomie (10–16 mai 2027)

- **24.01** — I — Réception d’un dossier inédit et cadrage indépendant
- **24.02** — D — Identifier les risques et les limites légales, décider de poursuivre ou d’écarter une piste
- **24.03** — R — Plan de recherche, collecte et journal sans assistance
- **24.04** — M — Vérification, analyse et contrôle des preuves
- **24.05** — I — Rapport final et décision de publication
- **24.06** — I — Soutenance, défense des conclusions et retour d’expérience

**Enquête / application :** E05 / examen de phase 5 sans assistance de l’IA ; outils autorisés définis à l’avance. Dossier fictif ou public non sensible. Évaluer les compétences, pas le volume de données collectées.

**CTF :** Aucun CTF obligatoire pendant l’examen.

**Oz / portfolio :** Environnement Oz utilisable mais non indispensable à la réussite.

### 17–22 mai 2027 — Professionnalisation

Marge de consolidation, finalisation des rapports publiables et du portfolio, documentation des outils, CV, simulations d’entretiens et candidatures. Calendrier prévisionnel, ajustable selon la progression.

## 05 / Droit et méthodologie — compétences de sortie

| Domaine | Capacité attendue |
|---|---|
| Cadrage | Formuler une question neutre, délimiter le périmètre, fixer un critère d’arrêt |
| Recherche | Construire des requêtes, rechercher des sources originales, suivre les pistes et documenter les résultats négatifs |
| Vérification | Évaluer la pertinence, la provenance, la fiabilité et l’indépendance ; distinguer corroboration et répétition |
| Analyse | Distinguer faits et hypothèses, rechercher les contradictions, expliciter l’incertitude |
| Traçabilité | Tenir un journal, relever les références, conserver les originaux et contrôler l’intégrité |
| Droit et éthique | Reconnaître les risques juridiques, identifier les textes applicables, limiter les données, savoir s’arrêter |
| Restitution | Répondre à toutes les affirmations, expliquer les limites, produire un rapport reproductible et publiable si autorisé |
| OPSEC | Évaluer les risques, séparer les environnements, vérifier les flux et protéger les preuves |
| SOCMINT | Rechercher et vérifier des publications publiques, désambiguïser des comptes sur corpus autorisés, reconstruire une chronologie et qualifier les relais |
| Données et techniques numériques | Extraire, nettoyer, structurer et recouper un corpus ; documenter les transformations et les limites des outils |
| Intelligence visuelle et géographique | Vérifier une provenance, un lieu public non sensible et une période plausible ; justifier l’incertitude |
| Sources spécialisées | Sélectionner des registres, documents administratifs, sources scientifiques, données de transport et d’environnement adaptés au mandat |
| CTI | Interpréter des indicateurs sur corpus autorisé, distinguer observation et attribution et produire un bulletin |

Le droit est étudié à partir de situations concrètes : lire un texte applicable, identifier les conditions et exceptions, puis justifier une décision de collecte ou de publication. Les cours distinguent obligation juridique, recommandation institutionnelle et règle de prudence du laboratoire. Ils ne constituent pas une qualification juridique ni un avis sur un dossier individuel.

## 06 / Évaluations et progression

- 144 unités numérotées ; objectifs indicatifs de 60+ exercices, 30 CTF (2 par semaine S01–S08, puis 1 par semaine S09–S22), 5 évaluations de phase (S04, S13, S18, S22, S24), 5 rapports de référence publiables si le droit et la qualité le permettent. Les CTF d’entraînement libre sont suivis séparément ; aucune activité prévue n’est comptée comme réalisée.
- Les examens, CTF et enquêtes sont évalués sur les compétences effectivement enseignées. Barèmes adaptés annoncés dans chaque énoncé ; barème général dans [METHODOLOGY.md](METHODOLOGY.md).
- Seuil de validation : 14/20 ; exercices de consolidation ciblés si nécessaire, sans effacer les premières tentatives. Une correction assistée n’est pas une validation autonome.
- Le passage à la suite repose sur les acquis, non sur une obligation de tenir la date. Les évaluations juridiques portent également sur la capacité à interrompre une recherche inadaptée.
- La progression publique n’inclut pas les données privées ni les rapports non publiables.

### Livrables de professionnalisation

| Livrable | Compétence démontrée | Jalon indicatif |
|---|---|---|
| Rapport documentaire | Cadrage, recherche, sources primaires, recoupement, conclusion | S04 |
| Rapport SOCMINT | Recherche multiplateforme, provenance, chronologie et prudence d’attribution | S11 |
| Investigation visuelle | Provenance, géolocalisation non sensible, chronologie et limites | S18 |
| Analyse d’organisation | Registres et sources spécialisées, relations justifiées | S19 |
| Bulletin CTI | Indicateurs, lecture de rapports, limites d’attribution | S21 |
| Portfolio logiciel | Modules Workbench documentés et testés, contributions réelles et assistance explicitée | Transversal |

L’examen final E05 constitue une épreuve distincte ; il peut produire un rapport supplémentaire ou prolonger une spécialisation. Les cinq rapports de référence sont des cibles, non des obligations de publication. Les travaux confidentiels ou non autorisés restent en local ; le portfolio peut présenter des bilans anonymisés. La formation ne constitue pas un diplôme ou une garantie d'emploi.

## 07 / Références de départ

Sources repérées et vérifiées le 1er décembre 2026. La bibliographie sera complétée par le cours concerné (passages précis et versions à la date d’étude).

### Méthodologie

- [Protocole de Berkeley sur les investigations en sources ouvertes numériques, ONU / UC Berkeley, 2022](https://digitallibrary.un.org/record/3973652) — principes, cadre juridique, sécurité, préparation, collecte, analyse, restitution ; document conçu pour les enquêtes de droit international, méthodes à adapter au cursus OSINT.
- [Modèle de rapport IOZO](templates/investigation_template.md) — aide-mémoire pédagogique évolutif, non norme officielle.

### Droit français et européen

- [RGPD — règlement (UE) 2016/679, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/fra) — notamment art. 5, 6, 9, 12–22, 32.
- [CNIL — recommandations aux réutilisateurs de données publiées sur Internet](https://www.cnil.fr/fr/recommandations-reutilisateurs-donnees-internet).
- [Code civil, art. 9 — vie privée](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006419288).
- [Code pénal, art. 226-1 — atteinte à l’intimité de la vie privée](https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000049312755).
- [Code pénal — atteintes aux systèmes de traitement automatisé de données, art. 323-1 et suivants](https://www.legifrance.gouv.fr/codes/id/LEGISCTA000006149839/).
- [Code de la propriété intellectuelle, art. L122-4](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006278911) et [L122-5 — exceptions, notamment courte citation](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048603495).
- [Loi du 29 juillet 1881 sur la liberté de la presse, art. 29 — diffamation et injure](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006419790).

### CTF et pratique

- Mini-challenges IOZO sur données fictives ou documents publics non sensibles.
- [OSINT Exercises — Sofia Santos / Gralhix](https://gralhix.com/list-of-osint-exercises/) — exercices gratuits ; sélectionner un défi en fonction des acquis, sans ouvrir la correction.
- Autres plateformes à sélectionner et vérifier avant chaque usage (conditions d’accès, gratuité, règles de publication).

### Ressources d’orientation du réaudit V1.2

Ressources repérées lors du réaudit du 3 décembre 2026, utilisées pour orienter la couverture des disciplines et à vérifier précisément lors des cours. Elles ne constituent pas un programme normatif unique ni un référentiel officiel complet de l’OSINT.

- [Bellingcat — Online Investigation Toolkit](https://bellingcat.gitbook.io/toolkit) : familles d’outils, notamment réseaux sociaux, données, transport et environnement.
- [Centre for Investigative Journalism — Open Source Intelligence](https://tcij.org/scheduled-training/open-source-intelligence/) : orientation des compétences de recherche et d’investigation.
- [Tactical Tech — Exposing the Invisible](https://kit.exposingtheinvisible.org/) : méthodes de recherche et sécurité opérationnelle.
- [Global Investigative Journalism Network — Introduction to Investigative Journalism](https://gijn.org/resource/introduction-investigative-journalism/) et [Verification Handbook](https://verificationhandbook.com/) : recherche, sources et vérification.
- [data.gouv.fr](https://www.data.gouv.fr/) et [CADA](https://www.cada.fr/) : points d’entrée institutionnels pour les données ouvertes et les documents administratifs en France.
- [ANSSI — Observatoire des métiers](https://cyber.gouv.fr/) et [ENISA — European Cybersecurity Skills Framework](https://www.enisa.europa.eu/topics/skills-and-competences/skills-development/european-cybersecurity-skills-framework-ecsf) : orientation du volet cyber et de la professionnalisation, non référentiels exhaustifs du SOCMINT ou de l’OSINT.

Les techniques et les textes seront vérifiés lors de la rédaction de chaque leçon. Ce programme est un référentiel pédagogique indépendant, pas un diplôme ou une garantie d’emploi.

---

**V1.1 — 1er décembre 2026 :** réorganisation transversale du cursus après les premières évaluations diagnostiques ; méthodologie et droit renforcés, pratique et CTF distribués tout au long des semaines. Les 114 unités et la période cible étaient conservées dans cette version.

**V1.2 — 3 décembre 2026 :** réaudit et extension à 144 unités et 24 semaines, avec 3 semaines de SOCMINT, OPSEC, données, transport et environnement, et enrichissement des sources spécialisées. S01–S04 et tous les résultats acquis sont conservés.
