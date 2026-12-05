# IOZO / Conventions du projet

**Version 1.0 — 2026-12-01**

> Comprendre, pratiquer, vérifier, documenter, publier.

[Accueil](README.md) · [Programme](ROADMAP.md) · [Méthodologie](METHODOLOGY.md) · [Éthique](ETHICS.md) · [Carnet de notes](NOTES.md)

Ce document centralise les conventions internes du cursus et du dépôt. Elles ne constituent ni une norme professionnelle certifiée ni une interprétation juridique officielle. Le droit applicable et les conditions des plateformes priment. Les règles peuvent évoluer par commit documenté.

## 01 / Pédagogie

- Alterner micro-cours de 5 à 15 minutes, démonstrations, exercices, CTF, investigations et pauses. Enseigner la méthodologie et le droit tout au long du cursus.
- Enseigner une compétence avant de l'évaluer. Chaque leçon présente ses objectifs, des exemples et des sources précises.
- Chaque exercice indique le niveau, la durée indicative, le périmètre, les outils autorisés, le livrable et le barème.
- Aucun indice ni solution avant la remise d'un exercice évalué. Distinguer travail guidé et travail autonome.
- Corriger et expliquer le raisonnement. Réviser à J+1, J+7 et J+30, selon les besoins. Adapter le rythme, sans rattrapage massif obligatoire.
- Intégrer une technique à Oz après compréhension et maîtrise manuelles. Le développement sert l'apprentissage.
- Identifier les supports, corrections et travaux réalisés avec assistance d'une IA ; ne pas les présenter comme des productions autonomes.

## 02 / Organisation du dépôt

| Emplacement | Rôle |
|---|---|
| `README.md` | Présentation et navigation |
| `ROADMAP.md` | Programme versionné |
| `PROGRESS.md` | États et validations des leçons |
| `NOTES.md` | Bulletin, historique, moyennes et appréciations |
| `JOURNAL.md` | Journal quotidien : travail réalisé, bilan et prochaine étape |
| `CONVENTIONS.md` | Règles internes et procédure de publication |
| `METHODOLOGY.md` | Méthode pédagogique et barème |
| `ETHICS.md` | Charte éthique |
| `LICENSE` | Texte intégral de la licence CC BY-NC-SA 4.0 |
| `CHANGELOG.md` | Évolutions significatives |
| `modules/` | Cours et fiches techniques |
| `resources/` | Références, droit, outils, entraînement |
| `glossary/` | Vocabulaire français/anglais |
| `exercises/` | Énoncés, réponses originales et corrections |
| `assessments/` | Bilans, évaluations et examens |
| `templates/` | Modèles réutilisables |
| `assets/` | Graphiques, bannières et illustrations |

Utiliser les index de dossiers et les liens relatifs. Éviter la duplication inutile : centraliser les notes dans NOTES.md, les états dans PROGRESS.md et la bibliographie dans resources/, avec renvois dans les documents concernés.

## 03 / Nommage et identifiants

| Élément | Convention | Exemple |
|---|---|---|
| Documents structurants à la racine | Nom en majuscules | `CONVENTIONS.md` |
| Semaine | S + deux chiffres | `S01` |
| Leçon | SS.LL, deux chiffres par groupe | `01.02` |
| Fiche de cours | modules/Sxx/SS.LL.md | `modules/S01/01.02.md` |
| Dossier d'exercice | Identifiant et suffixe si nécessaire | `exercises/S01/01.01-B/` |
| Énoncé | README.md dans le dossier d'exercice | `exercises/S01/01.01/README.md` |
| Réponse initiale | Ex_SS.LL.md ou suffixe correspondant | `Ex_01.01_B.md` |
| Correction | CORRECTION.md | `exercises/S01/01.01-B/CORRECTION.md` |
| Réponse révisée | Version distincte | `Ex_01.01_B_v2.md` |
| Affirmation dans un rapport | A + numéro unique | A01, A02 |
| Source dans un rapport | S + numéro unique | S01, S02 |
| Source de correction | C + numéro unique | C01, C02 |
| Évaluation | Numéro chronologique sur trois chiffres | 001, 002 |
| Examen de phase | E + deux chiffres | E01 à E05 |

