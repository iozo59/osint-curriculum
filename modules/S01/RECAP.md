# S01 / Fiche de révision — Fondamentaux de l'OSINT

**Phase I · Semaine 01 · Roadmap V1.2**  
**Période étudiée :** 1er–4 décembre 2026 · **Fiche rédigée :** 5 décembre 2026

> Cadrer → décomposer → planifier → rechercher → vérifier → conclure.

[Accueil](../../README.md) · [Modules](../README.md) · [Programme](../../ROADMAP.md) · [Progression](../../PROGRESS.md) · [Notes](../../NOTES.md) · [Glossaire](../../glossary/)

Cette fiche rassemble les six leçons effectivement abordées pendant S01, leurs retours de correction et l'atelier complémentaire AT001. Elle sert à la révision et à la pratique, sans remplacer les cours complets ni les exercices autonomes. Les principes et exemples sont des synthèses pédagogiques ; les références précises et les dates de consultation figurent dans les documents d'origine.

## 01 / Carte des acquis

| Unité | Compétence étudiée | État au 5 décembre |
|---|---|---|
| [01.01 — Fondamentaux](01.01.md) | Définir l'OSINT et distinguer information et renseignement | En consolidation |
| [01.02 — M01](01.02.md) | Formuler et cadrer une problématique neutre | Validée |
| [01.03 — M02](01.03.md) | Décomposer une affirmation et définir ses verdicts | En consolidation |
| [01.04 — D01](01.04.md) | Distinguer accès, collecte, exploitation et diffusion | Validée |
| [01.05 — M03](01.05.md) | Construire un plan et prioriser les pistes | Validée |
| [01.06 — R01](01.06.md) | Retrouver un document officiel et ses références | Validée |
| [AT001 — ExifTool](AT001.md) | Lire et interpréter des métadonnées | Atelier non noté |

Les quatre validations pédagogiques reposent sur les exercices corrigés ; l'autonomie n'a pas été vérifiée indépendamment. Les six unités ont été étudiées, mais S01 n'est pas entièrement validée. Les tentatives et notes initiales restent dans le carnet.

## 02 / Fondamentaux — 01.01

### Définition

**OSINT — Open Source Intelligence :** renseignement élaboré à partir d'informations accessibles publiquement ou commercialement pour répondre à un besoin défini (référence F01, stratégie américaine 2024–2026). Cette définition institutionnelle est un repère, pas une définition juridique universelle.

| Notion | Définition de travail |
|---|---|
| Besoin en renseignement | Question ou besoin auquel répondre |
| Source ouverte | Source accessible licitement, éventuellement sous inscription ou abonnement |
| Information | Élément recueilli à examiner dans son contexte |
| Renseignement | Résultat de la vérification, de l'analyse et de la mise en contexte, répondant au besoin défini |
| Investigation | Démarche structurée de recherche et d'analyse visant à répondre à une question |

Les sources ouvertes comprennent presse, radio, télévision, livres, études scientifiques, rapports, registres, documents officiels, sites Web, bases licitement accessibles, publications publiques, cartes et images. L'OSINT ne se limite ni au Web ni aux faits passés.

Une source accessible n'est pas forcément exacte. Une information trouvée n'est pas encore une conclusion. L'OSINT peut confirmer, infirmer ou laisser indéterminée une affirmation.

### Repères historiques étudiés

| Année | Jalon | Référence |
|---|---|---|
| 1939 | Lancement de BBC Monitoring | F03 |
| 1941 | Début du service américain à l'origine du FBIS | F04 |
| 1946 | Intégration du FBIS au Central Intelligence Group | F04 |
| 2005 | Transformation du FBIS en Open Source Center | F04 |
| 2014 | Création de Bellingcat | F05 |
| 2022 | Édition du protocole de Berkeley | M01 |
| 2024 | Publication de la stratégie OSINT américaine 2024–2026 | F01 |

Cette sélection ne fixe pas de date officielle de naissance de l'OSINT. Applications étudiées : journalisme, fact-checking, recherche documentaire, veille, renseignement stratégique et cyber. Les mandats, obligations et pouvoirs varient selon le contexte.

### Retours des diagnostics

