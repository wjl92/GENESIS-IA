# GENESIS 0.0.84 | Transfert informations pour APPS
Build G084-USB1 - 13 décembre 2026 - correctif de stabilité et de diagnostic.
## 1. Base et évolution
Base 0.0.83.1 : l’utilisateur confirme le retour des tests TASK RUN 10 après le correctif de pile. La clé de 16 Go ne monte pas ; la cause n’est pas établie. La 0.0.84 ne prétend pas résoudre tous les supports USB.
- Le chargeur indépendant, l’ABI de lancement 1, BootInfo 7 et le SDK restent inchangés. Pile 256 Kio avec garde.
- Le pilote xHCI traite les échecs terminaux vérifiés séparément des événements incertains. Dans le premier cas, le slot de stockage peut être désactivé et les ressources libérées ; dans le second, le DMA reste épinglé et un redémarrage est exigé.
- La perte d’un média ou un échec de lecture invalide l’accès. Un nouveau montage reçoit une nouvelle génération. Le clavier demeure sur son propre slot.
- Le verrouillage efface le champ après erreur, y compris après un PIN incomplet. Les limites d’essais et le contrôle humain restent inchangés.
## 2. Superconsole / interface
USB PORTS : présence physique, port du clavier et état du stockage.
USB STORAGE : volume FAT32 monté, port et capacité.
USB DIAG N : présence actuelle, dernière étape, code de completion xHCI et identifiant de vitesse du port N.
USB ERRORS : nombre d’incidents et dernière erreur détaillée en RAM ; conservés après retrait, perdus au redémarrage. LOG INFO N ou LOG EVENTS N inclut le nouvel événement USB STORAGE FAULT.
USB RESCAN : actualisation et revalidation. USB RESET : fermeture du seul slot de stockage si sûre, puis nouveau scan. Pas de reset global du contrôleur.
Explorateur : R rescane la présence, démontage et remontage sécurisé. Un seul volume USB montable à la fois ; périphériques non identifiés non présentés comme des fichiers accessibles.
## 3. Contrats APPS et DIANA
Aucune nouvelle API publique d’application. Les commandes de récupération sont réservées au chemin clavier humain audité. Le fournisseur d’applications ne doit pas appeler xHCI, accéder aux zones DMA, contourner la génération du volume ni commander le reset matériel.
Future intégration : GENESIS publiera des événements typés et des handles révocables au service périphériques ; DIANA et la superconsole consommeront les services de haut niveau, sans accès direct au pilote. Les fichiers externes sont des données non fiables. DIANA reste inactive dans cette version.
## 4. Installation et validations
Migration USB → SSD avec reconnaissance de la triplette officielle 0.0.83.1 ; sauvegardes G831U1 sur l’ESP, anciennes sauvegardes conservées. Aucun formatage, changement GPT ou NVRAM. Le chargeur est publié en dernier. La restauration reste une opération de maintenance ; pas de nouveau rollback automatique.
Tests hôte : voir le journal livré pour les résultats vérifiés, notamment erreurs de commande, reset local, faute de lecture et blocage DMA incertain, deux formats de contexte xHCI, PIN et migrations. Les 425 diagnostics sur matériel sont à rejouer.
Limites : USB2 High Speed BOT LUN0, FAT32 RO, secteurs 512, un seul support. USB3 SuperSpeed, UAS, hubs, GPT USB, exFAT et NTFS non implémentés. Test physique nécessaire sur Lenovo et clé de 16 Go.
