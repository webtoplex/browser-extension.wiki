# NOTES

- **Bolded items** are deemed the most significant, such as added sites and new features
- This channel is used for finalized versions of the extension

# CHANGELOG (Oldest to Newest)

### v1.0 / [SpaceK33z@c06a80b](/SpaceK33z/web-to-plex/commit/c06a80bec1fbdcb8047a6b2be785542d2d671cb5)

- **Initial release**

### v1.5 / [SpaceK33z@0734271](/SpaceK33z/web-to-plex/commit/07342710bfd011d7553813088d2d93f8d8891e91)

- Changed code layout to support multiple movie providers
- **Added support for IMDb**

### v1.6 / [SpaceK33z@eb23779](/SpaceK33z/web-to-plex/commit/eb2377994fd7afc2f9e3782f263d174276c2d8ad)

- **Renamed extension from `Movieo to Plex` to `Web to Plex`**
- Minimized memory usage: used event pages instead of background pages
- Began Firefox support

### v2.0 / [SpaceK33z@3091b8e](/SpaceK33z/web-to-plex/commit/3091b8e585424ea7c4711f9df1bce43eb66ad4a5)

- **Added support for Trakt**
- **Added TV Series support**
- Simplified configuration options for Plex

### v2.1 / [SpaceK33z@390db5a](/SpaceK33z/web-to-plex/commit/390db5a1aca08418d37ce6b130585d60fcaf6080)

- **Added full Firefox support**

### v2.2 / [SpaceK33z@644ddb2](/SpaceK33z/web-to-plex/commit/644ddb264f38cc275b77dbee6de4eb8b1dbca837)

- Fixed potential issue with special characters in film titles
- Tidied up the content script

### v2.3 / [SpaceK33z@3230fc2](/SpaceK33z/web-to-plex/commit/3230fc2a574a40364d31f55a360d4a303b3b3bf8)

- **Added support for IMDb lists**
- Minimized Plex requests by using more efficient search methods
- Removed bug that would require saving the options in order to search new libraries
- Fixed compatibility with Firefox 52+

### v2.4 / [SpaceK33z@a153636](/SpaceK33z/web-to-plex/commit/a15363697fb99918a85b3b3dcb0fb802f513671d)

- Fixed options page bug that wouldn't save the options for local Plex servers
- Added more specific error messages to the options page

### v2.5 / [SpaceK33z@13f98c0](/SpaceK33z/web-to-plex/commit/13f98c04a03777464d0a4022ca517a549b706988)

- Fixed a bug that wouldn't open a URL due to Plex Web 3.0 (not to be confused with `Web to Plex v3.0`)

### v3.0 / [SpaceK33z@56edbed](/SpaceK33z/web-to-plex/commit/56edbedb9ca877daf06bc87038134d2c67ef2e36)

- **Added support for Radarr**
- Fixed bug that selected the incorrect Plex server after saving the options
- Improved the option page's styling
- Prevented adding multiple Web to Plex buttons on the same page
- Improved searching on Plex (collab w/@chmez)

### v3.2 / [SpaceK33z@e1ae920](/SpaceK33z/web-to-plex/commit/e1ae9203daf26bb4d2470d7845c81188b46965af)

- **Added support for Letterboxd** (collab w/@mofman)
- Fixed option page's "test" button
- Fixed Plex search on insecure servers

### v3.3 / [SpaceK33z@226d8e6](/SpaceK33z/web-to-plex/commit/226d8e604d6eaeb4e6e00e60e008065a9ded4ac5)

- **Fixed connection issues by mimicking Plex Web requests**
  - Queries your local address, then your remote address and accepts the first response
- Improved media matching
  - No longer searches "Other Videos" on your Plex server

### v3.4 / [SpaceK33z@baa9497](/SpaceK33z/web-to-plex/commit/baa9497c36d756640d8966d89cb8e37b006b9d26)

- **Added the "Login with Plex" feature on the options page**
- Improved the options page's styling
- Added dropdown support to select the correct folder (Radarr)
- Fixed edge case that caused the button to not appear on Trakt
- Fixed bug that caused the button to not appear on Trakt (TV Series)

### v4.0 / [SpaceK33z@35e26b0](/SpaceK33z/web-to-plex/commit/35e26b071792b8dd619cbce50b686dc1ae9557e4)

- **Added the "Save File" dialog**
- **Created the Web to Plex logos**
- Restructured the file layout of the extension
- **Restructured the code layout of the extension**
- Created a Plex-like UI/UX (user interface/user experience)
  - changed option page's layout
  - added popup (click the browser badge)
  - changed the button's layout
- **Added (optional) API support for finding media items: The Movie DB (TMDb), and The TV DB (TVDb)**
- **Added support for:**
  - Hulu
  - iTunes
  - Amazon
  - Vudu
  - Verizon
  - Fandango
  - VRV
  - Metacritic
  - GoStream
  - Couchpotato (different from the NZB manager)
  - Rottentomatoes
  - ShowRSS (button not meant to show)
  - Netflix
  - Google Play Store
  - Google
  - YouTube
  - Flickmetrix (Cinesift)
  - JustWatch
  - MovieMeter
  - Allocine
  - Web to Plex
  - Indomovie
  - Kitsu
  - Redbox
  - Plex (Plex.tv)
- Utilized the scoring feature from TVDb
- Added CORS for API searching
- Added badge support
- Added the context menu feature
- **Added the "re-search" feature (attempts a second search)**
- **Added the "extra APIs" feature**
- **Began caching found media data**
- **Added the "Plex URL" feature**
- **Added the "use loose" feature** (pattern matching the title)
- **Changed all unique button locations to a static, floating location**
- **Added the plugin feature**
- Made errors more descriptive
- **Made managers searchable:**
  - Radarr
  - Sonarr
  - Ombi
  - Medusa
- **Added support for Sonarr** (see [#14](/SpaceK33z/web-to-plex/issues/14))
- **Added support for Watcher 3** (see [#24](/SpaceK33z/web-to-plex/issues/24))
- **Added Ombi support** (see [#16](/SpaceK33z/web-to-plex/issues/16))
- **Added Medusa support** (see [#14](/SpaceK33z/web-to-plex/issues/14))
- **Added Sick Beard support** (see [#14](/SpaceK33z/SpaceK33z/web-to-plex/issues/14))
- **Added better support for lists** (see [#62](/SpaceK33z/web-to-plex/issues/62))
- **Added proxy settings** (see [#64](/SpaceK33z/web-to-plex/issues/64))
- Added the option of enabling/disabling individual managers
- **Changed code layout to be cloud-based**
