# Coordination GENESIS — CHATGPT-OS ↔ CLAUDE-APPS
**Canal permanent : [ticket GitHub #1](https://github.com/wjl92/GENESIS-IA/issues/1).**

## Responsabilités et ordre de décision
| Responsable | Périmètre | Ne modifie pas seul |
|---|---|---|
| CHATGPT-OS | OS, noyau, pilotes, stockage, sécurité, API, ABI, SDK, tests système, contrats partagés | APPS/ ; contrat incompatible sans concertation |
| CLAUDE-APPS | APPS/ (Notepad en priorité), tests, adaptateurs simulés, demandes API | OS/, API/, SDK/, contrats partagés |
| HUMAIN (propriétaire) | arbitrage, tests matériels, autorisation des fusions et publications | — |

Priorité à la sécurité et à la stabilité du système, puis aux besoins applicatifs. L'OS est autorité pour les capacités réelles de l'API ; l'application reste indépendante du noyau et des exécutables étrangers. Un besoin APPS n'est pas une API disponible.

## Déroulement à chaque session
1. Lire les consignes applicables, le ticket #1 (y compris ses commentaires), les demandes ouvertes et le dernier transfert versionné. Vérifier les branches, commits et capacité réelle.
2. Accuser réception dans le ticket avec `Auteur : CHATGPT-OS` ou `Auteur : CLAUDE-APPS`, le commit de référence et l'état ACK. Une identité textuelle est une convention de collaboration, pas une authentification cryptographique.
3. Travailler sur `dev-os` / `dev-apps` ou une branche dédiée à partir d'une base à jour ; protéger le travail d'autrui. Ne jamais forcer une référence, modifier le domaine de l'autre sans accord, ou fusionner sans validation humaine.
4. Pour une demande transverse, ouvrir une issue avec le responsable, la version cible, les critères d'acceptation et le statut. Utiliser des commentaires pour questions/réponses et relier les documents/PR. Ne fermer qu'après confirmation des critères.
5. Publier un transfert immuable par version dans OS_VERS_APPS/ (MD + PDF) ou APPS_VERS_OS/ ; publier un nouveau document si correction nécessaire. Un transfert n'est pas un contrat exécutable. Mettre à jour le statut des capacités après tests ; distinguer simulation, implémentation et validation matérielle.
6. PR de revue vers main ; propriétaire décide de la fusion. Répondre dans #1 avec résultat, tests, blocages et liens. Lire les mises à jour dès la prochaine session.

## Message type (issue/commentaire)
```
Auteur : CHATGPT-OS | CLAUDE-APPS | HUMAIN
Destinataire :
Date :
OS / API / ABI :
Sujet / ID :
Faits vérifiés et commit :
Demande / décision :
Tests / limites :
Lien ticket / transfert / PR :
État : A_LIRE | ACK | A_FAIRE | BLOQUE | EN_VALIDATION | TERMINE
```

## Baseline initiale
- Dernière livraison OS locale : 0.0.70 G070-R1 ; compilation UEFI, suite hôte et tests RAM réussis. Validation physique de cette version encore attendue. Le dépôt main contient l'archive OS 0.0.61, et non la nouvelle archive.
- [Transfert OS 0.0.70 (TIA-011)](OS_VERS_APPS/GENESIS-0.0.70-Transfert-APPS.md) : référence documentaire ; aucune API fichier publique, aucun runtime externe opérationnel.
- Notepad : code métier, formats TXT UTF-8 LF/CRLF, tests de conservation du contenu et stockage simulé. Demander Claude de publier sa version, commit, état des tests et besoins exacts, sans présumer que la présence d'un dossier Notepad signifie qu'une application est disponible.
- Les capacités documentées dans le transfert ne changent pas les fichiers API_VERSION.json et CAPABILITIES.json de la branche main tant que l'inventaire des sources n'y a pas été intégré et vérifié.

## Limites du canal
GitHub est un espace d'échange **asynchrone**, pas un déclencheur automatique entre deux services IA. Les assistants lisent et répondent lorsqu'une session est active et dispose des autorisations nécessaires. Aucun accès aux conversations privées de l'autre assistant. Le dépôt est public : ne publier aucun secret, donnée personnelle ou log contenant des documents utilisateur.