Les identifiants de la bibliographie (F01, M01, D01, etc.) sont propres à ce catalogue. Un identifiant de leçon déjà utilisé n'est pas réattribué silencieusement : une réorganisation explique sa migration. Toute révision de la roadmap conserve les acquis, met à jour la progression, les objectifs, les dates d’examen et la présentation du dépôt, et documente les changements d’identifiants des unités non commencées. Privilégier des noms de fichiers explicites, sans espaces ni accents, en respectant les chemins existants. Ne pas renommer les originaux après coup.

## 04 / Rédaction Markdown

- Supports, réponses et corrections en français ; présentation du portfolio bilingue et vocabulaire professionnel français/anglais.
- Fichiers UTF-8 ; dates de référence au format ISO 8601 (AAAA-MM-JJ). Pour les horodatages, préciser le fuseau lorsque pertinent ; ne pas inventer une précision absente.
- Un titre H1 par document, titres H2/H3 hiérarchisés, paragraphes courts. Identifier le langage des blocs de code lorsque possible.
- Liens descriptifs et relatifs pour le dépôt ; texte alternatif des illustrations ; Mermaid pour les schémas simples ou SVG locaux compatibles avec GitHub.
- Réserver les encadrés GitHub NOTE, IMPORTANT et WARNING aux informations qui les justifient.
- Identité IOZO : style sobre, palette Catppuccin Mocha, accent Lavender pour les créations graphiques. Pas de statistiques décoratives ni de compétences fictives.
- Ne pas corriger silencieusement un fichier de réponse original, même pour l'orthographe ou la mise en page.

## 05 / Sources et traçabilité

Privilégier les documents primaires, les textes officiels, les archives, les publications scientifiques et les documentations de référence. Une source primaire ou institutionnelle n'est pas automatiquement exacte.

Pour chaque source, consigner :

- Identifiant, titre exact, auteur ou organisme, URL originale.
- Date de publication, de mise à jour ou de l'événement (les distinguer) et date de consultation. Indiquer « non déterminée » si nécessaire.
- Passage pertinent (page, paragraphe, article ou section), information retenue et affirmation associée.
- Nature, pertinence, provenance, appréciation motivée de la fiabilité, limites et indépendance.
- Lorsque pertinent et autorisé : copie ou archive, date et heure de collecte, empreinte SHA-256 et journal des transformations.

Identifier les reprises d'une même source. Ne pas présenter deux publications comme deux confirmations indépendantes sans justification. Éviter les pourcentages arbitraires de fiabilité. Une citation doit étayer précisément l'affirmation associée. Vérifier les liens ; ne jamais inventer une référence, une consultation ou un passage.

En droit, vérifier la version applicable, les conditions, exceptions et le contexte. Distinguer obligation légale, recommandation institutionnelle et règle de prudence interne. Voir [resources/](resources/).

## 06 / Méthode d'investigation

Utiliser le [modèle de rapport](templates/investigation_template.md), proportionné à l'exercice. Les rubriques inutiles peuvent être indiquées comme non applicables.

1. Définir la problématique, l'objectif, le périmètre, les exclusions et les critères d'arrêt.
2. Décomposer les affirmations en éléments vérifiables.
3. Construire un plan de recherche ; documenter les outils, requêtes, résultats et pistes infructueuses pertinentes.
4. Collecter, identifier et qualifier les sources ; préserver les originaux et distinguer les copies de travail.
5. Analyser et recouper ; rechercher les contradictions et les hypothèses concurrentes.
6. Identifier les limites et expliciter les incertitudes.
7. Conclure en répondant à la problématique et à chaque affirmation.
8. Relire, contrôler la reproductibilité, les références et le droit de diffusion.

