Thought this would be a good place to document the various API features I have found when writing this API to help others out. So without further adieu lets, begin.

## MyPlex (hosted on plex.tv) ##
* [[my.plexapp.com/users/sign_in.xml|myPlex Sign In]] - Sign into Plex; Get an Auth Token.
* [[plex.tv/api/resources|myPlex Resources]] - List Plex resources we can connect to.
* [[plex.tv/api/servers|myPlex Servers]] - List Severs (possibly deprecated now, use resources above)

## API Request Headers ##
Some APIs require more parameters than others. The Plex Web Client tends to always send all of the headers below. Thus, I found providing all of the following has also given me good results.

* **X-Plex-Token** - USUALLY REQUIRED; Auth token from sign_in link above.
* **X-Plex-Platform** - Platform name, eg iOS, MacOSX, Android, LG, etc.
* **X-Plex-Platform-Version** - OS version, eg 4.3.1, 10.6.7, 3.2.
* **X-Plex-Provides** - One or more of {player,controller,server}.
* **X-Plex-Product** - Plex app name, eg Laika, Plex Media Server, Media Link.
* **X-Plex-Version** - Plex app version number (any string?).
* **X-Plex-Device** - Device name and model number, eg iPhone3, Motorola XOOM.
* **X-Plex-Client-Identifier** - UUID, SN, or other number unique per device.

## Plex Media Server ##
* [[/]] - API Root, show details of the server, who is logged in, etc.
* [[/myplex/account]] - Display myPlex account details.
* [[/status/sessions]] - List currently playing items.
* [[/clients]] - List connected clients.
* [[/search]] - Search for a title in all libraries.
* [[/library]] - Root library API, not much going on here.
* [[/library/all]] - List items in all library sections.
* [[/library/onDeck]] - List on deck items in all library sections.
* [[/library/recentlyAdded]] - List recently added items in all library sections.
* [[/library/sections]] - List all library sections (note the section keys).
* [[/library/sections/all/refresh]] - Refresh all library items.
* [[/library/clean/bundles]] - Clean library bundles (maintenance task).
* [[/library/optimize]] - Optimize library items (maintenance task).

## Library Sections ##
* [[/library/sections/&lt;key&gt;/all]] - List items in a section.
* [[/library/sections/&lt;key&gt;/newest]] - List newest items in a section.
* [[/library/sections/&lt;key&gt;/onDeck]] - List on deck items in a section.
* [[/library/sections/&lt;key&gt;/recentlyAdded]] - List recently added items in a section.
* [[/library/sections/&lt;key&gt;/recentlyViewed]] - List recently viewed items in a section.
* [[/library/sections/&lt;key&gt;/unwatched]] - List unwatched items in a section.
* [[/library/sections/&lt;key&gt;/contentRating]] - List items by content rating.
* [[/library/sections/&lt;key&gt;/firstCharacter]] - List items by first character.
* [[/library/sections/&lt;key&gt;/genre]] - List items by genre.
* [[/library/sections/&lt;key&gt;/year]] - List items by year.
* [[/library/sections/&lt;key&gt;/analyze]] - Analyze library section.
* [[/library/sections/&lt;key&gt;/emptyTrash]] - Empty Trash.
* [[/library/sections/&lt;key&gt;/refresh]] - Refresh items in section.

#### Movie Section ####
* [[/library/sections/&lt;key&gt;/actor]] - List items by actor.
* [[/library/sections/&lt;key&gt;/country]] - List items by country.
* [[/library/sections/&lt;key&gt;/decade]] - List items by decade.
* [[/library/sections/&lt;key&gt;/director]] - List items by director.
* [[/library/sections/&lt;key&gt;/rating]] - List items by rating.
* [[/library/sections/&lt;key&gt;/resolution]] - List items by resolution.

#### Show Section ####
* [[/library/sections/&lt;key&gt;/recentlyViewedShows]] - List recently viewed shows.

## Videos ##
* [[/&lt;key&gt;/analyze]] - Analyze a video.
* [[/video/:/transcode/universal/start]] - Start streaming video.
* [[/:/scrobble]] - Mark video watched.
* [[/:/unscrobble]] - Mark video unwatched.

#### Show & Season ####
* [[/library/metadata/&lt;ratingKey&gt;/children]] - List children.
* [[/library/metadata/&lt;ratingKey&gt;/allLeaves]] - List all episodes.
* [[/library/metadata/&lt;ratingKey&gt;/refresh]] - Refresh library.

## Plex Client (via Plex Media Server) ##
#### Navigation ####
* [[/system/players/navigation/moveUp/&lt;path&gt;]] - Nav Up
* [[/system/players/navigation/moveDown/&lt;path&gt;]] - Nav Down
* [[/system/players/navigation/moveLeft/&lt;path&gt;]] - Nav Left
* [[/system/players/navigation/moveRight/&lt;path&gt;]] - Nav Right
* [[/system/players/navigation/pageUp/&lt;path&gt;]] - Page Up
* [[/system/players/navigation/pageDown/&lt;path&gt;]] - Page Down
* [[/system/players/navigation/nextLetter/&lt;path&gt;]] - Next Letter
* [[/system/players/navigation/previousLetter/&lt;path&gt;]] - Prev Letter
* [[/system/players/navigation/select/&lt;path&gt;]] - Select
* [[/system/players/navigation/back/&lt;path&gt;]] - Back
* [[/system/players/navigation/contextMenu/&lt;path&gt;]] - Context Menu
* [[/system/players/navigation/toggleOSD/&lt;path&gt;]] - Toggle OSD

#### Playback ####
* [[/system/players/playback/play/&lt;path&gt;]] - Play
* [[/system/players/playback/pause/&lt;path&gt;]] - Pause
* [[/system/players/playback/stop/&lt;path&gt;]] - Stop
* [[/system/players/playback/stepForward/&lt;path&gt;]] - Step Forward
* [[/system/players/playback/bigStepForward/&lt;path&gt;]] - Big Step Forward
* [[/system/players/playback/stepBack/&lt;path&gt;]] - Step Back
* [[/system/players/playback/bigStepBack/&lt;path&gt;]] - Big Step Back
* [[/system/players/playback/skipNext/&lt;path&gt;]] - Skip Next
* [[/system/players/playback/skipPrevious/&lt;path&gt;]] - Skip Prev
* [[/system/players/playback/playMedia/&lt;path&gt;]] - Play Media
* [[/system/players/timeline/poll]] - ???