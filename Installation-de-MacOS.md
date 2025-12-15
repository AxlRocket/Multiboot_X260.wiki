## 1. Formatter l'USB

Ouvrez rufus et formattez l'USB en disque d'amorçage EFI en système FAT32

## 2. Copier le dossier EFI

Copiez le dossier "EFI" présent dans le dossier MACOS

## 3. Télécharger le recovery de Ventura

Allez dans le dossier TOOLS et ouvrez une fenêtre de commande (Maj + clic droit -> Ouvrir une fenêtre de commandes ici) puis entrez la commande :  
  
`py macrecovery.py -b Mac-4B682C642B45593E -m 00000000000000000 download`  
  
Le dossier "com.apple.recovery.boot" apparaitra et sera à copier à la racine de votre USB

## 4. Récapitulatif

Vous devez avoir à la racine de votre USB les dossiers :
- EFI
- com.apple.recovery.boot

## 5. Booter sur l'USB

Appuyez sur la touche F12 au démarrage de votre machine, un menu de sélection apparaitra, choisissez votre USB

## 6. Partitionnement du disque

Une fois l'installateur lancé, il faudra supprimer et partitionner notre disque dur (200Go pour MAC en format APFS)

## 7. Installation

Laissez le système s'installer tranquillement, il devrait redémarrer plusieurs fois
(Pour ne pas à avoir à tout le temps appuyer sur F12 au démarrage, définissez un ordre de BOOT dans le BIOS)

> [!IMPORTANT]
> Vous ne pouvez pas démarrer MacOS sans votre USB  
> Conservez cette USB pour la dernière étape