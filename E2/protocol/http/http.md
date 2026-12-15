# Important notes

- This documentation is based on the latest firmware.
- Refer to the [API](api.js) for the latest commands.
- Explore the [Demo App](https://github.com/bang-imvt/ZCamGuiOpen/) built with this API.
- Press `Ctrl + Shift + I` in your browser to inspect the API calls used by `/www/index.html`.

## Content
Most of the HTTP API use the GET, the response is in JSON format.

[Get camera information](#Get-camera-information)

[Session](#Session)

[Set Data/Time](#Date/Time)

[System control](#System-control)

[Working mode](#Working-mode)

[Video record control](#Video-record-control)

[Network setting](#Network-setting)

[Network streaming](#Network-streaming)

[Camera settings](#Camera-settings)

[Focus & Zoom control](#Focus--Zoom-control)

[Magnify the preview](#Magnify-the-preview)

[Pan Tilt control](#Pan-Tilt-control)

[Card management](#Card-management)

[File management](#File-management)

[WebSockets](#WebSockets)

[Firmware Upgrade](#Firmware-Upgrade)

[Advanced Image Settings](#advanced-image-settings)

## Get camera information
You can use this endpoint as 'ping' to see if the camera is avaliable.

```HTTP
GET /info
```

```javascript
{
    "model": "...",   // model of camera
    "sw": "1.0.0", // fw version
    "mac": "4e:4:b8:2d:78:db", // mac address
    "eth_ip": "192.168.9.81",  // ethernet ip address
    "sn": "329A0010009"// camera serial number
    //...
}
```
## Session

Most commands under `/ctrl/*` require session ownership.

Check session status (an HTTP `409` status code indicates that acquiring the session failed):
```HTTP
GET /ctrl/session
```

Quit the session (you should release the session before exiting your control application):
```HTTP
GET /ctrl/session?action=quit
```

## Date/Time
```HTTP
GET /datetime?date=YYYY-MM-DD&time=hh:mm:ss
```

## NTP time
```HTTP
GET /ctrl/sntp?action=start&ip_addr=192.aa.bb.cc&port=123
GET /ctrl/sntp?action=stop
```

## System control
```HTTP
GET /ctrl/shutdown
GET /ctrl/reboot
```

## Working mode
Basically, the camera works in two major modes: video record and playback.

### Query the working mode
```HTTP
GET /ctrl/mode?action=query
```
```javascript
{
    "code": 0,
    "desc": "",
    "msg": "rec",   // rec, rec_ing, rec_paused 
                    // cap
                    // pb, pb_ing, pb_paused     
                    // cap_tl_idle, cap_tl_ing
                    // cap_burst
                    // cap_snap_idle, cap_snap_ing
                    // rec_tl_idle, rec_tl_ing
                    // unknown
}
```

| msg       | description                       |
| :---      |    :----                          |
| rec       | video record                      |
| rec_tl    | video timelapse record            |
| pb        | playback mode                     |
| cap       | still capture        |
| cap_burst | burst still capture  |
| standby   | standby                           |

*_ing means it's recording or playbacking video


### Change the working mode
Switch to video record mode
```HTTP
GET /ctrl/mode?action=to_rec
```
Switch to playback mode
```HTTP
GET /ctrl/mode?action=to_pb
```

Switch to standby
```HTTP
GET /ctrl/mode?action=to_standby
```

Exit standby
```HTTP
GET /ctrl/mode?action=exit_standby
```

## Video record control
It will start video record/video timelapse record
```HTTP
GET /ctrl/rec?action=start
```

It will stop video record/video timelapse record
```HTTP
GET /ctrl/rec?action=stop
```

Query the maximun recording time, in minutes.
```HTTP
GET /ctrl/rec?action=remain
```

## Camera settings
You can control most camera settings via HTTP, just as in the camera's GUI.

Camera settings use three data types:

| Type | Description |
| :--- | :--- |
| `choice` | One of the values from the option list |
| `range` | Numeric value between `min` and `max` with a given `step` |
| `string` | Text value |

Each setting is identified by a `key`. Before modifying a setting, query it first to check its data type and whether it is read-only.

### Get
Use the following endpoint to query a setting:
```HTTP
GET /ctrl/get?k={key}
```

Common response format:
```javascript
{
    "code": 0,      // 0: key is supported; -1: key is not supported
    "desc": "...",
    "key": "...",   // requested key
    "type": 1,      // 1: choice; 2: range; 3: string
    "ro": 0,        // 1: read-only (cannot be modified); 0: writable
    "value": "..."  // current value
    // ...
}
```

The response body varies depending on the setting type:

#### Choice
Example using `iso`:
```javascript
{
    "code": 0,
    "desc": "...",
    "key": "iso",                   // key
    "type": 1,                      // choice type
    "ro": 0,
    "value": "400",                 // current value
    "opts": ["400", "800", "1600"]  // valid choices
}
```

#### Range
Example using `contrast`:
```javascript
{
    "code": 0,
    "desc": "...",
    "key": "contrast",  // key
    "type": 2,          // range type
    "ro": 0,
    "value": 52,        // current value
    "min": 0,           // minimum value
    "max": 100,         // maximum value
    "step": 1           // step size
}
```

#### String
Example using `sn`:
```javascript
{
    "code": 0,
    "desc": "string",
    "key": "sn",
    "type": 3,              // string type
    "ro": 1,
    "value": "329A0010009"  // current value
}
```

### Set
Use the following endpoint to update a setting:
```HTTP
GET /ctrl/set?{key}={value}
```

Response:
```javascript
{
    "code": 0, // 0: OK
    "desc": "",
    "msg": ""
}
```

### Supported keys
Refer to the [reference code](api.js).

## Network setting
Refer to the [Api.network](api.js).

## Network streaming
Two streams are available for network streaming:

- **App Stream 1** (`app_stream1`): The default network stream when in-camera file recording is required.
- **App Stream 2** (`app_stream2`): Enable this stream when you need dual streaming.

> **Note:** The `/ctrl/send_stream` endpoint is deprecated. Please use the endpoints below instead.

```HTTP
GET /ctrl/stream_setting?index=app_stream2&venc=h265&bitwidth=8
```

### Streaming services

- **RTSP**
  ```
  rtsp://{ip}/live_stream
  rtsp://{ip}/live_stream2
  rtsp://{ip}/multicast_stream
  rtsp://{ip}/multicast_stream2
  rtsp://{ip}/sub_stream
  ```
- **SRT**

  Both caller and listener modes are supported. Set the `r` parameter to `stream1` or `stream2` in the SRT URL.

- **SSP**

  Pulls App Stream 1 by default. See [libssp](https://github.com/imaginevision/libssp) for more information.

- **RTMP**

  Supported. Check [Api.streaming.rtmp](api.js) for configuration details.

### Advanced settings

#### Query stream settings
```HTTP
GET /ctrl/stream_setting?action=query&index=app_stream1
GET /ctrl/stream_setting?action=query&index=app_stream2
```

| Parameter | Description |
| :--- | :--- |
| `index` | Stream index (`app_stream1` / `app_stream2`) |
| `width` | Video width (in pixels) |
| `height` | Video height (in pixels) |
| `bitrate` | Encoder bitrate (bps) |
| `split` | Split duration (in seconds) |
| `fps` | Stream frame rate (fps) |
| `encoderType` | Video encoder (`venc` when setting) |
| `bitwidth` | Bit depth for H.265 (`8` or `10`) |
| `gop_n` | GOP size |

As mentioned above, App Stream 1 is used for network streaming by default. You can modify its settings using the endpoints below. The App Stream 2 is for high resolution and high framerate use case.

#### Change resolution
```HTTP
GET /ctrl/stream_setting?index=app_stream1&width=1280&height=720
```

> **Note:**
> - `width` and `height` must be 2-pixel aligned (even numbers).
> - Maintain the proper aspect ratio.
> - Stop streaming before changing the resolution.

#### Change encoder
```HTTP
GET /ctrl/stream_setting?index=app_stream1&venc=h264&bitwidth=8
```

#### Change H.265 bit depth
```HTTP
GET /ctrl/stream_setting?index=app_stream1&venc=h265&bitwidth=8
GET /ctrl/stream_setting?index=app_stream1&venc=h265&bitwidth=10
```

#### Change bitrate on the fly
```HTTP
GET /ctrl/stream_setting?index=app_stream1&bitrate=2000000
```

### Streaming 4KP30 / 1080P30 / 720P30
1. Configure the project resolution and frame rate:
   ```HTTP
   GET /ctrl/set?resolution=4K
   GET /ctrl/set?project_fps=30
   GET /ctrl/set?movvfr=Off
   ```
2. Configure the stream settings:
   - **3840x2160, 40 Mbps**
     ```HTTP
     GET /ctrl/stream_setting?index=app_stream1&width=3840&height=2160&bitrate=40000000
     ```
   - **1920x1080, 10 Mbps**
     ```HTTP
     GET /ctrl/stream_setting?index=app_stream1&width=1920&height=1080&bitrate=10000000
     ```
   - **1280x720, 2 Mbps**
     ```HTTP
     GET /ctrl/stream_setting?index=app_stream1&width=1280&height=720&bitrate=2000000
     ```
3. Start pulling the stream

### Streaming 4KP60
1. Configure the project resolution and frame rate:
   ```HTTP
   GET /ctrl/set?resolution=4K
   GET /ctrl/set?project_fps=60
   GET /ctrl/set?movvfr=Off
   ```
2. Configure the stream parameters:
   ```HTTP
   GET /ctrl/stream_setting?index=app_stream1&width=3840&height=2160&fps=60
   ```
3. Start pulling the stream

### Streaming 4KP120
1. Configure the project resolution and frame rate:
   ```HTTP
   GET /ctrl/set?resolution=4K
   GET /ctrl/set?project_fps=60
   GET /ctrl/set?movvfr=120
   ```
2. Configure App Stream 2
   ```HTTP
   GET /ctrl/stream_setting?index=app_stream2&width=3840&height=2160&fps=120
   ```
3. Start pulling the stream.

### Dual Streaming
1. Configure the project resolution and frame rate:
   ```HTTP
   GET /ctrl/set?resolution=4K
   GET /ctrl/set?project_fps=60
   GET /ctrl/set?movvfr=Off
   ```
2. Configure App Stream 2
   ```HTTP
   GET /ctrl/stream_setting?index=app_stream2&width=3840&height=2160&fps=60
   ```
3. Configure App Stream 1
   ```HTTP
   GET /ctrl/stream_setting?index=app_stream2&width=1280&height=720&fps=30
   ```
3. Start pulling the stream.

## Focus & Zoom control
### Auto Focus
Triger Auto Focus
```HTTP
GET /ctrl/af
```

Update the ROI of AF
```HTTP
GET /ctrl/af?action=update_roi&x=0&y=0&w=100&h=100
```
The [x,y,w,h] is normalized value scaled on 1000. 

For example, if the resolution is 3840x2160, then

ROI.X = (0/1000) * 3840 = 0

ROI.Y = (0/1000) * 2160 = 0

ROI.W = (100/1000) * 3840 = 384

ROI.H = (100/1000) *  = 216

You can update the center of the ROI in a simpler way
```HTTP
GET /ctrl/af?action=update_roi_center&x=500&y=500
```

Query the ROI of AF
```HTTP
GET /ctrl/af?action=query
```

### Manual Focus
When we set the focus method to manula focus. You can control the focus far/near.
```HTTP
GET /ctrl/set?mf_drive=1
GET /ctrl/set?mf_drive=2
GET /ctrl/set?mf_drive=3
GET /ctrl/set?mf_drive=-3
GET /ctrl/set?mf_drive=-2
GET /ctrl/set?mf_drive=-1
```

You can set the focus plane to a specific value.
```HTTP
GET /ctrl/set?lens_focus_pos=x
```

*Note: To control the focus manually with HTTP, the lens must be in the AF mode.*

```HTTP
GET /ctrl/set?focus=AF
```

### Zoom
#### Wide/Tele zoom
Zoom in
```HTTP
GET /ctrl/set?lens_zoom=in
```

Zoom out
```HTTP
GET /ctrl/set?lens_zoom=out
```

Stop zoom
```HTTP
GET /ctrl/set?lens_zoom=stop
```

#### Zoom to a posiiton
```HTTP
GET /ctrl/set?lens_zoom_pos=0
```


## Magnify the preview
If the camera is not recording (stream 0 is not running). You can magnify the preview data.

```HTTP
GET /ctrl/mag?action=enable
GET /ctrl/mag?action=disable
GET /ctrl/mag?action=query
```

## Pan Tilt control
Refer to  [Api.pt](api.js).

## Card management

Check if the card is present.
```HTTP
GET /ctrl/card?action=present
```

Format the storage card, the camera will determine the filesystem format base on card capacity.
```HTTP
GET /ctrl/card?action=format
```

Format the card to fat32/exfat
```HTTP
GET /ctrl/card?action=fat32
GET /ctrl/card?action=exfat
```

Query the space
```HTTP
GET /ctrl/card?action=query_free
GET /ctrl/card?action=query_total
```

## File management
The layout of the folder is based on DCF rule, but we change the naming rule.

To get files from the camera, you need to list out the folders first.

```HTTP
GET /DCIM/
```
```javascript
{
    "code": 0,
    "desc": "",
    "files": [
        "100ZCAME",
        "101ZCAME"
    ]
}
```

Then, you can list the files under the folder.
```HTTP
GET /DCIM/100ZCAME
```
```javascript
{
    "code": 0,
    "desc": "",
    "files": [
        "ZCAM0099_0000_201811121522.MOV",
        "ZCAM0100_0000_201811131522.MOV"
    ]
}
```

### Download
```HTTP
GET /DCIM/110ZCAME/ZCAM0099_0000_201811121522.MOV
```
### Delete
```HTTP
GET /DCIM/110ZCAME/ZCAM0099_0000_201811121522.MOV?act=rm
```

### Get thumbnail
```HTTP
GET /DCIM/110ZCAME/ZCAM0100_0000_201811121522.MOV?act=thm
```
The response is JPEG data
### Get screennail
```HTTP
GET /DCIM/110ZCAME/ZCAM0100_0000_201811121522.MOV?act=scr
```
Screennail is a larger JPEG than the thumbnail

### Get create time of the file.
```HTTP
GET /DCIM/110ZCAME/ZCAM0101_0000_201811121539.MOV?act=ct 
```
```javascript
{
    "code": 0,
    "desc": "",
    "msg": 1542037145, //Unix timestamp
}
```

### Get file information
You can get the duration and size of the video file.
```HTTP
GET /DCIM/110ZCAME/ZCAM0100_0000_201811121522.MOV?act=info
```
```javascript
{
	"code": 0,
	"desc": "",
	"msg": "",
	"w": 2880,   // video width
	"h": 2880,   // video height
	"vts": 30000, // video timescale
	"vcnt": 107,   // video packet count
	"dur": 107107 // video duration.
}
```

## WebSockets
```
ws{s}://host:81
```

## Firmware Upgrade
Upload firmware
```
POST /uploadfirmware
```

Check before upgrade
```
GET /ctrl/upgrade?action=fw_check
```

Run the upgrade
```
GET /ctrl/upgrade?action=run
```

## Advanced Image Settings

### Gamma
Choose the base curve for your adjustment, options:
- Rec709
- sRGB
- Power of 2

Get infomations
```HTTP
GET /ctrl/gamma?action=get&option=gamma
```

Set base curve to Rec709
```HTTP
GET /ctrl/gamma?action=set&option=gamma&base=0
```

Set base curve to sRGB
```HTTP
GET /ctrl/gamma?action=set&option=gamma&base=1
```

Set base curve to  2^2.2
```HTTP
GET /ctrl/gamma?action=set&option=gamma&base=2&power=22
```

#### Black level
```HTTP
GET /ctrl/gamma?action=get&option=black_level
```

Set level
```HTTP
GET /ctrl/gamma?action=set&option=black_level&enable=1&level=10
```

#### Black gamma
```HTTP
GET /ctrl/gamma?action=get&option=black_gamma
```

Set range and level
```HTTP
GET /ctrl/gamma?action=set&option=black_gamma&enable=1&range=0&level=0
```

#### Knee
```HTTP
GET /ctrl/gamma?action=get&option=knee
```

Set point and slope
```HTTP
GET /ctrl/gamma?action=set&option=knee&enable=1&point=0&slope=10
```

### Manual black level and rgb gain

#### Manual black level adjustment

Run on the raw data, substract the dark current value.

Get status
```HTTP
GET /ctrl/manual_blc?action=get
```

```javascript
{
    "code":0,
    "desc":"",
    "msg":"",
    "enable":0,
    "r" :256,
    "gr":256,
    "gb":256,
    "b" :256
}
```

Enable
```HTTP
GET /ctrl/manual_blc?action=set&enable=1&rggb=r_value,gr_value,gb_value,b_value
```

Disable
```HTTP
GET /ctrl/manual_blc?action=set&enable=0&rggb=0,0,0,0
```

#### Set manual R/G/B gain
Set white balance mode to expert mode first.
```HTTP
GET /ctrl/set?wb=Expert
```

Take R channel as example, get manual R gain then set it later.
```HTTP
GET /ctrl/get?k=mwb_r
```

```javascript
{
    "code": 0,
    "desc": "string",
    "key": "mwb_r",
    "type": 2,
    "ro": 0,
    "value": 2467,  // current value
    "min": 1024,    // mininum value
    "max": 4096,    // maxinum value
    "step": 1
}
```

```HTTP
GET /ctrl/set?mwb_r=3000
```

For B channel, please use mwb_b.

### Set Manual White Balance  (CCT/Tint and R/G/B offset)
Set white balance mode to Manual mode first.

```HTTP
GET /ctrl/set?wb=Manual
```

Note: R/G/B offset are relative to (CCT & Tint)
```HTTP
GET /ctrl/get?k=mwb                  #get color temperature
GET /ctrl/get?k=tint                 #get tint
GET /ctrl/get?k=mwb_r_offset         #get r offset
GET /ctrl/get?k=mwb_g_offset         #get g offset
GET /ctrl/get?k=mwb_b_offset         #get b offset
```

```javascript
GET /ctrl/get?k=mwb_r_offset
{"code":0,"desc":"string","key":"mwb_r_offset","type":2,"ro":0,"value":0,"min":-100,"max":100,"step":1}
```

```HTTP
GET /ctrl/set?mwb_r_offset=0         #set offset
```

### Set Black Level
Set black level for Master/R/G/B channels

```HTTP
GET /ctrl/black_level
{"enable":false,"master":0,"r":0,"g":0,"b":0,"min":-100,"max":100,"base":1,"ro":false}

SET /ctrl/black_level?enable=1
SET /ctrl/black_level?enable=0
SET /ctrl/black_level?master=0&r=0&g=0&b=0
```