- Internet Archive : l'organisme est fondé en 1996 ; le service Wayback Machine est lancé pour le public le 24 octobre 2001. Deux faits distincts à vérifier.
- Linux : projet de Linus Torvalds attesté en 1991, première version 0.01 diffusée en septembre ; les conditions initiales de redistribution diffèrent de la GPL. Les notes 0.12 annoncent le changement de licence, avec une date prévue au 1er février sous réserve de l'accord des contributeurs.
- Deux documents du même auteur ou deux reprises de la même annonce ne sont pas deux confirmations indépendantes. Le nombre de références d'une page ne garantit pas sa fiabilité.
- Conserver les identifiants de source uniques, les titres et dates exacts, les passages pertinents et une conclusion explicite.

Sources historiques et nuances : [correction Internet Archive](../../exercises/S01/01.01/CORRECTION.md), [correction Linux](../../exercises/S01/01.01-B/CORRECTION.md). Ces diagnostics restent à consolider.

## 03 / Cadrage — 01.02 / M01

La problématique est la question précise et neutre à laquelle l'investigation doit répondre. Elle gouverne la pertinence des informations. L'objectif désigne ce que le travail doit établir ou permettre de décider ; le périmètre fixe les limites de la recherche.

| Élément | À définir avant la recherche |
|---|---|
| Problématique | Question vérifiable, sans présupposer le résultat |
| Objectif | Résultat attendu, compatible avec confirmation ou infirmation |
| Entités | Organisation, lieu ou objet étudié |
| Période et territoire | Dates, limites inclusives ou exclusives, zone |
| Critères | Sens précis des termes, seuils et unités de comptage |
| Exclusions | Pistes hors sujet, données privées inutiles, accès non autorisés |
| Conditions de fin | Preuve suffisante, contre-exemple, limites de temps/ressources, impossibilité légale ou éléments insuffisants |

Exemple étudié : plutôt que « prouver qu'Alpha ment », demander « Alpha a-t-elle ouvert un établissement en France en 2024 ? ». Une offre d'emploi ou une annonce de construction n'établit pas à elle seule une ouverture effective.

Le biais de confirmation conduit à privilégier ce qui conforte une conviction. Il faut rechercher aussi les éléments contradictoires. Pour une affirmation portant sur toutes les bibliothèques d'une commune, préciser ce que signifie fermer : temporairement, définitivement ou pour travaux ; établir la couverture de l'ensemble et rechercher un contre-exemple probant.

**Condition d'arrêt :** ne pas poursuivre seulement parce que la réponse attendue n'a pas été obtenue. Conclure à l'incertitude lorsque la recherche est épuisée ou limitée.

Voir [cours M01](01.02.md), [correction](../../exercises/S01/01.02/CORRECTION.md), références M01 (§ 116, 142, 144, 147) et M02.

## 04 / Décomposer une affirmation — 01.03 / M02

Conserver la formulation originale exactement, puis isoler les propositions vérifiables. Identifier entité, événement, date, lieu, quantité, caractéristiques, ambiguïtés et présupposés. Attribuer un identifiant unique à chaque affirmation (A01, A02...).

Exemple fictif issu du cours : « Le musée Horizon a ouvert en 2018 à Lyon et a accueilli plus de 500 000 visiteurs en 2025. »

| ID | Affirmation | Question neutre | Piste potentielle |
|---|---|---|---|
| A01 | Le musée existe | Existe-t-il ? | Registre, documentation institutionnelle |
| A02 | Ouverture en 2018 | Quand a-t-il ouvert ? | Archives d'inauguration |
| A03 | Ouverture à Lyon | Où a-t-il ouvert ? | Documents contemporains de l'ouverture |
| A04 | Plus de 500 000 visiteurs en 2025 | Quelle était la fréquentation en 2025 ? | Rapport annuel |

Ces pistes ne sont pas des preuves collectées. Le musée est fictif.

### Quantificateurs et pièges

| Expression | Réflexe |
|---|---|
| Tous, aucun, toujours, jamais | Définir l'ensemble et la période ; chercher les exceptions |
| Certains | Établir au moins un cas correspondant |
| Premier, seul, unique | Définir la comparaison, le territoire et la période |
| Exactement trois | Définir les règles de comptage ; vérifier la couverture complète |
| Plus de / au moins | Seuil strict / seuil inclusif |
| À cause de | Distinguer causalité et corrélation |
| De nouveau | Vérifier le présupposé d'un événement antérieur |