Distinguer ce qui est observé, rapporté, déduit ou hypothétique. Verdicts par affirmation : confirmé, infirmé ou indéterminé, avec justification et niveau de confiance faible, moyen ou élevé. Une absence de résultat n'est pas une preuve d'absence.

## 07 / Évaluations et conservation

- Notation sur 20 ; seuil de validation : 14/20. Barème général dans [METHODOLOGY.md](METHODOLOGY.md) ; tout barème adapté est annoncé avant l'exercice.
- Conserver les notes initiales, y compris les diagnostics. Une correction assistée ne remplace pas une note autonome et ne valide pas à elle seule une compétence.
- Indiquer le type, la date, l'identifiant, la note, les critères et les retours utiles. Ne pas prétendre avoir vérifié l'autonomie lorsqu'elle repose sur les consignes ou déclarations.
- Statuts : à faire, cours présenté / exercice à faire, en consolidation, validée. Ne valider qu'après évaluation des compétences enseignées.
- Moyenne générale arithmétique, sans coefficient, sur toutes les tentatives notées. Le graphique `assets/grades.svg` utilise une échelle de 0 à 20, avec seuil de 14/20. Mettre à jour notes, graphique, statistiques et progression ensemble.
- Préserver les réponses initiales sans modification ; corrections, révisions et travaux assistés dans des documents distincts. Comparer les empreintes des copies lorsque pertinent.
- Ne pas divulguer les sujets d'examens à venir ni les solutions de CTF dont la publication est interdite.

## 08 / Droit, éthique et OPSEC

Appliquer la [charte éthique](ETHICS.md) avant collecte, avant conservation et avant diffusion.

- Respecter le mandat, sans accès non autorisé ni contournement de contrôles d'accès. Utiliser des cibles fictives, autorisées ou des sources publiques adaptées au mandat.
- Minimiser les données personnelles ; respecter la vie privée, le droit d'auteur, les règles de réutilisation et les conditions des services.
- Maintenir la séparation du laboratoire Oz et des activités personnelles ; ne jamais publier de clés privées, jetons, mots de passe, paramètres sensibles ou dossiers confidentiels.
- Vérifier les risques de divulgation indirecte (métadonnées, captures, chemins, données identifiantes). Anonymiser lorsque nécessaire.
- Suspendre une action ou une diffusion en cas d'incertitude juridique ou éthique. Le contenu non publiable reste en local ; le portfolio peut présenter un bilan non sensible.

### Installation des outils dans Oz

- La session Oz est non administratrice : aucun sudo, aucun changement des paquets système ni de la session personnelle. Installer les outils dans `~/Tools/<outil>/`, avec un lanceur dédié et les dépendances locales nécessaires lorsque possible.
- Privilégier les sources officielles, vérifier signatures et empreintes avant exécution ; ne pas contourner les protections si une dépendance manque. Les bibliothèques système éventuellement réutilisées restent en lecture seule dans le bac à sable.
- Isoler l'exécution avec Bubblewrap ; ne rendre accessibles que les fichiers et dossiers nécessaires. Couper le réseau lorsqu'il n'est pas utile à l'analyse. Documenter les limites réelles de l'isolation.
- Enregistrer chaque outil installé dans le gestionnaire Tools de Quickshell (métadonnées et version locale) et vérifier sa présence. Ne permettre l'installation via le bouton qu'après confirmation et mise en place d'un mécanisme de mise à jour vérifié ; sinon afficher explicitement « Installation manuelle ».
- Tester sur des données synthétiques, conserver les configurations et données de l'utilisateur lors des mises à jour, puis documenter les versions et limites dans [le catalogue](resources/TOOLS.md). Ne pas assimiler un test de déploiement à une validation pédagogique.

### Licence des contenus pédagogiques

