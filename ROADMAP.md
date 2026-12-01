# IOZO / OSINT Curriculum — Roadmap V1.1

**1er décembre 2026 – 17 avril 2027** · 19 semaines · 114 unités pédagogiques · 20 h/semaine indicatives (pauses comprises).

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

Chaque semaine combine des unités numérotées et des activités pratiques. Les identifiants M01–M13 désignent les micro-leçons du socle de méthode ; M14 est son évaluation (incluse dans les activités de S04). Les identifiants de suivi restent de 01.01 à 19.06.

**Migration V1.0 → V1.1 :** la leçon 01.01 conserve son identifiant ; ses exercices déjà réalisés restent dans l’historique. La leçon méthodologique M01 déjà présentée correspond désormais à 01.02. Les autres unités non commencées sont réorganisées. Les résultats existants ne sont pas transformés en validations.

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

### Phase II — Sources et techniques numériques

#### S05 — DNS, preuves et premières investigations techniques (28 déc. 2026–3 janv. 2027)

- **05.01** — M — Cycle du renseignement, disciplines, distinction donnée/information/renseignement ; application à un mandat technique
- **05.02** — D05 — Conservation des données, durée, sécurité et minimisation
- **05.03** — T — Architecture DNS, domaines, sous-domaines et enregistrements
- **05.04** — T — dig et host : lecture de résultats sur domaine de laboratoire ou autorisé
- **05.05** — T — RDAP/WHOIS, Certificate Transparency et certificats TLS ; limites de fraîcheur
- **05.06** — T — Captures, horodatage, SHA-256, originaux et copies de travail ; chaîne de conservation

**Enquête / application :** Cartographie passive d’un domaine autorisé avec journal et empreintes des éléments collectés.

**CTF :** Deux CTF : interpréter des enregistrements DNS ; exploiter un jeu de certificats fictifs.

**Oz / portfolio :** Registre des preuves et module DNS passif, après validation manuelle.

#### S06 — Comprendre les infrastructures Internet (4–10 janv. 2027)

- **06.01** — M — Cartographier sans confondre adresse, service, hébergeur et propriétaire ; limites d’attribution
- **06.02** — D06 — Conditions d’utilisation, API et périmètre d’autorisation ; aucune intrusion
- **06.03** — T — IPv4/IPv6, ASN et BGP
- **06.04** — T — Hébergeurs, CDN, reverse proxies et infrastructures mutualisées
- **06.05** — T — Sources publiques d’infrastructure : Shodan et Censys, lecture d’index existants
- **06.06** — R — Vérifier l’actualité et la provenance d’une information technique

**Enquête / application :** Reconstituer une infrastructure de laboratoire avec schéma, sources et incertitudes.

**CTF :** Deux CTF : relier IP et ASN ; différencier hébergeur et service sur données synthétiques.

**Oz / portfolio :** Fiches domaines, IP et ASN.

#### S07 — Identités numériques et SOCMINT (11–17 janv. 2027)

- **07.01** — M — Homonymie, corrélations fragiles et erreurs d’attribution
- **07.02** — D07 — Vie privée : Code civil art. 9, Code pénal art. 226-1 ; données sensibles et mineurs
- **07.03** — T — Identité et pseudonymat sur comptes de test consentants ou fictifs
- **07.04** — R — Structure des plateformes, recherche de publications publiques et historiques
- **07.05** — T — Examiner des liens entre comptes fictifs sans inférer une identité à partir d’un seul indice
- **07.06** — I — Dossier d’identité simulé : distinguer preuves et ressemblances

**Enquête / application :** Étudier uniquement des profils conçus pour l’exercice ; aucune collecte de coordonnées privées.

**CTF :** Deux CTF : désambiguïser deux profils fictifs ; établir une chronologie de publications simulées.

**Oz / portfolio :** Fiches entités et comptes ; règles de minimisation.

#### S08 — Métadonnées et documents (18–24 janv. 2027)

