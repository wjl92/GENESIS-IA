# GENESIS 0.0.84.2 | Transfert informations pour APPS
Build G084-REC2 - 13 décembre 2026 - récupération ciblée du stockage.
## 1. Incident matériel et correctif
Sur Lenovo, la 0.0.84.1 monte une clé FAT32 sur port 9 (29 163 Mio, étape 14, CC 1). De façon intermittente, le même port échoue à l'étape 7 du descripteur, CC 0, et exige un redémarrage. L'USB3 est détecté mais non montable. Le montage USB2 est donc partiellement validé, la cause exacte du transfert non terminé reste inconnue.
- Le pilote distingue désormais les erreurs de préconditions, doorbell, état contrôleur, acquittement, événement inattendu, completion et délai dépassé sur EP0.
- Récupération limitée au timeout d'un transfert de contrôle identifié, associé au slot stockage distinct du clavier. Envoi de Stop Endpoint, réception d'un événement terminal du TD exact et vérification de l'état Stopped. Puis Disable Slot et confirmation avant de libérer les pages DMA et invalider le volume.
- Événement inconnu, erreur de commande, état non confirmé ou absence de completion : pages conservées et redémarrage demandé. Aucun reset global du contrôleur pendant la session.
- Après récupération, R ou USB RESCAN peut déclencher une nouvelle identification. Aucune relance infinie. La limite existante de commandes du contrôleur subsiste.
- Référence technique : Intel, xHCI Requirements Specification 1.2b, sections Stop Endpoint et Disable Slot. https://cdrdv2-public.intel.com/625472/625472_xHCI_Rev1_2b.pdf
## 2. Superconsole et explorateur
USB ERRORS : ajoute EP0 MOTIF (1 précondition, 2 doorbell, 3 contrôleur, 4 acquittement, 5 événement, 6 completion, 7 timeout), SLOT RECUPERE uniquement si le slot a été fermé avec succès.
USB PORTS, USB STORAGE, USB DIAG N : présence, volume et historique. USB RESCAN et R revalident les supports. USB RESET ne force pas un DMA incertain.
Le journal USB reste en RAM : persistance SSD reportée pour éviter d'introduire des écritures supplémentaires pendant le correctif.
## 3. Contrats APPS et DIANA
Aucune nouvelle API publique ni changement SDK, ABI lancement 1 et BootInfo 7. DIANA inactive. Aucun accès direct aux registres ou au DMA depuis APPS. Les services futurs exposeront des événements et handles révocables. Pas d'écriture USB ni nouvelle prise en charge USB3 dans ce correctif.
## 4. Installation et validation
Migration officielle de 0.0.84.1 vers 0.0.84.2 : sauvegardes G841U1 et antérieures, fichiers vérifiés, chargeur publié en dernier, aucun formatage ou changement GPT/NVRAM. Conserver une clé de secours bootable vérifiée.
Tester d'abord depuis la clé connue, puis installer sur SSD dédie sauvegardé. Démarrer depuis SSD sans clé de test ; insérer, ouvrir, retirer et rebrancher sur port USB2. Répéter dix fois, vérifier clavier, USB ERRORS, USB STORAGE, TASK RUN 10 (425 diagnostics embarqués) et démarrage SSD avec clé déjà connectée.
Tests sur hôte : journal livré avec résultats. Pas de validation matérielle 0.0.84.2. Une récupération peut encore exiger un redémarrage. USB2 HS BOT LUN0, FAT32 RO, secteurs 512, un support ; USB3/UAS/hubs/GPT USB/exFAT/NTFS non implémentés. Pas de garantie de signature Secure Boot ni d'isolation IOMMU native.
