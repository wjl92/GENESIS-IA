# GENESIS 0.0.84.1 | Transfert informations pour APPS
Build G084-HID1 - 13 décembre 2026 - priorité clavier et isolation USB au démarrage.
## 1. Incident et correctif
Le Lenovo démarre depuis son SSD sans clé, mais 0.0.84 échoue avec plusieurs clés présentes dès le démarrage (USB CONSOLE FAILED). Une LED fixe est signalée ; elle ne prouve pas une lecture bloquée. Le défaut n'est pas établi sur une marque ou capacité particulière.
- Le code précédent pouvait interrompre la recherche du clavier sur un descripteur USB invalide d'un autre périphérique. Le correctif privilégie les ports USB2 à basse ou pleine vitesse, puis les autres. Ce tri est une heuristique ; seule l'identification HID valide confirme le clavier.
- Un candidat est isolé si la lecture du descripteur est terminée mais invalide, si EP0 est effectivement arrêté avec erreur confirmée, ou si une lecture courte est entièrement terminée et son statut vérifié. Le slot est désactivé et ses ressources libérées seulement après confirmation.
- Un délai dépassé, événement ambigu ou échec de désactivation ne permet pas de réutiliser le DMA. Arrêt sécurisé ; un redémarrage peut rester nécessaire.
- Même protection pour les descripteurs du stockage : une lecture courte achevée ne rend pas le support valide. Pas de promesse de reconnaissance de la clé de 16 Go.
- Pile protégée 256 Kio, verrouillage et effacement du champ PIN, chargeur indépendant, ABI lancement 1 et BootInfo 7 conservés.
## 2. Superconsole et explorateur
USB PORTS : port clavier, présence physique ; BOOT SKIP indique le nombre de candidats écartés et le dernier port, motif et code de completion.
USB DIAG N : dernière étape, code xHCI et vitesse du port N. USB ERRORS : incidents du stockage en RAM. USB STORAGE : volume réellement monté.
USB RESCAN et R dans l'explorateur revalident les volumes. USB RESET agit sur le slot stockage seul, lorsque sûr. Clavier et SSD restent indépendants du volume amovible.
## 3. Contrats APPS et DIANA
Aucune nouvelle API publique, aucun changement SDK. Les applications ne doivent jamais accéder aux zones DMA ou aux registres xHCI, ni contourner les générations de volumes. Les commandes matérielles restent dans le chemin humain audité.
DIANA reste inactive. Le futur service périphériques exposera événements typés, handles révocables et opérations autorisées, utilisables par DIANA, la superconsole et l'explorateur. Les événements et données externes sont non fiables. Le noyau garde le contrôle final.
## 4. Installation, tests et limites
Migration officielle 0.0.84 vers 0.0.84.1 sur SSD : fichiers exacts reconnus, sauvegardes G084U1 et antérieures conservées, publication du chargeur en dernier. Pas de formatage, modification GPT ou NVRAM.
Conserver une clé de secours vérifiée. D'abord démarrer la nouvelle version depuis une clé connue ; après installation et arrêt, retirer cette clé. Tester le SSD sans clé puis avec les différentes clés branchées à chaud et au démarrage. Si l'initialisation échoue, démarrer sans clé de test et transmettre la photo ; le retour matériel reste indispensable.
Tests hôte : voir journal joint, y compris les deux formats de contexte xHCI, priorité clavier, descripteurs courts, refus de réutilisation DMA incertaine et migrations. Les 425 diagnostics doivent être rejoués sur le Lenovo.
Limites inchangées : USB2 High Speed BOT LUN0, FAT32 RO, secteurs de 512 octets, un seul stockage. USB3 SuperSpeed, UAS, hubs, GPT USB, exFAT et NTFS non implémentés. Le correctif ne garantit pas la compatibilité de tous les appareils ni la réussite du boot dans tous les cas.