- **08.01** — M — Distinguer contenu, métadonnées et contexte ; documenter les transformations
- **08.02** — D08 — Confidentialité des correspondances et documents, secrets et réutilisation licite
- **08.03** — T — Formats de fichiers, EXIF et limites
- **08.04** — T — Métadonnées PDF et bureautiques
- **08.05** — T — En-têtes de courriels fictifs ou fournis avec autorisation
- **08.06** — T — ExifTool et CLI ; authenticité, modification et intégrité

**Enquête / application :** Analyser un jeu de fichiers d’exercice en préservant les originaux et en notant les limites.

**CTF :** Deux CTF : analyse EXIF d’une image de test ; lecture d’en-têtes d’un message simulé.

**Oz / portfolio :** Extraction de métadonnées en lecture seule.

#### S09 — Archives et historique du Web (25–31 janv. 2027)

- **09.01** — M — Reconstruire un historique ; absence de capture ≠ absence d’événement
- **09.02** — D09 — Conservation et réutilisation de contenus archivés ; droits, données personnelles et limites
- **09.03** — T — Wayback Machine et index CDX
- **09.04** — R — Comparer des versions et trouver une publication modifiée
- **09.05** — T — Historique des infrastructures à partir de données publiques
- **09.06** — I — Vérifier une affirmation historique avec archives, documents officiels et corroboration

**Enquête / application :** Examen de phase 2 : dossier technique multi-sources, avec contrôle du périmètre et traçabilité.

**CTF :** CTF : retrouver une version ancienne de site public autorisé ou corpus archivé.

**Oz / portfolio :** Intégrer les références d’archives ; ne pas stocker inutilement les pages.

### Phase III — Intelligence visuelle et analyse

#### S10 — IMINT : investigation visuelle (1–7 févr. 2027)

- **10.01** — M — Grille d’observation : séparer description, hypothèse et interprétation
- **10.02** — D10 — Images, droits d’auteur, droit à l’image et vie privée
- **10.03** — T — Lecture méthodique d’une photographie et indices visuels
- **10.04** — R — Recherche inversée et provenance d’image
- **10.05** — T — Manipulations, images synthétiques et limites des détecteurs
- **10.06** — T — Vidéo, extraction d’images clés et comparaison

**Enquête / application :** Déterminer l’origine et le contexte d’une image d’exercice ou d’un événement public, sans identifier de personnes privées.

**CTF :** CTF : vérifier le contexte d’une photographie publique.

**Oz / portfolio :** Espace d’analyse visuelle, notes et références.

#### S11 — GEOINT : géolocalisation de lieux publics (8–14 févr. 2027)

- **11.01** — M — Hypothèses géographiques, indices discriminants et validation contradictoire
- **11.02** — D11 — Vie privée et géolocalisation : distinguer lieu public et suivi de personnes
- **11.03** — T — Coordonnées, cartes et projections
- **11.04** — T — OpenStreetMap et Overpass Turbo sur lieux publics
- **11.05** — T — Imagerie satellitaire et vues publiques ; dates et résolution
- **11.06** — I — Géolocalisation d’une scène non sensible : comparer plusieurs indices

**Enquête / application :** Confirmer un lieu public sur des images autorisées et présenter la méthode et les incertitudes.

**CTF :** CTF : géolocaliser un bâtiment public non sensible sur image d’exercice.

**Oz / portfolio :** Cartographie des lieux publics ; pas de suivi de personnes.

#### S12 — Chronolocalisation (15–21 févr. 2027)

- **12.01** — M — Dater un événement : intervalle plausible, ordre et contradictions
- **12.02** — D12 — Horodatage, intégrité, valeur probante et limites ; collecte proportionnée
- **12.03** — T — UTC, fuseaux horaires et horodatages
- **12.04** — T — Ombres et position du Soleil sur scènes non sensibles
- **12.05** — R — Archives météorologiques et documents contemporains
- **12.06** — I — Reconstruction et validation d’une chronologie

**Enquête / application :** Établir la période plausible d’un événement public ou simulé et documenter chaque date.

**CTF :** CTF : lieu public et période d’une scène d’exercice.

**Oz / portfolio :** Chronologie et liens vers les sources.

#### S13 — Analyse multidisciplinaire et restitution (22–28 févr. 2027)

