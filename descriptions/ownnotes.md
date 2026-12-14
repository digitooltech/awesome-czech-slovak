OwnNotes connects the notes in Nextcloud Notes with an application on your device. It has a formatted Markdown editor, checklists, templates, attachments, categories and favourites. Notes can be edited offline and are synchronized later, and several accounts can be signed in at once. Synchronization needs an account on a Nextcloud server with the Notes app.

## How it treats your notes

- On the server each note is a plain Markdown file and each category is a folder, so the Notes web interface or any other editor can open them.
- If the same note changed elsewhere, nothing is overwritten. The app shows both versions, or merges them line by line and asks you to confirm the result.
- Notes from Google Keep can be imported from a Google Takeout archive, including attachments.
- On Android and iOS there are home screen widgets and a lock with a fingerprint or face.
- The content of notes travels only between the device and your server.

The local database on the device is not encrypted. The ZIP export contains the texts by category, but not the attachments.

## Where it runs

Desktop releases are public for Windows 10 and 11 on x64, macOS 12 and later on Intel and Apple silicon, and Linux x86_64. The Android version is in closed testing and the iOS version in TestFlight. The project is free under the MIT licence. The interface is in English, Czech and German.

Packages are in the [GitHub releases](https://github.com/nks-hub/ownnotes/releases), and the features are described at [ownnotes.nks-hub.cz](https://ownnotes.nks-hub.cz/).
