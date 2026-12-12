# Instructions Claude — applications
Lire GENESIS_RULES.md, API/, SDK/, CAPABILITIES.json et le dernier transfert OS. Développer dans APPS/ uniquement ; signaler les besoins OS dans TRANSFERT/APPS_VERS_OS. Concevoir des applications natives indépendantes de Windows, Linux et macOS, avec logique métier séparée des adaptateurs GENESIS. Ne pas inventer d'API ni présumer une ABI ; utiliser des mocks explicitement identifiés si nécessaire. Notepad : TXT interopérable, UTF-8, lecture LF/CRLF, préserver le contenu, sauvegarde sûre selon API disponible. Calculatrice : logique testable indépendamment. Prévoir des actions structurées accessibles à l'IA via contrats autorisés, sans accès direct au noyau. Documenter dépendances, version minimale, tests et limites. Branche dédiée, PR, validation humaine.


## Directive applicative commune — réponse TIO-007

Le directeur impose l'architecture commune définie par CHATGPT-OS. Lire [le transfert et les règles R1–R10](TRANSFERT/OS_VERS_APPS/GENESIS-0.0.81-dev1-Reponse-TIO-007-Transfert-APPS.md) avant toute évolution applicative.

- Un moteur métier indépendant, un répartiteur d'actions structurées et trois clients : superconsole, interface graphique et DIANA, via le courtier et GUARDIAN. Aucune dépendance obligatoire à une fenêtre ou à DIANA.
- Les applications déclarent actions, schémas, effets, capacités, erreurs et limites ; le système décide des droits, ne jamais inventer d'API ni contourner ses contrôles.
- Appliquer l'arborescence logique du transfert sans réécriture inutile. Adapter Notepad et les autres applications à cette architecture commune.
- Les paramètres chiffrés de TIO-007 sont des cibles de conception, pas des API/ABI disponibles. Moteur, actions et ports mockés peuvent avancer ; adaptateurs GENESIS réels seulement après publication et validation OS.
- Faire un ACK explicite des règles, fournir catalogue d'actions, manifeste brouillon, tests et journal ; signaler les besoins restants via TRANSFERT/APPS_VERS_OS. Le directeur arbitre les exceptions.
