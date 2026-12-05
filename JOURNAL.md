# IOZO / Journal de formation

> Un journal de bord quotidien pour documenter le travail effectué, les apprentissages et les décisions pédagogiques.

[Accueil](README.md) · [Programme](ROADMAP.md) · [Progression](PROGRESS.md) · [Carnet de notes](NOTES.md) · [Conventions](CONVENTIONS.md)

## Fonctionnement

Une entrée par journée de formation, classée chronologiquement, avec les activités réellement réalisées, les apprentissages, les difficultés rencontrées, les décisions et la prochaine étape. Indiquer le temps de travail uniquement s'il a été relevé. Distinguer les activités réalisées des activités prévues.

Les notes détaillées restent dans NOTES.md, les validations dans PROGRESS.md et les évolutions structurantes dans CHANGELOG.md. Les entrées renvoient vers les documents concernés. Aucun renseignement personnel ou confidentiel n'est nécessaire dans ce journal public.

## Décembre 2026

### 2026-12-01 — Jour 001

**Phase I · Semaine 01 · Lancement du cursus**

**Temps de formation :** non mesuré.

#### Travail réalisé

- Mise en place de la vitrine professionnelle [IOZO](https://github.com/iozo59) : profil, identité visuelle, authentification SSH dédiée et dépôt de formation.
- Construction du [programme pédagogique](ROADMAP.md) : 19 semaines, 114 unités, progression vers des investigations autonomes.
- Étude de la [leçon 01.01 — Définition et histoire de l'OSINT](modules/S01/01.01.md).
- Première [investigation documentaire sur Internet Archive](exercises/S01/01.01/) : 12/20.
- [Exercice de consolidation sur l'histoire de Linux](exercises/S01/01.01-B/) : 13/20.
- Création d'un [modèle de rapport](templates/investigation_template.md), du [carnet de notes](NOTES.md), de la [bibliothèque documentaire](resources/), du [glossaire bilingue](glossary/) et du [suivi des évaluations](assessments/).
- Réorganisation du cursus en V1.1 : méthode et droit enseignés progressivement, davantage de pratique et CTF distribués sur les semaines.
- Présentation du [cours 01.02 / M01 — Comprendre et délimiter une problématique](modules/S01/01.02.md) ; exercice non réalisé à ce stade.
- Formalisation des [conventions de travail et de publication](CONVENTIONS.md).
- Adoption de la [licence CC BY-NC-SA 4.0](LICENSE) pour permettre le partage non commercial des contenus pédagogiques originaux.

#### Apprentissages et bilan

Les deux exercices diagnostiques montrent une capacité à retrouver des sources originales. Ils mettent aussi en évidence les besoins de consolidation : traiter toutes les affirmations, distinguer la provenance et l'indépendance des sources, interpréter les preuves, conclure explicitement et contrôler les références.

**Résultats :** 2 évaluations, moyenne de 12,5/20, progression de +1 point. Aucune leçon n'est encore validée. Voir le [bilan diagnostique](assessments/diagnostics/S01.md).

#### Décisions pédagogiques

Enseigner la méthode avant d'évaluer son application ; alterner théorie courte et pratique. Conserver les premières tentatives, sans réécriture rétroactive. Mettre à jour et vérifier le dépôt après chaque étape publiable.

#### Prochaine séance prévue — 2026-12-02

Objectif indicatif : 2 heures, pauses comprises.

- Révision de M01, exercice de cadrage et correction : 40 min.
- Pause : 10 min.
- Cours M02 (décomposition des affirmations), exercice et correction : 45 min.
- Pause : 10 min.
- Mini-challenge adapté aux acquis : 15 min.

Premier cours de droit (D01) en option, selon le temps disponible. Ce programme est prévisionnel, non une déclaration de travail effectué.

### 2026-12-02 — Jour 002

**Phase I · Semaine 01 · Méthodologie**

**Temps de formation :** non mesuré ; séance en cours.

#### Travail réalisé

- Révision du [cours M01 — Cadrage](modules/S01/01.02.md).
- [Exercice 01.02](exercises/S01/01.02/) sur une commune fictive, sans recherche demandée : 17/20. Première validation pédagogique.
- Documentation du cours, de l'exercice original, de la correction, des références, du glossaire et du bulletin.
- Étude du [cours M02 — Décomposer une affirmation](modules/S01/01.03.md), puis [exercice 01.03](exercises/S01/01.03/) : 12/20, en consolidation.
- Enrichissement de la bibliographie, du glossaire et du suivi des résultats.
- Entraînement libre sur [Bellingcat Challenge](https://challenge.bellingcat.com/) : 6/6 challenges débutants affichés comme résolus sur une capture fournie par l'apprenant (6/118 au total). Recherche d'images principalement ; recherche documentaire à partir d'un prix de vente pour les statuettes égyptiennes ; recherche des enseignes commerciales et indices de nationalité des plaques d'immatriculation pour une géolocalisation en Allemagne. Méthodes décrites par l'apprenant ; durée et autonomie non vérifiées indépendamment. Activité non notée ; aucune validation supplémentaire de leçon.

#### Bilan intermédiaire

Les cinq rubriques du cadrage sont présentes. À consolider : neutralité de l'objectif, définition des termes ambigus et critères d'arrêt opérationnels.

M02 : la décomposition est globalement comprise, mais la matrice doit couvrir toutes les affirmations et distinguer les verdicts confirmés, infirmés et indéterminés.

**Résultats :** 4 évaluations, moyenne de 13,5/20, 1 leçon validée sur 114. Les leçons 01.01 et 01.03 restent en consolidation.

#### Suite prévue

Après les exercices de méthodologie, alternance avec des challenges externes en entraînement libre. La consolidation ciblée de M02 reste à réaliser ultérieurement.


### 2026-12-03 — Jour 003

**Phase I · Semaine 01 · Droit et méthodologie**

**Temps de formation :** non mesuré ; séance en cours.

#### Travail réalisé

- Étude du [cours D01 — Introduction au droit](modules/S01/01.04.md).
- [Exercice juridique 01.04](exercises/S01/01.04/) : quatre décisions sur des situations fictives, réponse dictée, 17/20.
- Création du [référentiel juridique](resources/LEGAL.md) par catégorie, avec identifiants, titres explicites, textes officiels et applications.
- Mise à jour du bulletin, du glossaire, de la bibliographie et de la progression.
- [Atelier AT001 — ExifTool](modules/S01/AT001.md) : analyse locale d’une photographie téléchargée ; retour de pratique sur les indices de matériel, de date, de logiciel et d’environnement de traitement. Aucune valeur personnelle publiée ; fichier et balises non vérifiés indépendamment. Activité non notée.
- Création du [catalogue des outils](resources/TOOLS.md).
- Audit et préparation locale de [IOZO Workbench](https://github.com/iozo59/osint-workbench), dépôt logiciel distinct : import contrôlé de l’application Enquêtes, documentation et premiers tests (13/13 réussis), cycle gocryptfs sur données fictives réussi. Aucun coffre réel ni certificat privé importé ; application installée inchangée. Travail assisté, non noté ; le module ExifTool reste à développer.
- IOZO Workbench : durcissement du serveur local, limitation des connexions et opérations simultanées, vérificateur de signature Mozilla autonome. 23 tests réussis, nouveau paquet portable construit et autocontrôle réussi avec données jetables. Validation graphique et audit de release encore à faire ; aucune nouvelle validation pédagogique ni modification du service installé.
- IOZO Workbench : ajout d’un mode de démonstration graphique avec coffres simulés et profil Firefox temporaire ; 26/26 tests réussis, autocontrôle portable réussi et fenêtre Coffres ouverte. Validation manuelle des interactions à confirmer. Travail de développement assisté, non noté.
- Retour utilisateur : formulaire Firefox refusé (403). Reproduction dans un navigateur temporaire : Origin null avec la politique no-referrer. Correction par same-origin, sans désactivation du contrôle d’origine ni du CSRF. 27/27 tests réussis, test de régression dans Firefox réussi (ouverture, fermeture, création simulées et Wiki), paquet reconstruit et autocontrôle réussi. Validation visuelle manuelle à confirmer.
- Dépôt IOZO Workbench rendu public selon confirmation de l’apprenant. Intégration du module ExifTool dans la version de développement 0.2.0-dev : analyse locale isolée, SHA-256, recherche, groupes et export JSON. 37 tests réussis, test Firefox et autocontrôle du paquet réussis. Aucune photographie réelle analysée durant ces tests, aucun coffre réel utilisé ; travail assisté et non noté.
- IOZO Workbench : refonte fonctionnelle demandée par l’apprenant. Séparation entre coffres, enquêtes et workspace ; création de répertoires d’enquête dans le montage chiffré, accès aux outils contrôlé côté serveur et révoqué à la sortie. Présentation latérale Mocha/Lavender. 44/44 tests réussis, parcours Firefox réussi et persistance d’une enquête après verrouillage et réouverture d’un coffre gocryptfs jetable vérifiée. Documentation et conventions actualisées ; application installée et données réelles non modifiées. Travail de développement assisté, non noté.
- Clarification du parcours par l’apprenant : un coffre correspond à une enquête. Suppression de la création imbriquée et de l’écran intermédiaire ; déverrouillage ouvrant directement le workspace. Sortie vers les coffres avec révocation des outils, reprise et verrouillage distincts. 45 tests réussis, parcours Firefox et autocontrôle portable sur coffre jetable réussis. Aucun contenu préexistant migré ou supprimé. Travail assisté, non noté.
- Réaudit de la roadmap à la demande de l’apprenant, notamment sur la couverture des réseaux sociaux ; adoption de la V1.2 (24 semaines, 144 unités, 30 CTF indicatifs, cinq examens de phase et cinq rapports de référence). SOCMINT sur trois semaines, OPSEC, exploitation des données, transports, environnement et sources spécialisées renforcés. S01–S04 conservées à l’identique ; aucune nouvelle note ni validation.
- [Cours M03 — Construire un plan de recherche](modules/S01/01.05.md), puis [exercice 01.05](exercises/S01/01.05/) sur Val-des-Pins, scénario entièrement fictif : plan dicté sans recherche demandée, 14/20, leçon validée au seuil. Sources et priorités pertinentes ; stratégie alternative et critères d’arrêt à renforcer. Autonomie supposée, non vérifiée.

#### Bilan intermédiaire

**Résultats :** 6 évaluations, moyenne de 14,2/20 (85/6, arrondi), 3 leçons validées sur 144. Deux leçons restent en consolidation (01.01 et 01.03). La précision des références juridiques et les conditions d’arrêt restent à travailler.

#### Suite prévue

Analyse complémentaire des cinq balises communiquées : distinction entre les indices EXIF/XMP de traitement sous Windows avec Lightroom et les caractéristiques d’un profil ICC. Les métadonnées concordantes ne sont pas nécessairement indépendantes ; fichier et authenticité non vérifiés. Prochaine leçon : 01.06 / R01 — Trouver une information et un document officiel ; réinvestir les critères d’arrêt et la stratégie alternative. Tester manuellement l’interface Métadonnées et poursuivre la validation de Workbench lors d’une séance distincte.

### 2026-12-04 — Jour 004

**Phase I · Semaine 01 · Recherche documentaire**

**Temps de formation :** non mesuré.

#### Travail réalisé

- [Cours R01 — Trouver une information et un document officiel](modules/S01/01.06.md) : requêtes, sources institutionnelles et dates des textes.
- [Exercice 01.06](exercises/S01/01.06/) : recherche du décret de création du Parc national de forêts, réponse dictée, 16/20. Les trois dates et la référence du décret sont exactes ; autonomie supposée, non vérifiée indépendamment.
- Correction : version initiale du Journal officiel, autorité signataire, passage pertinent et justification de l’arrêt. Références officielles contrôlées directement dans les deux versions de Légifrance lors de la reprise de la documentation.

#### Bilan

7 évaluations, moyenne de 14,4/20 (101/7), 4 unités validées sur 144. Les six unités de S01 ont été abordées, dont 01.01 et 01.03 encore en consolidation. La semaine n’est donc pas entièrement validée.

#### Suite prévue

Consolider 01.01 et 01.03, puis poursuivre S02 avec 02.01 / M04 — Journal de recherche : requêtes, résultats négatifs et piste suivante. Réinvestir la citation précise et les critères d’arrêt.

### 2026-12-05 — Jour 005

**Phase I · Révision S01 et anticipation de S02**

**Temps de formation :** non mesuré.

#### Travail réalisé

- Création assistée de la [fiche récapitulative S01](modules/S01/RECAP.md), fondée sur les six cours, leurs corrections et l’atelier AT001 ; questions d’auto-révision et checklist. Aucune nouvelle évaluation ni validation.
- À la demande de l’apprenant, mise en correspondance des acquis S01 avec [IOZO Workbench](https://github.com/iozo59/osint-workbench). Conception proposée du dossier méthodologique (cadrage, affirmations, plan, sources, droit et rapport), ajoutée dans les documentations des deux dépôts. ExifTool reste le seul outil d’analyse implémenté en développement ; aucun nouveau code, test fonctionnel, accès à un coffre réel ou déploiement.

- [Cours 02.01 / M04 — Journal de recherche](modules/S02/02.01.md), étudié en anticipation de S02 ; [exercice](exercises/S02/02.01/) : rapport annuel 2023 de la CNIL. Évaluation 008 : 14/20. La source et le résultat (16 433 plaintes reçues) sont exacts ; une entrée documentée sur trois actions demandées. Vérification du PDF officiel et de la page imprimée 11 (page PDF 13) lors de la correction. Autonomie supposée, non vérifiée indépendamment.
- Ajout du [modèle Markdown de journal](templates/research_log_template.md), sans reconstitution fictive des actions ni modification de la réponse originale.
- Découverte libre de ZBar et qrencode : installation assistée sans privilège dans Tools à partir des paquets Arch signés, lanceurs isolés sans réseau, intégration au gestionnaire Quickshell. Tests synthétiques de génération/décodage et remplacement atomique de deux bundles jetables, signature invalide refusée. Les deux outils sont signalés à jour dans l'état IPC de Quickshell. Aucune mise à jour réelle disponible, aucune modification du système ni nouvelle note. Voir le [catalogue](resources/TOOLS.md).

- Manipulation libre des huit images QR synthétiques par l’apprenant : cinq décodages réussis (original, incliné, flou léger, faible contraste, masque léger) ; trois échecs (minuscule, flou important, masque important), selon la sortie du terminal communiquée. Activité non notée, résultat limité à ce corpus.
- [Cours 02.02 / M05](modules/S02/02.02.md) et [exercice sur les sources](exercises/S02/02.02/) : évaluation 009, 16/20. Toutes les classifications sont correctes ; indépendance des données et des analyses, méthode de résolution des contradictions et limites des données brutes à renforcer. Autonomie supposée, non vérifiée indépendamment.

#### Bilan

9 évaluations, moyenne 14,6/20 (131/9, arrondie), 6 unités validées sur 144. Les unités 01.01 et 01.03 restent en consolidation ; la fiche S01 conserve le bilan arrêté à la fin de S01.

#### Suite prévue

02.03 / M06 — Pertinence, proximité, fiabilité, limites et authenticité d’une source. Réinvestir le journal au fil des exercices et prévoir les consolidations 01.01 et 01.03.

---

**IOZO — Independent OSINT Learning Portfolio**
