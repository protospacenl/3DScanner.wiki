Currently (release [v1.0.0](https://github.com/protospacenl/3DScanner/releases/tag/v1.0.0)) the client can be configured using a configuration file. Newer release should be able to configure clients from within the UI.

The configuration file format is [JSON](https://en.wikipedia.org/wiki/JSON).

```json
{
		"camera": [{ 	
						"id": 1,
						"resolution": { "width": 2592, "height": 1944 },
						"preview": { "width": 640, "height": 480 },
						"framerate": 30,
						"delay": 0.55,
						"iso": 100,
						"exposure_compensation": 0,
						"exposure_mode": "off",
						"shutter_speed": 9000,
						"brightness": 50,
						"sharpness": 0,
						"contrast": 0,
						"awb_mode": "off",
						"awb_gain": { "red": 1.5, "blue": 1.5 }
					}],
		"capture": {
			"path": "/opt/3dscanner/photos",
			"bracketing": {
				"mode": "shutter",
				"steps": 2,
				"min": 4000,
				"max": 9000
			}
		}
}
```

## Section: Camera
The camera section can contain multiple camera configurations. Current scanner version only has one camera per module hence only the first camera configuration is used. Most parameters directly relate to the [piCamera](https://picamera.readthedocs.io) python library used and can be found in the relevant section of the [picamera API description](https://picamera.readthedocs.io/en/release-1.13/api_camera.html).

Entries not part of the API are described below.

#### id
`id: int`

In case of multiple cameras the id determines which camera the configuration relates to

#### preview
`preview: { "width": int, "weight": int }`

Determines the resolution of the preview capture

#### delay (currently unused)
`delay: float`

The delay in between multiple captures

## Section: Capture
These contain the configurable parameters related to the photo capture process.

### path
`path: string`

The path the capture foto's are written to.

### bracketing
`bracketing: {mode: [off|shutter], steps, int, min: int/float, max: int/float }

With [bracketing](https://en.wikipedia.org/wiki/Bracketing) you can take a number of captures with a specific setting altered within a given range. The setting to alter is given by `mode` and is currently only off or the shutter speed. The number of steps is given by `steps` and the range by `min` and `max` values. 

Images taken will be prefixed by the bracket step `[0...steps]_`.

#### mode: shutter
The shutter mode takes the minimum and maximum values as microseconds the shutter is open. Hence the bigger the number the longer the lighting period and brighter the image will become. The actual shutter speed is rounded by the camera/picamera library.