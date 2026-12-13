# GENESIS 0.0.83.1
Build G083-STACK1 | Transfert informations pour APPS | 13 décembre 2026
## 1. Incident et diagnostic
Le Lenovo a signalé DOUBLE FAULT (vecteur 8, erreur 0) dans TASK RUN 10 vers les tests 26/27. Le catalogue indexe FS PWD à 25, FS TREE à 26 et FS UNMOUNT à 27. En comptage à partir de 1, FS TREE est le test 27. Le dernier événement USB PUBLISH est un jalon de démarrage, pas une preuve d'erreur USB.
La piste prioritaire est la saturation de la pile de 64 Kio par appels imbriqués. Le compilateur mesure 9 664 octets pour tree, 13 840 pour run_plan et 11 920 pour l'ancien probe_request, qui peut être imbriqué deux fois. Ce diagnostic n'est pas une confirmation matérielle.
## 2. Correctif de stabilité du noyau
Pile native de 256 Kio avec page de garde de 4 Kio conservée. Sondes de pile GCC par pages. La console native de session est désormais stockée en mémoire statique sous propriété du noyau, non dupliquée dans les cadres MMIO. probe_request descend à 3 024 octets. Le parcours TREE reste borné et en lecture seule.
Le rapport fatal affiche le numéro de test à partir de 1, son nom, RSP, RIP relatif à la section texte, bornes de pile et CR2 (instantané potentiellement ancien sur vecteur 8). Les journaux précédents restent visibles. Le contexte de test est effacé au retour normal.
Aucun test supprimé. Les 425 identifiants et la grammaire GTS restent inchangés. Les comptes matériels restent à confirmer sur le Lenovo.
## 3. Contrats avec GENESIS APPS
Aucun changement de BootInfo ABI 7, BootLaunch ABI 1, SDK ni API applicative. Le chargeur UEFI demeure distinct de GENESIS. L'accueil DIANA, l'explorateur et la superconsole restent des clients des services. DIANA demeure inactive et APP LAUNCH externe reste refusé. Ne pas compiler Notepad dans le noyau. Les applications devront adopter un manifeste et des permissions contrôlées par GENESIS.
Ce correctif ne change pas la langue, les accès disque ni la politique USB. L'USB demeure en lecture seule, pour les supports FAT32 compatibles.
## 4. Mise à jour et recette
Le package contient les deux EFI, TESTS.GTS et FATLAB.IMG. Installation via le menu de la clé USB après validation. La version 0.0.83 officielle est reconnue par taille et CRC, avec sauvegardes G083U1 avant publication; sauvegardes précédentes préservées. Pas de formatage ni de modification GPT/NVRAM.
Tester d'abord sur USB : VERSION, NVME INIT, FS SCAN, FS MOUNT 0, FS TREE, FS UNMOUNT, TASK RUN 10. Puis tester SSD autonome seulement après réussite. Garder la clé de secours. En cas de panne, photographier le nouvel écran fatal, notamment le nom du test.
## 5. Limites de validation
Les contrôles sur hôte (y compris pile limitée à 256 Kio, écran d'exception en 640×360, analyse des cadres compilés et migrations simulées) ne prouvent pas le comportement matériel. Aucun test Lenovo n'a été exécuté ici. Le journal détaillé accompagne cette livraison. Le mécanisme de sauvegarde de version n'est pas encore un rollback automatique.
