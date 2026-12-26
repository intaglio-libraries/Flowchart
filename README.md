# Flowchart

A library of flowchart symbols for Intaglio, the vector drawing app for macOS. Symbol names appear in English, French or German, following your Mac's language settings.

## Symbols

| | | |
|---|---|---|
| Database | Decision | Document |
| Documents | Initialization | Input/Output |
| Manual Input | Manual Operation | Off-page Connector |
| On-page Connector | Predefined Process | Process |
| Terminal | | |

## Install

You need Intaglio 4. There is nothing to download first: Intaglio fetches each symbol when you use it, and keeps a copy so it also works offline.

1. Open a drawing in Intaglio and find the **Library** panel in the left sidebar.
2. Click the **+** button at the bottom of the panel and choose **Add Hosted Library…**
3. Paste this address and confirm:

   ```
   https://intaglio-libraries.github.io/Flowchart/
   ```

**Flowchart** now appears in the Library panel. Use the address above, not this repository's `.git` address, which Intaglio can't read.

## Use

- Double-click a symbol to place it, or drag it into your drawing.
- Type in the search field at the bottom of the panel to find a symbol by name.
- A placed symbol belongs to your drawing. You can edit it freely, and the drawing doesn't need the library to open.

## Update or remove

Control-click **Flowchart** in the Library panel:

- **Check for Updates** looks for a newer version, and **Update to Latest Version** switches to it. Symbols you've already placed don't change.
- **Remove from Library** takes the library out of Intaglio. Symbols you've already placed stay in your drawings.

## Contribute

To change the symbols, work on a copy of this repository. Keep it outside iCloud Drive, which can damage a git checkout.

1. Clone the repository:

   ```sh
   git clone https://github.com/intaglio-libraries/Flowchart.git
   ```

2. In Intaglio's Library panel, click **+**, choose **Add Folder…** and select the `Flowchart` folder.
3. Add or edit symbols in the panel. Your changes are saved in the folder.
4. Add any new names, with their translations, to `Localizable.xcstrings`. Xcode can edit this file.
5. Control-click the library's heading and choose **Update Hosting Index**. Do this last: the index records the exact contents of every file, so any later change to the library makes it out of date.
6. Commit everything, including `Index.json`, and open a pull request.

Every visible folder here except `Assets` appears in the library, so please don't add folders for anything else.

## License

This library is available under the [MIT License](LICENSE).

You can use the symbols in any drawing, including commercial work, without including the license or giving credit. The license notice is only needed if you redistribute the library itself or a substantial part of it.
