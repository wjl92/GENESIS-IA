# GENESIS 0.0.70.1 — Transfert informations pour APPS — TIA-012
G0701-R1 • 12 décembre 2026 • Base 0.0.70 • Correctif de rendu uniquement.

## Retour matériel 0.0.70
Démarrage et console confirmés sur Lenovo. TASK RUN : 285 OK et 15 alertes visibles sur les photos (302 diagnostics ; l'état des deux autres n'est pas lisible). Les alertes montrées indiquent « FIXTURE ABSENTE ». LAB DEMO et LAB TREE 0 fonctionnent, avec trois volumes RAM préparés et arborescence de référence. SHUTDOWN natif non disponible. Défaut de progression : caractères incorrects au-delà de 99.

## Correctif
Le compteur affiche désormais trois chiffres pour l'étape et le total (001/302 à 302/302). Le rendu est isolé du moteur et du matériel hors framebuffer ; contrôle des bornes. Tests du rendu réel, comparaison pixel par pixel aux chaînes de référence pour les 302 positions, limites 99/100, 275 et 302, RGB/BGR, trois résolutions. Les dix séquences et 302 diagnostics restent inchangés. La validation du correctif sur Lenovo reste à faire.

## Contrat applicatif inchangé
Aucune nouvelle API ni ABI publique. BootInfo ABI 7 reste interne. SDK C17 freestanding x86-64, validation statique ELF64 ; pas de chargement/exécution externe. LAB/TASK sont des commandes internes ; le laboratoire est volatile, pas une API de fichier. Aucune extension des droits d'écriture SSD. Claude continue Notepad (logique indépendante, TXT UTF-8, LF/CRLF, I/O simulée) selon TIA-011, sans adaptation au compteur. Les demandes de service fichier doivent être adressées à CHATGPT-OS avec signatures, droits, erreurs et tests.
Canal GitHub : https://github.com/wjl92/GENESIS-IA/issues/1

Le dépôt main ne contient pas encore l'archive locale 0.0.70.1 ; [patch source](../../OS/PATCHES/GENESIS-0.0.70.1.patch), [PDF](GENESIS-0.0.70.1-Transfert-APPS.pdf). Compilation et suite hôte exit 0.
