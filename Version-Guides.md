# Rules:

*"Rules" define the quality requirements of your versions. The rules can be either formulated as a requirement or as a preference. The first rule has the highest priority, the last one the lowest.*

## Basics
*Text based rule values are interpreted as regex definitions, are case-insensitive and use official regex syntax. check out regexr.com to try out your regex definitions, or visit our discord server to see how other people use versions.*

### Regex Basics:
*small list of typical special characters*
```
.     - matches any character
*     - matches zero or more of the preceding character
+     - matches one or more of the preceding character
?     - matches zero or one of the preceding character 
|     - matches either the preceding or the following characters
()    - creates a group 
[0-9] - matches any number
\     - escapes a special character so it's interpreted as text
```
Here are some examples to help you understand the different special characters:

```
(2160)(.*)(HDR)       - matches "2160", followed by "anything", followed by "HDR"
(EXTENDED|REMASTERED) - matches either "EXTENDED" or "REMASTERED"
(H?D?.?CAM)           - matches "HD-CAM", "HDCAM", "HD.CAM", "CAM", ...
(S[0-9]+E[0-9]+)      - matches "S", followed by "one or more numbers", followed by "E", followed by "one or more numbers"
```

### Regex Advanced:

Here are some more advanced examples of regex definitions:

```
(?=.*BLURAY)(?=.*HDR).*   - matches BLURAY and HDR, no matter the order in which they appear e.g. "HDR.BLURAY" and "BLURAY.HDR"
([hx].?265|hevc)(?!.*mkv) - matches "x265","x-265","h265","hevc",... but not if it's followed by "mkv"
```

# Triggers:

*"Triggers" define when plex_debrid should look for a version. You can add triggers that limit a version to a specific media type, or to specific movies/shows. You can define how many times plex_debrid should attempt to download a version and how many attempts should be made with other versions, before a version is attempted to be downloaded. Other triggers can limit a version to a specific genre or can limit a version to a specific user that requested the movie/show.*

## Special triggers:
*some triggers can adjust the scripts behaviour before and during the scraping of releases.*

### scraper sources:
*The "scraper sources" trigger will let you define which of your active scraper sources should be used for this version.*
You can define multiple scraper source triggers to scrape your source selections sequentially.
Example: You only want to scrape Jackett and 1337x, if rarbg didn't return any release:
```
B) scraper source  requirement  :  include  rarbg
C) scraper source  requirement  :  include  (jackett|1337x)
```
### scraping adjustment:
*The "scraping adjustment" trigger will let you define multiple adjustments to the way plex_debrid scrapes your media. The current options are "add text before title" and "add text after title". This lets you scrape for specific uploaders for example.*