# GENESIS OS 0.0.75 — Transfert informations pour APPS — TIA-016
Build G075-R1 • 12 décembre 2026 • Base 0.0.74.

## 1. Retour matériel et console
Le propriétaire a validé la 0.0.74 (dossier, TXT, console et autres fonctions), sauf la conservation du PIN. Le PIN était effacé lors du déverrouillage. Le correctif rend sa durée de vie indépendante des cycles de verrouillage. PIN initial : 000000. PIN SET ou PIN CHANGE ouvre une saisie masquée : ancien PIN, nouveau PIN de six chiffres, confirmation. PIN STATUS ne révèle jamais le code. Ne pas saisir de chiffres sur la ligne de commande. Annulation ou mismatch préserve l'ancien PIN. Trois refus d'ancien PIN bloquent les changements jusqu'au redémarrage ; trois refus au déverrouillage bloquent l'écran jusqu'au redémarrage physique. Les touches Super gauche et droite seules, et Ctrl+Alt+Suppr (touche dédiée ou pavé numérique) ouvrent le menu. Une seule activation par rapport HID ; aucun raccourci ne contourne l'écran verrouillé. Les brouillons et plans non confirmés sont annulés lors de l'ouverture du menu. L'extinction reste via UEFI, aucun ACPI S5 natif.

## 2. Gestion du PIN
Le PIN modifié est conservé en RAM pendant toute la session, y compris après plusieurs verrouillages/déverrouillages. Après redémarrage, il revient à 000000. Aucun accès disque pour le PIN, aucune modification de FAT32. La persistance est introduite dans 0.0.76.

## 3. Stockage et sécurité
Aucune évolution de l’écriture FAT32 depuis la 0.0.74 ; les fichiers utilisateur sont conservés. Utiliser uniquement un SSD dédié, sauvegardé, initialisé. Pas de formatage automatique. Ne jamais traiter le PIN local comme une authentification forte.

## 4. Contrat Claude / Notepad
BootInfo ABI 7, Shell API 1, SDK 0 : inchangés. Code application C freestanding x86-64 et ELF64 de validation statique ; pas de runtime externe opérationnel. Aucun accès direct aux structures noyau, pilote NVMe, vérificateur PIN, saisie PIN ou confirmation d’écritures. Le moteur de document UTF-8, LF/CRLF reste indépendant. Préparer les ports list/stat/open/read/close, création exclusive, sauvegarde avec contrôle de révision, capacités, annulation et erreurs. L’OS contrôle l’audit et les opérations de session. ChatGPT : OS/SDK/ABI ; Claude : APPS/Notepad. Transferts par GitHub, fusion au propriétaire.

## 5. Validation
12 diagnostics SESSION (six ajoutés), 362 diagnostics au total. TASK RUN 10 : 362 diagnostics. Le scénario hôte vérifié donne 359 OK, deux alertes attendues, zéro échec, un ignoré. Les diagnostics sont sans écriture physique. Validation matérielle Lenovo encore attendue.
