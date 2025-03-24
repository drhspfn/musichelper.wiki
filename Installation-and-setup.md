# Installation 
Install via `pip`:
`pip install musichelper --upgrade`

# Setup

## Basic example
```python
import asyncio
from musichelper import MusicHelper, DeezerConfig, YouTubeConfig, Parameters

helper = MusicHelper(Parameters(
    deezer=DeezerConfig(
        arl=DEEZER_ARL
    ),
    yt_config=YouTubeConfig(
        client_id="991562302435-k4n7qllq10dis2623l91912n96jk5rrt.apps.googleusercontent.com",
        client_secret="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"
    ),
    debug=False,
    silence=False
))

async def main():
    ...

asyncio.run(main())
```

Instructions for obtaining a [Deezer ARL](https://github.com/drhspfn/musichelper/wiki/Deezer#how-to-get-an-arl)

p.s: Initialization is possible both inside and outside of an asynchronous context, but with asynchronous initialization there will be a ~1 second block for Deezer initialization (todo:)



## Logging
Library initializes the logger as `musichelper`, which in turn has subloggers for services, viz:
|name|description|
|-|-|
|musichelper.deezer|Deezer service|
|musichelper.youtube|YouTube service|
|musichelper.ytm|YouTube Music service|
:TODO:

All subloggers are included in the basic `musichelper`

```python
import logging

user_logger = logging.getLogger('user_application')
user_logger.setLevel(logging.DEBUG)

console_handler = logging.StreamHandler()
console_handler.setLevel(logging.DEBUG)
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
console_handler.setFormatter(formatter)
user_logger.addHandler(console_handler)


musichelper_logger = logging.getLogger("musichelper")
musichelper_logger.addHandler(console_handler)
```
