# IOZO / Catalogue des outils OSINT

[Accueil](../README.md) · [Ressources](README.md) · [Cours](../modules/) · [Conventions](../CONVENTIONS.md)

Les outils sont recensés après découverte pratique. Une expérimentation ne vaut pas validation d'une compétence ni intégration dans Oz.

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
