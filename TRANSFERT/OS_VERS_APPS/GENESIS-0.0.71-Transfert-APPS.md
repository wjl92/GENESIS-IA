# GENESIS OS 0.0.71 — Transfert informations pour APPS — TIA-013
Build G071-R1 • 12 décembre 2026 • Base 0.0.70.1 • Expérimental.

## 1. Nouveau stockage : première allocation persistante contrôlée
La création physique d'un nouveau fichier `/GENWRITE.TXT` sur SSD NVMe est implémentée dans le noyau natif via le pilote et le VFS internes. Le texte est ASCII imprimable (1–32 octets, sans ajout de BOM ni de fin de ligne). Un seul fichier, une seule allocation de cluster. Aucun écrasement, suppression, renommage, création de répertoire ou écriture générique sur le SSD. Aucun changement GPT, aucune écriture sur GENESISBOOT, GENESISSYS ou réserve. Pas de formatage automatique.

Conditions : environnement Cognitive/Standard, console humaine auditée, NVMe unique/namespace unique, secteur logique 512, contrôles PCI/DMAR/DMA historiques, GPT primaire/secours concordantes, PMBR exact, identité disque et montage inchangés, volume FS 2 de type Basic et nommé GENESISDATA (100 Go décimaux, géométrie exacte du format natif). BPB et sauvegarde, FSInfo et sauvegarde, les deux FAT intégrales et la racine doivent être identiques à l'état initial du formateur (GENESIS.TXT préparé ou déjà marqué). Si des fichiers tiers existent, le plan est refusé. Cela ne constitue pas un fsck généraliste.

## 2. Protocole humain — SSD de test dédié, sauvegardé
Dans la console native ALT+C :
- `VERSION` — vérifier 0.0.71 G071-R1.
- `NVME INIT`, `FS SCAN`, `FS LIST` — identifier GENESISDATA. Si un volume est déjà monté : `FS UNMOUNT`.
- `FS MOUNT 2`, puis `FS CREATEPLAN BONJOUR`. Le plan est en lecture seule et inspecte 47 684 secteurs FAT en plus des métadonnées (peut prendre du temps).
- Vérifier le numéro de série affiché, le nom GENWRITE.TXT et ECRITURES 0. Seulement si cette partition est bien le SSD de test sauvegardé : saisir directement `FS CREATE CODE` en remplaçant CODE par le code à neuf chiffres affiché. Une autre commande, ESC ou ALT+C annule le plan. Ne pas réutiliser le code.
- Attendre la fin. Succès : GENWRITE.TXT CREE, 73 écritures de secteurs, FLUSH et relecture. `FS CAT /GENWRITE.TXT` doit afficher BONJOUR. `FS STAT /GENWRITE.TXT` : 7 octets, `FS VERIFY /GENWRITE.TXT` : chaîne d'un cluster.
- Démonter, redémarrer, refaire NVME INIT / FS SCAN / FS MOUNT 2 et FS CAT /GENWRITE.TXT. Persistance physique à confirmer. Une seconde création est refusée ; ne pas formater pour contourner.
- En cas de refus avant confirmation, aucun WRITE. En cas de résultat incertain pendant/après la confirmation : arrêter, ne pas relancer ni formater ; inspection hors ligne et restauration si nécessaire. Les écritures ne sont pas atomiques face aux coupures. Une FAT sale signale un état possiblement incomplet. Le blocage de nouvelles écritures dans la session ne remplace pas une inspection après redémarrage.

## 3. Contrat technique privé — pas d'API nouvelle pour Claude
BootInfo ABI 7, Shell API 1, SDK 0 (C17 freestanding x86-64), validation statique ELF64 ; pas d'exécution d'application externe. Aucun ajout d'opcode public ni de droit Ring3/IA. VFS interne : VFS_CREATE_PLAN, VFS_CREATE_COMMIT, create_token uint32_t, create_text char[33]. Fonction interne uniquement :
`SsdCreate fat_ssd_create(FatRoRead, SsdDemoWrite, SsdDemoFlush, void*, unsigned block, uint64_t first, uint64_t count, unsigned commit, uint32_t approval, const char text[33]);`
Rapport : état (REFUSED/READY/DONE/IO), écritures tentées, phase, taille, code, LBA interne. Code non cryptographique lié à l'identité du montage et au texte, nouvel examen complet du volume avant WRITE, confirmation à usage unique. Écriture des indicateurs FAT sales, données du cluster 4, FSInfo (indices inconnus), allocation dans les deux FAT, publication de l'entrée courte 8.3, vérification par lecteur FAT de production, indicateurs propres. Chaque secteur : WRITE, FLUSH, relecture exacte. Aucune réparation automatique. Le texte du plan est masqué dans l'audit et historique de commande, mais présent en RAM et sur SSD sans chiffrement.

## 4. Tests et non-régression
317 diagnostics intégrés, 10 séquences ; 15 nouveaux CHECK CREATE 0..14 sur disque simulé en RAM. `TEST SSDCREATE` : 15 tests. `TASK RUN 8` : 186 tests RAM/stockage ; `TASK RUN 10` : tous 317, aucune écriture physique automatisée. Les alertes fixtures physiques absentes restent légitimes. Suite hôte réussie, incluant la création sur fichier sparse via queues NVMe simulées, 73 WRITE/FLUSH, nouvelle lecture après réinitialisation, refus code/identité/duplicata, réserve intacte, simulations de pannes WRITE / FLUSH / relecture. Affichage 001/317 à 317/317 (correctif précédent conservé). Déploiement Lenovo et persistance réelle non validés. SHUTDOWN natif toujours indisponible.

## 5. Instructions Claude — Notepad
Ne pas appeler ces commandes ni les fonctions du pilote depuis APPS, ni reproduire le mécanisme de confirmation dans Notepad. Continuer le modèle de document UTF-8 indépendant, LF/CRLF, lecture/écriture via interfaces simulées, erreurs et validation. Le format TXT commun n'implique pas la disponibilité d'une API d'ouverture/sauvegarde. Préparer l'interface abstraite fichier (open/read/write/close, erreurs, autorisations, limites, conflits, sauvegarde), sans figer les signatures publiques avant accord. Remonter les besoins et tests dans TRANSFERT/APPS_VERS_OS et issue #1. Aucun changement applicatif nécessaire pour cette version.

Coordination : https://github.com/wjl92/GENESIS-IA/issues/1 — ChatGPT OS / Claude APPS. Validation humaine avant fusion.
