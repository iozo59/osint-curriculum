# IOZO / Référentiel juridique OSINT

**France et Union européenne · Dernière révision : 2026-12-03**

[Accueil](../README.md) · [Ressources](README.md) · [Bibliographie](REFERENCES.md) · [Charte éthique](../ETHICS.md) · [Programme](../ROADMAP.md)

Ce référentiel permet de retrouver rapidement les articles étudiés en cours à partir d'une situation concrète. Les intitulés explicatifs sont des titres pédagogiques IOZO, non des intitulés législatifs officiels. Les résumés ne remplacent pas les textes complets ni un avis juridique.

## Index rapide

| Catégorie | Identifiant stable | Article | Intitulé explicite | État |
|---|---|---|---|---|
| Accès informatique | [PEN-323-1](#pen-323-1) | Code pénal, 323-1 | Accès ou maintien frauduleux dans un système informatique | Étudié |
| Vie privée | [CIV-9](#civ-9) | Code civil, 9 | Droit au respect de la vie privée | Étudié |
| Données personnelles | [RGPD-4](#rgpd-4) | RGPD, 4 | Définition des données personnelles et du traitement | Étudié |
| Données personnelles | [RGPD-5](#rgpd-5) | RGPD, 5 | Principes du traitement et minimisation | Étudié |
| Données personnelles | [RGPD-6](#rgpd-6) | RGPD, 6 | Licéité du traitement et bases légales | Étudié |
| Droit d'auteur | [CPI-L122-4](#cpi-l122-4) | CPI, L122-4 | Autorisation de reproduction et de représentation | Étudié |
| Droit d'auteur | [CPI-L122-5](#cpi-l122-5) | CPI, L122-5, 3° a | Exceptions au droit d'auteur : analyse et courte citation | Abordé en correction |

Les sept articles ci-dessus ont été abordés dans la leçon 01.04 ou sa correction. « Étudié » signifie abordé dans le cursus, pas maîtrise de l'ensemble de la disposition. Les références futures sont séparées en fin de document.

## 01 / Accès aux systèmes informatiques

### PEN-323-1

**Article 323-1 du Code pénal — Accès ou maintien frauduleux dans un système informatique**

- Texte officiel : [Légifrance — article 323-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000047052655).
- Version en vigueur depuis le 2023-01-26 ; vérification : 2026-12-03 (version affichée au 2026-12-02).
- Règle : l'accès ou le maintien frauduleux, même dans une partie d'un système de traitement automatisé de données (STAD), est sanctionné.
- Peine de base : trois ans d'emprisonnement et 100 000 € d'amende. Les alinéas suivants prévoient des peines aggravées, notamment en cas d'altération du système ou dans certains systèmes de l'État.
- Application OSINT : ne pas franchir un contrôle d'accès sans autorisation valable. La découverte d'un formulaire de connexion ou l'accessibilité technique d'une ressource ne suffit pas à caractériser une infraction ni à établir une autorisation.
- Mots-clés : authentification, autorisation, intrusion, STAD, accès, maintien.
- Cours : 01.04 / D01 ; approfondissement D03.

**Ne pas confondre :** [Code pénal, article 223-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000024042637) concerne la mise en danger d'autrui par violation manifestement délibérée d'une obligation particulière de sécurité ou de prudence dans les conditions définies par cet article. Ce n'est pas le texte de référence sur l'accès frauduleux. Cette distinction a été vérifiée le 2026-12-03.

## 02 / Vie privée

### CIV-9

**Article 9 du Code civil — Droit au respect de la vie privée**

- Texte officiel : [Légifrance — article 9](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006419288).
- Version en vigueur depuis le 1970-07-19 ; modifiée par la loi n° 70-643 du 17 juillet 1970 ; vérification : 2026-12-03.
- Extrait : « Chacun a droit au respect de sa vie privée. »
- Règle : le juge peut notamment ordonner des mesures pour prévenir ou faire cesser une atteinte à l'intimité de la vie privée, indépendamment de la réparation du dommage.
- Application OSINT : évaluer la nécessité et la licéité de la collecte et de la diffusion d'informations privées. Leur présence sur Internet n'est pas une autorisation générale de réutilisation.
- Mots-clés : vie familiale, intimité, publication, vie privée.
- Cours : 01.04 / D01 ; approfondissement D07.

## 03 / Données personnelles et RGPD

**Texte de référence :** règlement (UE) 2016/679 du 27 avril 2016, applicable depuis le 25 mai 2018. [Texte officiel EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/fra).

**Vérification du 2026-12-03 :** EUR-Lex a présenté un contrôle d'accès automatisé ; les articles 4 à 6 ont été contrôlés dans la reproduction publiée par la CNIL. Reconsulter le texte officiel et ses éventuelles mises à jour avant toute application juridique.

### RGPD-4

**Article 4 du RGPD — Définitions : données personnelles et traitement**

- Lecture : [CNIL — chapitre I, article 4](https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre1).
- Passages étudiés : article 4, points 1 et 2.
- Règle : une donnée personnelle se rapporte à une personne physique identifiée ou identifiable. Le traitement englobe notamment consultation, collecte, conservation, rapprochement, utilisation et diffusion.
- Application OSINT : reconnaître qu'un recoupement ou une publication de données personnelles peut constituer un traitement. Vérifier également si le règlement s'applique à l'activité concernée (notamment articles 2 et 3).
- Mots-clés : identification, consultation, collecte, traitement, diffusion.
- Cours : 01.04 / D01.

### RGPD-5

**Article 5 du RGPD — Principes du traitement et minimisation des données**

- Lecture : [CNIL — chapitre II, article 5](https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre2).
- Passages utiles : paragraphe 1, notamment points b (finalités), c (minimisation), d (exactitude), e (conservation) et f (sécurité) ; paragraphe 2 (responsabilité).
- Règle : lorsque le règlement s'applique, le traitement doit notamment être licite, loyal, transparent, limité à une finalité légitime et aux données nécessaires, exact, assorti d'une durée adaptée et sécurisé. Le responsable doit pouvoir démontrer sa conformité.
- Application OSINT : écarter les informations personnelles sans rapport avec le mandat ; déterminer et documenter les finalités, ne pas accumuler indéfiniment de données.
- Mots-clés : minimisation, pertinence, finalité, conservation, exactitude.
- Cours : 01.04 / D01 ; approfondissement D02.

### RGPD-6

**Article 6 du RGPD — Licéité du traitement et bases légales**

- Lecture : [CNIL — chapitre II, article 6](https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre2).
- Passage étudié : paragraphe 1.
- Règle : identifier au moins une base légale applicable parmi celles prévues par le règlement (consentement, contrat, obligation légale, intérêts vitaux, mission d'intérêt public ou autorité publique, intérêt légitime sous conditions).
- Application OSINT : la publication préalable d'une donnée ne constitue pas, à elle seule, une base légale. Ne pas considérer automatiquement l'intérêt légitime comme acquis ; examiner notamment la nécessité et les droits des personnes concernées.
- Mots-clés : licéité, base légale, consentement, intérêt légitime.
- Cours : 01.04 / D01 ; approfondissement D02.

## 04 / Droit d'auteur et publication

### CPI-L122-4

**Article L122-4 du Code de la propriété intellectuelle — Autorisation de reproduction et de représentation**

- Texte officiel : [Légifrance — article L122-4](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006278911).
- Version en vigueur depuis le 1992-07-03 (loi n° 92-597 du 1er juillet 1992) ; vérification : 2026-12-03.
- Règle : la reproduction ou représentation, même partielle, d'une œuvre protégée nécessite en principe le consentement du titulaire des droits, sous réserve des exceptions applicables.
- Application OSINT : avant de publier une photographie, une capture ou un article, vérifier les droits, l'autorisation, la licence ou l'exception pertinente. Une publication en libre accès n'est pas automatiquement libre de droits.
- Mots-clés : article de presse, photographie, reproduction, diffusion, autorisation.
- Cours : 01.04 / D01 ; approfondissement D04.

### CPI-L122-5

**Article L122-5 du Code de la propriété intellectuelle — Exceptions : analyses et courtes citations**

- Texte officiel : [Légifrance — article L122-5](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006278916/).
- Version affichée en vigueur depuis le 2023-01-01 ; vérification : 2026-12-03.
- Passage abordé : 3°, a.
- Règle : pour une œuvre divulguée, les analyses et courtes citations peuvent relever d'une exception, sous réserve notamment d'indiquer clairement l'auteur et la source et de justifier la citation par la finalité du document dans lequel elle est incorporée. Lire les conditions et limites de l'article entier.
- Application OSINT : privilégier un résumé original et un lien vers la source ; n'insérer qu'une citation justifiée, sans reproduire intégralement un article sous couvert de pédagogie.
- Mots-clés : courte citation, analyse, attribution, exception, droit d'auteur.
- Cours : correction 01.04 / D01 ; approfondissement D04.
- Notre licence CC BY-NC-SA 4.0 n'étend pas les droits de réutilisation des contenus tiers.

## 05 / Recommandations et guides

Ces documents accompagnent l'interprétation et la méthode ; ils ne sont pas eux-mêmes des articles de loi.

| Référence | Utilité |
|---|---|
| [CNIL — Recommandations pour les réutilisateurs de données publiées sur Internet](https://www.cnil.fr/fr/recommandations-reutilisateurs-donnees-internet) | Fiches 1, 2 et 5 : qualification, base légale et minimisation ; vérifiées le 2026-12-03 |
| [Protocole de Berkeley](REFERENCES.md#m01--protocole-de-berkeley) | Chapitres II–IV : principes, cadre juridique et sécurité dans le contexte du droit international |

## 06 / Textes à approfondir ultérieurement

Références déjà prévues dans ROADMAP.md, non encore enseignées en détail dans le cursus. Leur version, leur portée et leurs exceptions seront étudiées avant de créer une fiche individuelle.

| Catégorie | Références prévues |
|---|---|
| Vie privée | Code pénal, art. 226-1 |
| Informatique | Code pénal, art. 323-2 et suivants |
| Données personnelles | RGPD, art. 9, 12–22, 32 |
| Réputation et publication | Loi du 29 juillet 1881, art. 29 |

Points d'entrée : [Légifrance](https://www.legifrance.gouv.fr/), [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/fra), [CNIL](https://www.cnil.fr/).

## 07 / Procédure de mise à jour

À chaque cours juridique, ajouter ou compléter les fiches concernées : identifiant stable, intitulé pédagogique, code et article (alinéa/paragraphe si nécessaire), lien officiel, version et date de vérification, règle, application OSINT, limites, mots-clés et leçon associée. Signaler toute impossibilité de consultation.

Avant une action réelle : vérifier l'accès, la nécessité, la licéité du traitement et la diffusion. Suspendre l'action en cas d'incertitude. Distinguer une disposition légale, une recommandation et une règle interne. Le cursus ne confère aucun pouvoir d'enquête.
