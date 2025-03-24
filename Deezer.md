# Introduction

# How to get an ARL?
To authenticate with Deezer, you need to obtain the ARL token from your browser's cookies. Follow the instructions for your preferred browser:

## Google Chrome
1. Open [Deezer.com](https://www.deezer.com/) and log in to your account.
2. Press F12 or Ctrl + Shift + I to open the Developer Tools.
3. Navigate to the Application tab.
4. In the left sidebar, expand Storage → Cookies and select https://www.deezer.com.
5. Find the ARL cookie in the list and copy its value.

## Mozilla Firefox
1. Open [Deezer.com](https://www.deezer.com/) and log in.
2. Press F12 or Ctrl + Shift + I to open the Developer Tools.
3. Go to the Storage tab.
4. Expand Cookies and select https://www.deezer.com.
5. Locate the ARL cookie and copy its value.

## Opera
1. Open [Deezer.com](https://www.deezer.com/) and log in.
2. Press F12 or Ctrl + Shift + I to open the Developer Tools.
3. Go to the Application tab.
4. Expand Storage → Cookies and select https://www.deezer.com.
5. Find the ARL cookie in the list and copy its value.

# Methods
## search_tracks
Searches tracks on a given query.

### Arguments
|name|type|description|
|-|-|-|
|type|str|The keyword to search for.|
|limit|int|The maximum number of results to return. `Default is 30`|
|index|int|The offset for the search results. `Default is 0`|

### Returns
`List[DeezerShortTrack]`


## get_track
Gets the track info using the Deezer API.
### Arguments
|name|type|description|
|-|-|-|
|track_id|str|The unique identifier of the track.|
|with_cover|bool|If True, the function will fetch the album cover. `Default is True`|


### Returns
`Tuple[DeezerTrackMetadata, DeezerTrackTags]`


## get_track_tags
Gets the possible ID3 tags of the track.


### Arguments
|name|type|description|
|-|-|-|
|track|DeezerTrackMetadata|The unique identifier of the track.|
|separator|str|Separator to separate multiple artists. `Default is ", "`|
|with_cover|bool|If True, the function will fetch the album cover. `Default is True`|


### Returns
`DeezerTrackTags`


## download_track
### Arguments
|name|type|description|
|-|-|-|
|track|Union[DeezerTrackMetadata, DeezerShortTrack, int]|-|
|filename|Optional[str]|-|
|destination|Optional[str]|-|
|with_tags|bool|-|


### Returns
`Union[str, io.BytesIO]`

# Examples

# Types