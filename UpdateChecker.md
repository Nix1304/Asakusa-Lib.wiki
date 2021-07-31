## `UpdateInfo`

`homepage: String` Mod homepage

`modVersionRecommended: String` Last recommended mod version

`modVersionLatest: String` Latest mod version

`changelogRecommended: String` Change-log for last recommended mod version

`changelogLatest: String` Change-log for latest mod version 

## `UpdateChecker`

`checkForUpdates(url: String): UpdateInfo?`

Load and parse JSON to class. If `null`, JSON have wrong structure. 

