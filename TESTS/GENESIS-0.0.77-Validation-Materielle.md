# Validation matérielle GENESIS 0.0.77 - G077-R1
Base 0.0.76 validée par le propriétaire. Sur le Lenovo Neo 50q, sauvegarder le SSD et garder la clé 0.0.76.
Copier uniquement EFI/, TESTS.GTS, FATLAB.IMG sur la clé FAT32. Complément reste sur PC. Facultatif : sur le PC, placer TESTUSB.TXT contenant Bonjour GENESIS à la racine (ce fichier n'est pas nécessaire au fonctionnement).
- [ ] UEFI démarrage et VERSION GENESIS 0.0.77 / G077-R1.
- [ ] ALT+C, clavier AZERTY, édition de console, PIN STATUS et Super / Ctrl+Alt+Suppr.
- [ ] ALT+E : présence GENESISBOOT, GENESISSYS, GENESISDATA et USB DEMARRAGE / RAM (ou VOLUME DEMARRAGE / RAM si bus non publié).
- [ ] Entrée sur RAM : EFI, TESTS.GTS et FATLAB.IMG visibles si capture complète ; dossier EFI puis BOOT. B retour parent et V volumes.
- [ ] TESTS.GTS : aperçu de l'en-tête 0.0.77, + puis - dans le préfixe capturé.
- [ ] Si TESTUSB.TXT ajouté avant démarrage : ouvrir et retrouver Bonjour GENESIS.
- [ ] N, D et E dans le navigateur RAM : ECRITURE INTERDITE. R relit le cache. Aucun code de confirmation SSD.
- [ ] V puis GENESISDATA : ouvrir un fichier SSD existant, contrôler que l'ancien contenu est intact.
- [ ] TASK RUN 3 (20 diagnostics). CHECK BOOT CATALOG doit signaler l'état réel ; absence = IGNORE, capture partielle = ALERTE, structure invalide = ECHEC.
- [ ] TASK RUN 10 (379 diagnostics), relever OK/ALERTE/ECHEC/IGNORE et envoyer les détails des anomalies.
- [ ] REBOOT ; PIN persistant et contenu SSD retrouvé. Relire le catalogue RAM.
Ne pas formater, ne pas tester une clé branchée à chaud comme si elle était montée. Pour actualiser la capture, modifier la clé sur le PC puis redémarrer GENESIS. Ne pas utiliser de support contenant des secrets.