- **13.01** — M — Matrice d’hypothèses, biais, recoupement et niveaux de confiance (approfondissement)
- **13.02** — D13 — Présomption d’innocence, diffamation et formulation prudente des allégations
- **13.03** — T — Analyse relationnelle : entités, liens, dates et preuves
- **13.04** — R — Repérer les lacunes et rechercher des éléments contradictoires
- **13.05** — M — Rapport professionnel, synthèse et relecture contradictoire
- **13.06** — I — Défendre une conclusion sans dépasser les preuves

**Enquête / application :** Examen de phase 3 : enquête combinant documents, archives, image et chronologie.

**CTF :** CTF : relier plusieurs indices dans un dossier fictif.

**Oz / portfolio :** Graphe relationnel : distinguer liens prouvés et hypothèses.

### Phase IV — Techniques avancées et applications

#### S14 — Renseignement économique et registres publics (1–7 mars 2027)

- **14.01** — M — Définir un mandat de veille ou de vérification d’organisation
- **14.02** — D14 — Réutilisation des registres, données personnelles et limites de diffusion
- **14.03** — R — Structures juridiques, SIREN, SIRET et registres publics
- **14.04** — R — INPI, BODACC, publications légales et recherche documentaire
- **14.05** — T — Participations et liens entre organisations à partir de déclarations publiques
- **14.06** — I — Étude de due diligence documentaire ; lecture élémentaire des comptes en option

**Enquête / application :** Vérifier l’existence et l’historique d’une organisation à partir de sources publiques pertinentes.

**CTF :** CTF : retrouver les informations institutionnelles d’une organisation fictive.

**Oz / portfolio :** Module organisations ; spécialisation financière approfondie facultative.

#### S15 — Fraude et vérification de sites publics (8–14 mars 2027)

- **15.01** — M — Distinguer signal d’alerte, indice, preuve et accusation
- **15.02** — D15 — Limites d’une enquête privée, signalement et transmission ; ne pas se substituer aux autorités
- **15.03** — T — Typologies de fraude et escroqueries numériques
- **15.04** — R — Vérifier l’authenticité d’un site et l’origine d’une publication
- **15.05** — T — Indicateurs financiers publics, IBAN/BIC et blockchain : notions et limites, option d’approfondissement
- **15.06** — I — Constituer un dossier de fraude simulée, en protégeant les données

**Enquête / application :** Analyser une escroquerie fictive sans interaction avec de vrais suspects, puis produire une synthèse factuelle.

**CTF :** CTF : faux site de laboratoire et éléments documentaires simulés.

**Oz / portfolio :** Relations entre preuves et export anonymisé.

#### S16 — Cyber Threat Intelligence (15–21 mars 2027)

- **16.01** — M — Distinguer observation, indicateur, attribution et niveau de confiance
- **16.02** — D16 — Données compromises, signalement responsable et absence d’accès non autorisé
- **16.03** — T — Fondamentaux CTI et indicateurs de compromission
- **16.04** — T — Tactiques, techniques et procédures ; MITRE ATT&CK
- **16.05** — T — STIX, TAXII et MISP : concepts et lecture de données publiques ou simulées
- **16.06** — I — Analyser un rapport de menace public et rédiger un bulletin

**Enquête / application :** Comparer des rapports publics de cybersécurité sans exécuter de code malveillant ni tester de cibles réelles.

**CTF :** CTF : interpréter des indicateurs de menace synthétiques.

**Oz / portfolio :** Registre des indicateurs techniques, si la fonction est maîtrisée.

#### S17 — Désinformation, vérification et veille (22–28 mars 2027)

- **17.01** — M — Tester des hypothèses alternatives, qualifier l’indépendance des relais
- **17.02** — D17 — Publication responsable : diffamation, droits, confidentialité et correction d’erreurs
- **17.03** — R — Recherche de la publication originale et de son contexte
- **17.04** — T — Analyse des récits, reprises et indices de coordination sans attribution abusive
- **17.05** — R — Organiser une veille thématique publique et documenter les changements
- **17.06** — I — Rédiger un fact-check argumenté avec sources et limites

