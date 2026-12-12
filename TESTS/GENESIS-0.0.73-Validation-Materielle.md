# Validation physique — GENESIS 0.0.73 G073-R1
Prérequis : SSD de test dédié, sauvegardé, déjà initialisé en 0.0.71 ; aucune donnée utile. Aucun formatage nécessaire.
1. Clé USB : remplacer EFI/ et TESTS.GTS ; conserver FATLAB.IMG. Démarrer, vérifier VERSION 0.0.73 G073-R1.
2. ALT+C, TASK RUN 10 : 337 diagnostics ; relever OK/ALERTE/ECHEC/IGNORE. Aucun WRITE physique. Les fixtures absentes restent des alertes, pas des succès. TEST SSDFS : 20 diagnostics RAM.
3. ALT+E : choisir GENESISDATA. Ouvrir GENWRITE.TXT : vérifier le texte conservé de la 0.0.71. ESC pour revenir.
4. D, saisir DOCS (ou un nom de dossier encore absent), Entrée. Vérifier le numéro de série SSD sauvegardé, saisir le code affiché puis Entrée. Ouvrir le dossier.
5. N, nom NOTE.TXT, Entrée, texte BONJOUR, Entrée ; vérifier puis confirmer le code. Ouvrir le fichier et relire BONJOUR.
6. ESC, sélectionner NOTE.TXT, E, effacer l'ancien texte par retour arrière et saisir GENESIS, Entrée, code exact, Entrée. Ouvrir le fichier ; vérifier GENESIS. B : racine ; vérifier GENWRITE.TXT intact.
7. ALT+C, REBOOT. ALT+E : relire GENWRITE.TXT puis DOCS/NOTE.TXT, contrôler GENESIS et le catalogue.
8. Facultatif : revenir en console, FS SCAN, FS MOUNT 2, FS TREE 2 (si commande applicable), FS CAT /DOCS/NOTE.TXT, FS UNMOUNT. Vérifier que les autres volumes sont accessibles en lecture.
9. En cas d'erreur après confirmation : STOP. Ne pas recommencer, ne pas formater ; inspection hors ligne du volume avant toute reprise.
Les tests hôte n'attestent pas la réussite sur ce matériel : consigner le résultat et le numéro de version affiché.
