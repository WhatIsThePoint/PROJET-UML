# Système de gestion du complexe sportif

Projet UML réalisé avec PlantUML.

## Organisation

- `diagrams/source/` : sources PlantUML et style partagé.
- `diagrams/generated/overview/` : diagramme de classes complet.
- `diagrams/generated/classes/` : diagrammes isolés par classe.
- `diagrams/generated/sequence/` : diagrammes de séquence.
- `diagrams/generated/state/` : diagrammes d'états-transitions (Mermaid).
- `diagrams/generated/component/` : diagramme de composants.
- `diagrams/generated/deployment/` : diagramme de déploiement.
- `docs/reference/Rapport_UML.pdf` : rapport du projet (dernière version).
- `docs/conformite-composants-deploiement.md` : conformité des diagrammes de composants et de déploiement au cours.

## Génération

Depuis la racine du projet, avec PlantUML installé :

```powershell
java -jar plantuml.jar -charset UTF-8 -tpng -o ../generated/overview diagrams/source/class_diagram.puml
java -jar plantuml.jar -charset UTF-8 -tpng -o ../generated/classes diagrams/source/classes_isolated.puml
java -jar plantuml.jar -charset UTF-8 -tpng -o ../generated/sequence diagrams/source/sequence_diagrams.puml
java -jar plantuml.jar -charset UTF-8 -tpng -o ../generated/component diagrams/source/component_diagram.puml
java -jar plantuml.jar -charset UTF-8 -tpng -o ../generated/deployment diagrams/source/deployment_diagram.puml
```

Les diagrammes d'états-transitions ont été réalisés avec Mermaid ; seuls les PNG sont versionnés.