**Enquête / application :** Examen de phase 4 : vérifier une allégation publique non sensible ; contrôler les risques avant diffusion.

**CTF :** CTF : retracer la circulation d’une affirmation à partir d’un corpus fictif.

**Oz / portfolio :** Suivi des sources et des corrections.

### Phase V — Autonomie et professionnalisation

#### S18 — Investigations réelles encadrées (29 mars–4 avr. 2027)

- **18.01** — M — Mandat, problématique, plan, critères d’arrêt et risques
- **18.02** — D — Revue juridique avant collecte et avant publication ; minimisation et anonymisation
- **18.03** — R — Recherche et collecte autonome de sources publiques
- **18.04** — M — Contre-vérification, hypothèses alternatives, contradictions et lacunes
- **18.05** — I — Rapport professionnel, synthèse et limites
- **18.06** — I — Relecture contradictoire, décision de publication et éventuelles corrections

**Enquête / application :** Enquête réelle d’intérêt public choisie et validée ensemble : sujet documentaire, événement public ou organisation ; exclure les données privées et les accusations non étayées. Poursuivre les rapports courts publiables commencés en phases 3 et 4.

**CTF :** Pas de quota CTF ; mini-challenge optionnel pour varier les activités.

**Oz / portfolio :** Utiliser les fonctions validées d’Oz ; aucun développement bloquant.

#### S19 — Examen final et autonomie (5–11 avr. 2027)

- **19.01** — I — Réception d’un dossier inédit et cadrage indépendant
- **19.02** — D — Identifier les risques et les limites légales, décider de poursuivre ou d’écarter une piste
- **19.03** — R — Plan de recherche, collecte et journal sans assistance
- **19.04** — M — Vérification, analyse et contrôle des preuves
- **19.05** — I — Rapport final et décision de publication
- **19.06** — I — Soutenance, défense des conclusions et retour d’expérience

**Enquête / application :** Examen de phase 5 sans assistance de l’IA ; outils autorisés définis à l’avance. Dossier fictif ou public non sensible. Évaluer les compétences, pas le volume de données collectées.

**CTF :** Aucun CTF obligatoire pendant l’examen.

**Oz / portfolio :** Environnement Oz utilisable mais non indispensable à la réussite.

### 12–17 avril 2027 — Professionnalisation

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

Le droit est étudié à partir de situations concrètes : lire un texte applicable, identifier les conditions et exceptions, puis justifier une décision de collecte ou de publication. Les cours distinguent obligation juridique, recommandation institutionnelle et règle de prudence du laboratoire. Ils ne constituent pas une qualification juridique ni un avis sur un dossier individuel.

## 06 / Évaluations et progression

- 114 unités numérotées ; objectifs indicatifs de 60+ exercices, 25 CTF (2 par semaine S01–S08, puis 1 par semaine S09–S17), 5 évaluations de phase (S04, S09, S13, S17, S19), 3 rapports publiables si le droit et la qualité le permettent.
- Les examens, CTF et enquêtes sont évalués sur les compétences effectivement enseignées. Barèmes adaptés annoncés dans chaque énoncé ; barème général dans [METHODOLOGY.md](METHODOLOGY.md).
- Seuil de validation : 14/20 ; exercices de consolidation ciblés si nécessaire, sans effacer les premières tentatives. Une correction assistée n’est pas une validation autonome.
- Le passage à la suite repose sur les acquis, non sur une obligation de tenir la date. Les évaluations juridiques portent également sur la capacité à interrompre une recherche inadaptée.
- La progression publique n’inclut pas les données privées ni les rapports non publiables.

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

Les techniques et les textes seront vérifiés lors de la rédaction de chaque leçon. Ce programme est un référentiel pédagogique indépendant, pas un diplôme ou une garantie d’emploi.

---

**V1.1 — 1er décembre 2026 :** réorganisation transversale du cursus après les premières évaluations diagnostiques ; méthodologie et droit renforcés, pratique et CTF distribués tout au long des semaines. Les 114 unités et la période cible sont conservées.
