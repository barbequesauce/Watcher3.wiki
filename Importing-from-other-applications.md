Watcher has the ability to import your library from external applications. While Watcher offers the ability to import a directory of files, it is often quicker to import from another application.

To start an import, click on the `Import Existing Library` button at the bottom of your `Status` page.

## Kodi
Importing has been tested on Kodi 17 Krypton. Older versions may be compatible but are untested.

No preparation is necessary for a Kodi import. Simply enter your Kodi server information and follow the on-screen instructions.

Note that Kodi does not provide file sizes. Therefore, imitation search results for imported items will show a size of 0.

## Plex
Importing a library via Plex is possible with the [ExportTools](https://github.com/ukdtom/ExportTools.bundle) channel.
Install ExportTools according to the ExportTools [Wiki](https://github.com/ukdtom/ExportTools.bundle/wiki). Set the `Output Format` to `CSV` and the `Movie Export Level` to `Level 5`. Save the configuration and export a CSV of your movie library.

In Watcher, upload this `.CSV` file and follow the on-screen instructions. Multiple libraries may be imported -- duplicate movies will be ignored.