Les contenus originaux, dans la limite des droits détenus par leurs auteurs, sont sous [CC BY-NC-SA 4.0](LICENSE). Conserver les attributions et les licences des éléments de tiers ; ne pas les placer sous notre licence sans autorisation. Les logiciels éventuels auront une licence propre. Vérifier les droits de redistribution avant chaque publication.

## 09 / Conventions Git

Messages en anglais, courts, explicites, à l'impératif, selon le format `type: description` (périmètre facultatif : `type(scope): description`). Convention interne inspirée de Conventional Commits.

| Préfixe | Usage | Exemple |
|---|---|---|
| `docs:` | Cours, exercices, références, notes, évaluations | `docs: add lesson 01.02 and assessment feedback` |
| `fix:` | Correction documentaire ou fonctionnelle | `fix: correct historical source reference` |
| `feat:` | Nouvelle fonctionnalité d'un outil | `feat: add evidence registry` |
| `test:` | Tests | `test: verify metadata extraction` |
| `refactor:` | Réorganisation sans modification fonctionnelle | `refactor: reorganize investigation modules` |

Un commit cohérent par étape pédagogique terminée ou évolution logique. Ne pas inclure de modifications sans rapport. Ne pas réécrire l'historique publié pour effacer une erreur pédagogique. Les corrections restent traçables.

Avant tout commit : examiner `git status --short`, les modifications et les nouveaux fichiers ; vérifier la confidentialité, les références et les liens. Utiliser `git diff --check` et, après ajout, `git diff --cached --check`. Ajouter uniquement les fichiers concernés.

L'apprenant conserve la main sur le commit et le push, sauf autorisation explicite contraire. Après publication, contrôler le résultat sur GitHub et la synchronisation locale/distante.

## 10 / Checklist de fin d'étape

> Une étape est terminée lorsque le travail est documenté, contrôlé et publié s'il est publiable.

Vérifier tous les emplacements ci-dessous. Modifier uniquement ceux concernés par l'étape ; ne pas fabriquer de contenu ou de résultats pour remplir une rubrique.

- [ ] `modules/` : cours, exemples et références.
- [ ] `resources/` : sources, outils et lectures ; après chaque cours de droit, compléter [LEGAL.md](resources/LEGAL.md) (catégorie, article, titre explicite, lien officiel, version, vérification, application et limites).
- [ ] `glossary/` : nouvelles notions et vocabulaire bilingue.
- [ ] `exercises/` : énoncés, réponses originales, corrections ou versions révisées.
- [ ] `assessments/` : bilan et évaluations réalisées.
- [ ] `NOTES.md` et `assets/grades.svg` : historique, moyenne, graphique, appréciations.
- [ ] `PROGRESS.md` : état réel des leçons.
- [ ] `JOURNAL.md` : compléter en fin de séance l’entrée du jour (travail réalisé, bilan, décisions et prochaine étape) ; renseigner la durée seulement si elle a été mesurée.
- [ ] `templates/` : modèles améliorés si nécessaire.
- [ ] `ROADMAP.md` : programme actualisé si nécessaire.
- [ ] `README.md` et index : liens et navigation à jour.
- [ ] `CHANGELOG.md` et `CONVENTIONS.md` : évolutions importantes et nouvelles règles, si nécessaire.
- [ ] Contrôle qualité : sources, liens, dates, cohérence des notes, données sensibles, règles de publication.
- [ ] Git : examiner les changements, préparer le message, faire le commit et le push, puis vérifier la publication.

## 11 / Évolution des conventions

Toute nouvelle règle durable est ajoutée ici, avec modification des documents concernés si nécessaire. Documenter les changements significatifs dans CHANGELOG.md. Le cursus demeure évolutif ; ne pas appliquer rétroactivement une convention pour altérer une réponse originale ou effacer une note.

---

**IOZO — Independent OSINT Learning Portfolio**
