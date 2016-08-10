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

* Show a splash screen ([example](https://stackoverflow.com/questions/36033088/react-native-or-ios-iphone-app-webview-splash-image))
  * Hide the app content for privacy when outside app
* iOS Password manager extension (see [Third Party Password Manager extensions](https://stackoverflow.com/questions/38819916/how-to-make-a-compatible-password-extension) and [Firefox's implementation](https://github.com/mozilla/firefox-ios/commit/2878e16ccf3b3c4ea7ae329fb166e87f20504a7c#diff-a05cccb716cc13b8050a64b97b1caffcR91))
* Copy just specific fields (eg username, password etc)
* USB interface for transferring files (ala VLC, iBooks and other apps)

# Framework

* React Native <https://facebook.github.io/react-native/>
  * Clipboard <https://facebook.github.io/react-native/docs/clipboard.html>
  * Modal <https://facebook.github.io/react-native/docs/modal.html>
  * Files <https://github.com/johanneslumpe/react-native-fs>
  * Push/Local Notifications <https://facebook.github.io/react-native/docs/pushnotificationios.html>
  * Splashscreen <https://github.com/remobile/react-native-splashscreen>
  * Loading Spinner Overlays <https://github.com/niftylettuce/react-native-loading-spinner-overlay>
  * TouchID <https://github.com/naoufal/react-native-touch-id>

# Libraries

* [OpenPGP.js](https://github.com/openpgpjs/openpgpjs/): PGP for JavaScript
* [Valet](https://github.com/Square/Valet): iOS keychain and secure TouchID-storage

## Needed

In essence, we are implementing what the applications `git`, `scp`, `gpg` (and the
OS itself) give us in a Linux environment.

Cross-platform solutions (pure JavaScript) are preferred as this allows compatibility
across iOS, Android (and future platforms).  However, if native code is required (or
the only option), we can wrap other libraries.

### SCP (SSH)

Requirements:

 - [ ] SCP transport for files/directories
 - [ ] Identity management (eg public/private key store, passphrases for keys, username/password)
 - [ ] Known hosts (host key checking)

Options to be evaluated:

 - [mscdex/ssh2: SSH2 client and server modules written in pure JavaScript for node.js](https://github.com/mscdex/ssh2)

### Git

Requirements:

 - [ ] Git transport (git://, https://, ssh://)
 - [ ] Cloning / pulling / pushing
 - [ ] Identity management (see SCP, above)
 - [ ] Checkouts (change branch/tag/commit)
 - [ ] Commiting (for new/updated passwords)

Options to be evaluated:

 - [nodegit/nodegit](https://github.com/nodegit/nodegit)

It would be *fantastically* awesome if we could (somehow) incorporate the Git remote helper *git-remote-gcrypt* to be able to support (fully) encrypted remote repositories:

 - [spwhitton/git-remote-gcrypt: git-remote-gcrypt: A git remote helper for GPG-encrypted remotes](https://github.com/spwhitton/git-remote-gcrypt)

The above (code) consists entirely of (Bourne) Shell scripts so it may be fairly straightforward to port it to JavaScript.

### Filesystem

Requirements:

 - [ ] (Securely) store GPG files on device (from SCP/Git)

Optional: 

 - [ ] Ability to associate metadata with files (eg app config for a password)

Options:

TODO: Create this list

### Secure storage

Requirements:

 - [ ] Support iOS Secure Enclave for storing keys, passphrases, etc.

Options:

TODO: Create this list

Links:

 - [ios - How to use Secure Enclave without TouchID and Passcode? - Stack Overflow](http://stackoverflow.com/questions/34789388/how-to-use-secure-enclave-without-touchid-and-passcode)
 - [Native Modules (iOS) – React Native](http://facebook.github.io/react-native/docs/native-modules-ios.html)