Une affirmation universelle peut être infirmée par un seul contre-exemple établi dans le périmètre. Une absence de résultat n'est pas un contre-exemple établi. Pour confirmer une prétention de primauté, il faut une couverture suffisante de l'historique pertinent, pas seulement identifier le premier résultat trouvé.

### Matrice et verdicts

Pour chaque affirmation : question neutre, piste, sources effectivement obtenues, éléments favorables et contradictoires, limites, verdict et niveau de confiance motivé. Les identifiants de sources (S01, S02...) sont distincts des identifiants d'affirmations.

| État | Définition |
|---|---|
| Confirmé | Éléments suffisants pour établir la proposition |
| Infirmé | Éléments suffisants établissant une contradiction |
| Indéterminé | Éléments insuffisants pour trancher |

Pour une conjonction logique A01 ET A02 ET A03, toutes les propositions doivent être confirmées pour confirmer la phrase entière. Une proposition infirmée suffit à infirmer la conjonction ; le rapport distingue les parties exactes et inexactes. En l'absence de proposition infirmée, une proposition indéterminée laisse la confirmation globale indéterminée.

Une réponse positive à une question sur l'existence d'un précédent peut infirmer une prétention de primauté. Distinguer le verdict de la réponse brute à la question.

**Retour Nova :** prévoir une piste pour chaque proposition, y compris les conditions de gratuité dans chacun des centres et l'antériorité. Ne pas confondre catalogue général et offre dans chaque centre. À consolider : matrice exhaustive, ambiguïtés, conditions de verdict. Voir [correction M02](../../exercises/S01/01.03/CORRECTION.md), références M01, M03 et M04.

## 05 / Droit — 01.04 / D01

> [!IMPORTANT]
> Les références ci-dessous concernent la France et l'Union européenne. Elles résument le cours et sa correction du 3 décembre 2026, pas un avis juridique ni une vérification nouvelle des textes. Pour toute action réelle, vérifier la version applicable, le contexte, les conditions et les exceptions.

| Étape | Question préalable |
|---|---|
| Accès — Access | L'accès à cette information est-il autorisé ? |
| Collecte — Collection | Puis-je la récupérer et la conserver pour cette finalité ? |
| Exploitation — Processing | Puis-je l'analyser, la recouper et l'utiliser ? |
| Publication — Disclosure | Puis-je la communiquer ou la republier ? |

Les quatre étapes sont un aide-mémoire, pas des catégories juridiques exclusives : au sens du RGPD, la consultation, la collecte, la conservation et la diffusion peuvent être des opérations de traitement.

### Articles étudiés

