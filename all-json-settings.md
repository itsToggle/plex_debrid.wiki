(outdated)

## Content Services
This settings is just to create a pretty sub-menu for plex and trakt to bundle all plex and trakt related settings together in one place.

	"Content Services": [
		"Plex", 					#(default)
		"Trakt" 					#(default)
	]
## Plex Settings
### Plex users
	"Plex users": [
		[
			"plex_admin_user",
			"plex_admin_user_token" 
		],
		[
			"plex_home_user",
			"plex_home_user_token"
		],
		[
			...
		],
	]
### Plex server settings
	"Plex server address": "http://localhost:32400",
	"Plex \"movies\" library": "1",
	"Plex \"shows\" library": "2",
	"Plex library check": [['1'],['2'],['...']],		#(List of library sections to check for existing content before download. Default: [] will check entire library)
## Trakt Settings
### Trakt users
	"Trakt users": [
		[
			"trakt_user",
			"trakt_user_token" 			#(this is created by oauth authentification, use the UI)
		],
		[
			"other_trakt_user",
			"other_trakt_user_token" 		#(this is created by oauth authentification, use the UI)
		],
		[
			...
		],
	]
### Trakt synchronization
	"Trakt-to-Plex synchronization": "false" 		#(can be 'true' or 'false')
## Scraper Settings
### Sources Setting
This setting represents all actively used scraper sources. This shows all possible values:

	"Sources": [
		"1337x", 					#(default, legacy scraper)
		"rarbg", 					#(default, legacy scraper)
		"jackett" 					#(can be manually added)
	],
### individual sources settings
	"Rarbg API Key": "r05xvbq6ul", 				#(default, is updated automatically)
	"Jackett Base URL": "http://127.0.0.1:9117",
	"Jackett API Key": "",
	"Jackett Indexers": [['1337x'],['...'],],		#(List of Jackett indexer names, check official jackett documentation, by default: [])
	"Jackett Categories": [['2000'],['...'],],		#(List of Jackett indexer categories, check official jackett documentation, by default: [])
	"Jackett Filters": [['test:passed'],['...'],],		#(List of Jackett indexer filters, check official jackett documentation, by default: [])
### Release Sorting
See the README.md file for a more indepth description of this setting.

	"Release sorting": [
		[
			"(...)",
			"title",
			"text",
			"1"
		],
		[
			...
		],
	]
## Debrid Service Settings
### Debrid Services
This setting represents all actively used debrid services. This shows all possible values:

	"Debrid Services": [
		"Real Debrid",	
		"All Debrid",	
		"Premiumize",	
		"Debrid Link"	
	],
### Settings for individual services
	"Real Debrid API Key": "",
	"All Debrid API Key": "",
	"Premiumize API Key": "",
	"Debrid Link API Key": "",
## UI related Settings
	"Show Menu on Startup": "true", 			#(can be 'true' or 'false')
	"Debug printing": "false",				#(can be 'true' or 'false')
## Developer stuff
	"version": [
		"1.0",						#(update version, this is checked to determine if an update is necessary)
		"some release notes",				#(just some update notes or an appology letter for the horrible coding)
		[
			"some setting"				#(a list of settings that will be replaced by the scripts default values)
		]
	]
