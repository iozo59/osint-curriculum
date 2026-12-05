# IOZO / Catalogue des outils OSINT

[Accueil](../README.md) · [Ressources](README.md) · [Cours](../modules/) · [Conventions](../CONVENTIONS.md)

Les outils sont recensés après découverte pratique. Une expérimentation ne vaut pas validation d'une compétence ni intégration dans Oz.

## Environnement d'investigation

### IOZO Workbench

| Champ | Information |
|---|---|
| Dépôt | [iozo59/osint-workbench](https://github.com/iozo59/osint-workbench) |
| Fonction | Espace d'investigation local, cloisonné par coffre d'enquête |
| Version | 0.2.0-dev ; pas de release stable annoncée |
| Disponible en développement | Coffres gocryptfs, tableau de bord après déverrouillage vérifié, ExifTool local isolé |
| Application de S01 | Cadrage, affirmations, plan de recherche, registre de sources, droit et rapport : chantier proposé |
| Limites | Données méthodologiques et résultats d'analyse non persistés automatiquement dans le coffre ; sécurité et release à approfondir |
| Documentation | [Fiche S01](../modules/S01/RECAP.md), [conception méthodologique proposée](https://github.com/iozo59/osint-workbench/blob/main/docs/INVESTIGATION.md), [roadmap logicielle](https://github.com/iozo59/osint-workbench/blob/main/ROADMAP.md) |

La méthode reste manuelle ; aucune collecte, aucun verdict ni aucune validation pédagogique automatique. Le journal de recherche est à concevoir après la leçon M04.

## Métadonnées et fichiers

### ExifTool

| Champ | Information |
|---|---|
| Auteur | Phil Harvey |
| Fonction | Lecture et modification de métadonnées ; lecture seule dans nos ateliers |
| Environnement | CLI Linux ; version 13.55 constatée dans Oz le 2026-12-03 |
| Documentation | [Site officiel](https://exiftool.org/), [FAQ](https://exiftool.org/faq.html), [manuel Arch](https://man.archlinux.org/man/exiftool.1p.en), [catalogue des balises](https://exiftool.org/TagNames/) |
| Atelier | [AT001](../modules/S01/AT001.md) |
| Limites | Données déclaratives ou modifiables ; groupes et dates à distinguer ; authenticité à corroborer |
| Confidentialité | Analyse locale, sans transfert externe ; limiter les champs personnels affichés et publiés |
| Intégration Oz | Module Métadonnées intégré à [IOZO Workbench](https://github.com/iozo59/osint-workbench), 0.2.0-dev : accessible uniquement dans une enquête ouverte d’un coffre déverrouillé ; lecture seule, filtres, SHA-256 et export JSON ; application installée non modifiée |

Commande de lecture : `exiftool -G1 -a -s photo.jpg`.

Les futures intégrations seront documentées avec leurs tests, limites, versions et règles de confidentialité.