| Référence | Portée pédagogique |
|---|---|
| [Code pénal, art. 323-1](../../resources/LEGAL.md#pen-323-1) | Accès ou maintien frauduleux dans un STAD ; peine de base relevée au cours : 3 ans et 100 000 € ; situations aggravées à distinguer |
| [Code civil, art. 9](../../resources/LEGAL.md#civ-9) | Droit au respect de la vie privée |
| [RGPD, art. 4](../../resources/LEGAL.md#rgpd-4) | Définitions, notamment donnée personnelle et traitement |
| [RGPD, art. 5](../../resources/LEGAL.md#rgpd-5) | Principes du traitement, dont finalité et minimisation (art. 5 § 1 c) |
| [RGPD, art. 6](../../resources/LEGAL.md#rgpd-6) | Bases légales du traitement lorsque le règlement s'applique |
| [CPI, art. L122-4](../../resources/LEGAL.md#cpi-l122-4) | Reproduction et représentation des œuvres protégées : autorisation ou exception applicable |
| [CPI, art. L122-5](../../resources/LEGAL.md#cpi-l122-5) | Exceptions, dont la courte citation dans les conditions du 3° a |

L'absence de mot de passe n'établit pas une autorisation ; la découverte d'un formulaire d'authentification n'est pas en elle-même une infraction. Un mandat client ne confère pas de pouvoirs de police. Les informations visibles publiquement peuvent rester protégées. Ne collecter que les données nécessaires et vérifier la licéité du traitement lorsqu'il est soumis au RGPD.

### Décisions de travail

| Situation | Décision |
|---|---|
| Communiqué officiel pertinent et librement accessible | Poursuivre si l'accès et l'usage sont licites ; distinguer annonce et réalisation |
| Espace administratif non autorisé | Renoncer à l'accès non autorisé |
| Informations familiales étrangères à la problématique | Écarter |
| Article de presse à republier intégralement | Suspendre ; vérifier droits, licence, consentement ou exception |

Pour publier, préférer un résumé original et un lien lorsque pertinent. Une licence non commerciale appliquée au dépôt n'autorise pas automatiquement la reproduction d'œuvres tierces.

**Erreur à ne pas répéter :** 323-1 concerne l'accès ou le maintien frauduleux ; 223-1 concerne la mise en danger d'autrui. Vérifier les références exactes, ne pas citer de mémoire un article incertain.

Voir [cours D01](01.04.md), [correction](../../exercises/S01/01.04/CORRECTION.md), [référentiel juridique](../../resources/LEGAL.md) et [charte éthique](../../ETHICS.md). Les limites d'accès aux textes lors des vérifications antérieures sont documentées dans LEGAL.md et REFERENCES.md.

## 06 / Plan de recherche — 01.05 / M03

Le plan de recherche transforme le cadrage en actions. Il ne contient pas encore les résultats. C'est un document évolutif, dont les révisions doivent être justifiées.

| Étape | Livrable |
|---|---|
| 1 — Problématique | Question et périmètre |
| 2 — Besoins | Informations précises à établir |
| 3 — Sources | Sources potentielles reliées aux besoins |
| 4 — Actions | Requêtes et consultations concrètes |
| 5 — Priorités | Ordre motivé |
| 6 — Réévaluation | Alternatives et critères d'arrêt |

Cinq critères de priorité : **pertinence, qualité potentielle, accessibilité licite, coût, urgence**. Une source facile d'accès n'est pas forcément la meilleure. Une piste inaccessible légalement est à écarter. La priorité ne préjuge pas de la fiabilité des résultats.

Exemple : pour dater la sortie officielle d'un logiciel libre, commencer par le dépôt et les releases, puis le site officiel, la presse spécialisée et les archives Web selon les lacunes. Date d'un commit, d'un tag et d'une publication effective sont distinctes.

### Prévoir les alternatives

Si une annonce est introuvable, essayer une archive, un compte rendu postérieur ou un bilan d'activité pertinent. Si les sources divergent, rechercher une trace de réalisation et examiner leurs origines. Ne pas répéter indéfiniment la même requête.

Exemple fictif Val-des-Pins : vérifier une inauguration et exactement dix événements publics dans la période. Définir l'inclusion du 31 décembre, la portée du mot public, le comptage des séances et doublons, et distinguer annoncé, annulé, réalisé, indéterminé.

| Constat | Verdict sur « exactement dix » |
|---|---|
| 8 événements établis, liste incomplète | Indéterminé |
| 10 événements établis, liste incomplète | Au moins dix ; total exact indéterminé |
| 10 événements établis, couverture suffisamment complète | Confirmé selon les règles de comptage retenues |
| 11 événements distincts établis dans le périmètre | Infirmé |

Chercher tous les événements pertinents, pas seulement les dix attendus. Fixer la limite de temps, les conditions de preuve suffisante et les cas de suspension juridique avant de rechercher.

Voir [cours M03](01.05.md) et [correction](../../exercises/S01/01.05/CORRECTION.md), références M01 et M05.

## 07 / Recherche documentaire — 01.06 / R01

Le moteur de recherche découvre les documents ; le document original et son passage pertinent étayent les affirmations. Une réponse de moteur, un résumé ou un titre tronqué ne constitue pas à lui seul une preuve.

| Opérateur présenté | Fonction |
|---|---|
| `"expression exacte"` | Cibler une expression |
| `site:exemple.org` | Limiter à un site ou domaine |
| `filetype:pdf` | Cibler un type de fichier |
| `-mot` | Exclure un terme |
| `before:2025-01-01` | Filtrer selon les dates de mise à jour des documents avant la date, selon le moteur |
| `after:2024-01-01` | Filtrer selon les dates de mise à jour des documents après la date, selon le moteur |

Syntaxe enseignée à partir de l'aide Google (R01) ; les autres moteurs peuvent différer. Une recherche de site n'en garantit pas l'exhaustivité. Les filtres temporels ne prouvent pas la date de publication originale ou celle d'un événement.

Commencer par des mots discriminants, puis ajuster : synonymes, nom officiel, référence, autre moteur, filtre retiré ou moteur interne du site. Conserver les requêtes effectivement exécutées.

### Portails étudiés

| Source | Usage |
|---|---|
| [Légifrance](https://www.legifrance.gouv.fr/) | Lois, décrets, arrêtés, codes et JORF |
| [data.gouv.fr](https://www.data.gouv.fr/) | Jeux de données ouvertes |
| [INSEE](https://www.insee.fr/) | Statistiques démographiques, économiques et sociales |
| [Vie publique](https://www.vie-publique.fr/) | Rapports publics et documentation institutionnelle |
| [Archives nationales](https://www.archives-nationales.culture.gouv.fr/) | Documents et archives publiques |

Identifier le producteur du document, pas seulement son hébergeur. La qualité institutionnelle d'une source ne suffit pas à démontrer chacune de ses affirmations.

### Dates et versions

| Date | Sens |
|---|---|
| Signature | Date à laquelle le texte a été signé |
| Publication | Date de publication officielle |
| Entrée en vigueur | Date de prise d'effet des dispositions concernées |
| Modification | Date d'évolution du texte |
| Consultation | Date de consultation de la source |

La version initiale est le texte tel que publié ; une version consolidée tient compte des modifications applicables à la date sélectionnée. Pour une recherche historique, citer le texte initial ; pour une question de droit applicable, choisir la version en vigueur à la date pertinente.

**Cas réel étudié :** [décret n° 2019-1132 du 6 novembre 2019 créant le Parc national de forêts](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000039333912).

| Champ | Résultat vérifié dans la correction du 4 décembre |
|---|---|
| Signature | 2019-11-06 |
| Publication | 2019-11-07, JORF n° 0259, texte n° 7 |
| Entrée en vigueur | 2019-11-08 |
| NOR | TREL1918199D |
| Autorité | Premier ministre ; Conseil d'État entendu, non coauteur |
| Passages | Titre, notice (objet et entrée en vigueur), article 1 I, bloc des signatures |

Le titre et les passages pertinents établissent la création juridique et ses dates ; ils n'établissent pas une inauguration physique. Les versions initiale et consolidée ne sont pas des corroborations indépendantes. La conclusion répond à toutes les dates demandées et explique que la preuve est suffisante pour ce périmètre.

Voir [cours R01](01.06.md), [correction](../../exercises/S01/01.06/CORRECTION.md), références R01–R03.

## 08 / Atelier AT001 — ExifTool

Outil de Phil Harvey pour lire et modifier les métadonnées de nombreux formats. Dans l'atelier : lecture seule. La version constatée dans Oz le 3 décembre était 13.55 ; vérifier la version réellement installée avant une nouvelle utilisation.

```bash
exiftool -ver
exiftool photo.jpg
exiftool -G1 -a -s photo.jpg
exiftool -G1 -a -s -time:all photo.jpg
```

| Option | Utilité |
|---|---|
| -G1 | Afficher le groupe de famille 1 |
| -a | Afficher aussi les balises dupliquées |
| -s | Afficher les noms techniques des balises |
| -time:all | Sélectionner les balises temporelles |

| Groupe | Interprétation et limites |
|---|---|
| EXIF | Appareil, paramètres et dates déclarées |
| IPTC | Métadonnées descriptives et éditoriales |
| XMP | Informations descriptives et historique de traitement s'il existe |
| GPS | Coordonnées éventuellement présentes ; sensibles |
| ICC | Caractéristiques du profil colorimétrique, pas nécessairement du poste de travail |
| System | Informations du fichier sur le système où il est analysé |

DateTimeOriginal est une date de prise de vue déclarée ; le sens de CreateDate dépend du groupe ; vérifier ModifyDate, les dates système et le décalage UTC (OffsetTimeOriginal si présent). FileModifyDate ne suffit pas à dater la prise de vue ou le téléchargement. Même une lecture peut modifier la date d'accès du système de fichiers.

Les trois balises Software, CreatorTool et HistorySoftwareAgent communiquées pendant l'atelier étaient concordantes pour Lightroom 5.7 sous Windows, mais potentiellement issues d'une même opération. PrimaryPlatform et DeviceManufacturer du profil ICC ne prouvent pas le système ni le fabricant de l'ordinateur utilisé. Le fichier lui-même n'a pas été vérifié indépendamment. L'identité de son auteur reste indéterminée.

Noter groupe, nom, valeur, interprétation, limite et corroboration nécessaire. Préserver l'original, limiter les données affichées ou publiées. Une métadonnée peut être modifiée, supprimée, erronée ou héritée ; son absence n'est pas une preuve d'absence.

Voir [AT001](AT001.md), [catalogue](../../resources/TOOLS.md), références T01–T08. La roadmap V1.2 place l'approfondissement des métadonnées en S12 ; l'atelier ne valide pas cette semaine par anticipation.

## 09 / Méthode opérationnelle — Aide-mémoire

```mermaid
flowchart TD
    A["Besoin et mandat"] --> B["Problématique, périmètre, critères d'arrêt"]
    B --> C["Affirmations A01, A02..."]
    C --> D["Plan : sources, actions, priorités et alternatives"]
    D --> E["Collecte licite, journal, sources S01, S02..."]
    E --> F["Vérification, indépendance et contradictions"]
    F --> G{"Éléments suffisants ou limite atteinte ?"}
    G -->|"Piste pertinente et autorisée"| D
    G -->|"Oui"| H["Verdicts et conclusion motivés"]
    H --> I["Relecture, confidentialité et droits de diffusion"]
```

Ce schéma synthétise les notions étudiées ; il ne constitue pas une norme officielle. Le journal de recherche sera approfondi dès 02.01.

### Fiche de source minimale

| Champ | Contenu |
|---|---|
| ID | S01, S02... unique dans le rapport |
| Identification | Titre exact, auteur/organisme, URL |
| Dates | Publication, événement, consultation ; version si utile |
| Nature | Primaire, secondaire ou tertiaire à approfondir en S02 |
| Passage | Article, section, page ou citation courte pertinente |
| Apport | Affirmation(s) concernée(s), information effectivement retenue |
| Appréciation | Pertinence, fiabilité motivée, limites et indépendance |

### Avant de terminer une investigation

- [ ] La problématique est neutre et les termes ambigus sont définis.
- [ ] Chaque affirmation possède un identifiant et des pistes pertinentes.
- [ ] Les critères d'arrêt et les alternatives sont définis.
- [ ] Les accès et la collecte sont licites et proportionnés.
- [ ] Les requêtes réelles, dates et sources sont documentées.
- [ ] Chaque passage étaye précisément l'affirmation associée.
- [ ] Les reprises d'une même source ne sont pas comptées comme indépendantes.
- [ ] Les contradictions, résultats insuffisants et limites sont signalés.
- [ ] Chaque verdict est justifié, y compris indéterminé.
- [ ] La conclusion répond à la problématique et justifie l'arrêt.
- [ ] Les données sensibles et droits de diffusion ont été contrôlés.

Utiliser le [modèle de rapport](../../templates/investigation_template.md), proportionné au mandat. Ne pas attribuer un pourcentage arbitraire de fiabilité ; justifier les niveaux de confiance faible, moyen ou élevé.

### Mise en pratique dans IOZO Workbench

[IOZO Workbench](https://github.com/iozo59/osint-workbench) est notre environnement local d'investigation, développé en parallèle du cursus. L'objectif est de traduire les notions étudiées en outils de travail, et non de remplacer la démarche de l'enquêteur.

**État constaté dans la version de développement 0.2.0-dev :** un coffre = une enquête ; tableau de bord accessible après déverrouillage vérifié, navigation limitée au contexte actif, module ExifTool local isolé avec lecture seule, filtres, SHA-256 et export JSON explicite. Les résultats ne sont pas encore enregistrés automatiquement dans le coffre.

| Acquis de S01 | Fonction de Workbench envisagée | État |
|---|---|---|
| 01.01 — Besoin en renseignement | Tableau de bord, présentation du dossier | Tableau de bord existant ; champs méthodologiques prévus |
| 01.02 — Cadrage | Problématique, objectif, périmètre, exclusions, critères d'arrêt | Prévue |
| 01.03 — Décomposition | Affirmations numérotées, questions, matrice et verdicts manuels | Prévue |
| 01.04 — Droit | Référentiel FR/UE et contrôles de collecte et de publication | Prévue |
| 01.05 — Plan | Besoins, pistes, actions, priorités et alternatives | Prévue |
| 01.06 — Sources | Registre des références, dates, passages et liens aux affirmations | Prévue |
| AT001 — ExifTool | Analyse des métadonnées | Implémentée en développement |

Le premier chantier proposé est le dossier méthodologique (cadrage, affirmations et plan), puis sources, droit et rapport. Le journal de recherche sera conçu après M04 (02.01). Chaque fonctionnalité devra être validée manuellement et techniquement sur données fictives, sans toucher aux coffres réels ni prétendre valider une compétence par le développement.

Voir la [proposition de conception dans Workbench](https://github.com/iozo59/osint-workbench/blob/main/docs/INVESTIGATION.md), la [feuille de route du logiciel](https://github.com/iozo59/osint-workbench/blob/main/ROADMAP.md) et le [catalogue des outils](../../resources/TOOLS.md). Les documents des deux dépôts sont publiés séparément ; le lien vers la conception nécessite la publication correspondante côté Workbench. Aucune nouvelle fonction n'est annoncée comme disponible.

## 10 / Pratique et points de révision

### Retours d'évaluation

| Évaluation | Sujet | Note |
|---|---|---:|
| 001 | Internet Archive — diagnostic | 12/20 |
| 002 | Linux — diagnostic | 13/20 |
| 003 | M01 — cadrage | 17/20 |
| 004 | M02 — décomposition | 12/20 |
| 005 | D01 — droit | 17/20 |
| 006 | M03 — plan de recherche | 14/20 |
| 007 | R01 — document officiel | 16/20 |

Sept évaluations, moyenne arithmétique 101/7 = **14,4/20** (arrondie), quatre unités validées sur 144 ; deux en consolidation. Les barèmes varient selon les exercices. L'atelier ExifTool et les challenges libres ne sont pas notés.

Six challenges débutants Bellingcat sont déclarés résolus le 2 décembre selon la capture et le compte rendu de l'apprenant : voir [entraînement](../../resources/PRACTICE.md). Enseignement transversal : un prix, une enseigne, une plaque ou un autre indice visuel doit être relié à des sources pertinentes et recoupé. Aucun résultat n'est présenté comme vérifié indépendamment ; aucune solution de challenge n'est reproduite.

### Questions d'auto-révision (sans notation)

- En quoi l'OSINT dépasse-t-il la collecte de données publiques ?
- Quelle différence fais-tu entre problématique, objectif, périmètre et conditions de fin ?
- Comment vérifier une affirmation composée et un quantificateur universel ?
- Quand une réponse positive à une question peut-elle infirmer une affirmation ?
- Pourquoi deux publications issues du même communiqué ne sont-elles pas deux preuves indépendantes ?
- Quelles sont les quatre étapes du contrôle juridique ? Quels articles ont été étudiés ?
- Quels sont les six éléments d'un plan et les cinq critères de priorité ?
- Pourquoi trouver dix événements ne suffit-il pas toujours à établir qu'il y en a exactement dix ?
- Comment retrouver la version initiale d'un texte officiel et distinguer ses dates ?
- Que peut-on établir, et que ne peut-on pas établir, à partir de métadonnées concordantes ?

Relire les sections correspondantes après avoir répondu sans support. Revoir en priorité 01.01 et 01.03, puis réinvestir les conditions d'arrêt, la preuve de réalisation, les origines communes et les références précises. Aucune nouvelle validation n'est attribuée par cette fiche.

## 11 / Références et limites

[Bibliographie détaillée](../../resources/REFERENCES.md) : F01–F05 (fondamentaux), M01–M05 (méthodologie), R01–R03 (recherche), D01 (CNIL), T01–T08 (ExifTool et métadonnées). Les identifiants de bibliographie sont distincts des codes de leçon. Voir aussi les sources propres aux corrections historiques et le [référentiel juridique](../../resources/LEGAL.md).

Cette fiche reprend les cours et corrections enregistrés dans le dépôt, sans nouvelle consultation intégrale des documents externes. Le protocole de Berkeley concerne les investigations numériques en droit international ; le College of Policing concerne la pratique policière britannique. Les applications civiles et les tableaux sont des adaptations pédagogiques IOZO, pas des prescriptions légales universelles.

Support de révision rédigé avec l'assistance de ChatGPT, distinct des productions autonomes de l'apprenant. [Licence des contenus originaux](../../LICENSE).

---

**IOZO — Independent OSINT Learning Portfolio**
