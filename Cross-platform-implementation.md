Docs and more about reimplementation of this project in a cross-platform enviroment

# Key functionality

* Clone/access `pass` password repositories (usually via copy/Git/SSH)
* List available files and folders (browse multi-level structure)
* Decode GPG-encrypted files
* Store GPG passphrase in the secure keychain (eg TouchID compatible)
* Show/copy either password (first line) or full text (complete file)
* Add/edit/generate passwords and store + perform git commits
* Clear pasteboard after certain amount of time

## Future features

* Show a splash screen
  * Hide the app content for privacy when outside app
* iOS Password manager extension (see [Third Party Password Manager extensions](https://github.com/mozilla/firefox-ios/commit/2878e16ccf3b3c4ea7ae329fb166e87f20504a7c#diff-a05cccb716cc13b8050a64b97b1caffcR91))
* Copy just specific fields (eg username, password etc)
* USB interface for transferring files (ala VLC, iBooks and other apps)

# Framework

* Ionic Framework v2 <http://ionicframework.com/docs/v2/>
  * Clipboard plugin <http://ionicframework.com/docs/v2/native/clipboard/>
  * Dialogs <http://ionicframework.com/docs/v2/native/dialogs/>
  * File <http://ionicframework.com/docs/v2/native/file/>
  * Local Notifications <http://ionicframework.com/docs/v2/native/local-notifications/>
  * Splashscreen <http://ionicframework.com/docs/v2/native/splashscreen/>
  * TouchID <http://ionicframework.com/docs/v2/native/touchid/>

# Libraries

* [OpenPGP.js](https://github.com/openpgpjs/openpgpjs/): PGP for JavaScript
* [Valet](https://github.com/Square/Valet): iOS keychain and secure TouchID-storage

## Needed

* SSH transport / management of keys
* Git transport, storage, version control API
* File access and management (eg the password repo)
* Secure enclave / storage for keys/passphrases etc