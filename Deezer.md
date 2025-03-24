# Introduction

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