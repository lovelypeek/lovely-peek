# Lovely Peek — téléchargements / downloads

Ce dépôt sert uniquement à distribuer Lovely Peek pour Windows. Un seul installateur pour les deux éditions : Free
(gratuite) et Pro (abonnement, activée par une clé de licence). Il ne contient pas le code source de Lovely Peek,
logiciel propriétaire.

*This repository only distributes Lovely Peek for Windows. One installer for both editions: Free and Pro (subscription,
activated with a licence key). It does not contain Lovely Peek's source code (proprietary software).*

## Télécharger / Download
Dernière version : « Releases » → version marquée « Latest ». Site officiel : https://lovelypeek.com

*Latest version: "Releases" → the version marked "Latest". Official website: https://lovelypeek.com*

Système : Windows 11, 64 bits. Windows 10 n'a pas encore été testé.

*System: Windows 11, 64-bit. Windows 10 has not been tested yet.*

## Vérifier le fichier / Verify the file (facultatif / optional)
L'installateur est signé numériquement au nom de **Wilfred ELIAZORD** (clic droit › Propriétés › Signatures
numériques). Chaque version est aussi accompagnée d'un fichier `SHA256SUMS.txt`. Sous Windows (PowerShell) :

*The installer is digitally signed by **Wilfred ELIAZORD** (right-click › Properties › Digital Signatures). Each version
also comes with a `SHA256SUMS.txt` file. On Windows (PowerShell):*

    Get-FileHash .\Lovely-Peek-Setup.exe -Algorithm SHA256

L'empreinte affichée doit être identique à celle de `SHA256SUMS.txt`.

*The displayed hash must match the one in `SHA256SUMS.txt`.*

## Licences / Licenses
Lovely Peek est distribué selon son contrat de licence : https://lovelypeek.com/licence.
Il utilise des composants libres, dont Qt et Qt for Python (PySide6, Shiboken6) sous licence LGPL-3.0. Le code
source exact de ces bibliothèques est publié dans la version « Sources LGPL : Qt 6.12.0, PySide6 / Shiboken6 6.12.0 »
(étiquette `sources-qt-6.12.0`). Les liens « Source code (zip / tar.gz) » ajoutés automatiquement par GitHub ne
contiennent que ce README.

*Lovely Peek is distributed under its licence agreement: https://lovelypeek.com/en/licence. It uses open-source
components, including Qt and Qt for Python (PySide6, Shiboken6) under the LGPL-3.0 licence. The exact source code of
these libraries is published in the release "Sources LGPL : Qt 6.12.0, PySide6 / Shiboken6 6.12.0" (tag
`sources-qt-6.12.0`). The "Source code (zip / tar.gz)" links added automatically by GitHub only contain this README.*

Éditeur / Publisher : Wilfred ELIAZORD — Contact : contact@lovelypeek.com
