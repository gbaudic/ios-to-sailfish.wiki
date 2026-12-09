Welcome to the ios-to-sailfish wiki!

Appleseed is a SailfishOS application intended to ease migration from iOS to SailfishOS. I wrote it out of necessity. 

## Intended usage

  * Export your contacts on the device: from the Phone app, go to Contacts, press the Back < key at the top, then long press on the contacts directory. Choose Export, then pick a location for the .vcf export.
  * Create a backup (encrypted or not) using your application of choice (most likely, iTunes)
  * Copy the backup on a SD card or directly on the phone.
  * Install Appleseed
  * Open the app and point it to the backup folder
  * Select what you want to migrate/export (see the difference below). The in-app captions explain what to expect for each supported category. 
  * Wait for the magic to happen
  * Import the extracted data in the cases where Appleseed cannot do it autonomously (currently, Contacts, Podcasts)
  * Enjoy your new phone! You can also uninstall the app at this point.

### Difference between extractor and migrator

  * An _extractor_ gets some data out of your backup into a usable form: for example, podcast subscriptions are turned into an OPML file that you can then import to your favourite podcast app. Appleseed does not perform the import: you have to do it yourself.
  * A _migrator_ gets some data out of your backup and places it where it belongs: for example, your pictures end up in the gallery without further action on your side. 

### Supported data

| Data type | Migrator type | Manual action if any |
| --- | ---- | ---- |
| User documents | Migrator | |
| Podcasts | Extractor | Import OPML file in your podcast app | 
| Call history | Migrator | |
| SMS | Migrator | |
| MMS | Extractor | No current solution to import them |
| Recordings | Migrator | |
| Voicemail | Extractor | |
| Pictures and Videos | Migrator | |
| Fira loyalty cards | Extractor | Import JSON into Sailcards |

## Contributions

They are most welcome! Check CONTRIBUTING.md first.

  * Translate the app into your native language
  * Improve the documentation
  * A better logo
  * Open issues if there are bugs
  * Suggest new features
  * Even better: write new features or bugfixes! The app uses Python 3 and QML, with the SailfishOS-specific Silica UI.
