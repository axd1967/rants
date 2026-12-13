# Garmin Foretrex 801 

A sturdy wrist-worn GPS device.

- US: https://www.garmin.com/en-US/p/pn/010-02759-00/
- BE: https://www.garmin.com/nl-BE/p/858933/

## Positive aspects

- 2xAAA battery - this was the main reason I bought this device

# The rest is negative

1. The Explore web app is HORRIBLE. Its behaviour is difficult to understand
1. Syncing is HORRIBLE

WHO DEVELOPED THIS SYSTEM ???????????

Overall, Garmin software gives an EXTREMELY bad impression which gives me NO reason to buy more devices from them.

REALLY BAAAAAAAAAD.

## What goes wrong

- GPX handling

The [GPX exchange format](https://en.wikipedia.org/wiki/GPS_Exchange_Format) does not seem to be respected by Garmin.

It used to accept GPX files created with [Viking 1.7](https://viking-gps.github.io/).
As a result:

- it was possible to organise a massive amounts of routes
- routes were nicely converted with named waypoints
- Viking is a FAR superior way to manage routes and waypoints. By far.

An earlier update forced me to tweak GPX files.

Now it stubbornly refuses all that. It imposes you to use the Explore website.
So what do you do if you're out of reach of the Internet?

- device
	- waypoint names are limited to 8 chars
	- the eternal "LOST SATELLITE RECEPTION. OK?" breaks whatever you were doing. Just change the sat indicator!
	- "stealth" mode
		- prevents recording of waypoints. WTF?
	- nameless waypoints appear (probably when activating a route)
	- GPS altitude is not reliable. My mobile phone gives a better GPS altitude readout than this device.
	- several **totally useless and stupid** options such as mobile phone notifications
	- why a track shows a computed area beats me. nothing explained in the manual.
	- unsolved bugs
- user manual is incomplete
	- does not mention the firmware version
- firmware updates
	- my version: v4.16
	- the firmware update process (via mobile app) is obscure
- the mobile app (v4.17.3)
-	- SYNCING IS TOTALLY OBSCURE!!! even if disabling all collection syncs in the mobile app, all sort of items still remain on the device
	- keeps trying to run in the background
	- when selecting a waypoint, it keeps trying to show an inverted 3D map
- website https://explore.garmin.com
	- "discard changes? This action cannot be undone". I intentionally deleted wpts from "Unorganised", so I would expect "Confirm?". Also, whatever you do, the deleted points are gone. BS UX. This website simply SUCKS.
	- apparently tracks can be synced ... or not ... WTF??????
	- clicking on the layer button immediately selects the TOPO layer (because the layer button is a popup, so you are supposed to wait until the popup appears). THIS IS ***BS***.
	- ENTER does not seem to work when editing things
	- somewhere on the map there is a circled + or - that toggles track display. a strange behaviour.
	- when you zoom in, the map layer type changes (and when you change the map type again, you zoom back)
	- you may be thrown off and require a fresh sign in. work is not saved.
	- map filters can be deleted without confirmation
	- there is no obvious way to create a route between **named** waypoints
		- a workaround seems to be to
			- convert to a track
			- upload to device
			- but a track is not very user friendly. and tracks are not supposed to be used as a planning tool
			- nevertheless, the track will not contain named wpts
		- or (it's not clear what happens)
			- open a route on the device
			- waypoints are created on the device and go to the default collection
			- the data in the waypoints is useless as the track has never been followed
			- download those waypoints
			- fiddle with these wpts
	- why would one create a track? a TRACK is the result of following a ROUTE. https://en.wikipedia.org/wiki/GPS_Exchange_Format
- device data when using the website
	- not all routes on the device are synced to the website
	- duplicate tracks appear. deleting all tracks does not seem to restore tracks defined on the website.
	- tracks are difficult to use: the device only shows a BEGIN and END and a line
	- not all map symbols can be shown on the device. or receive a different symbol. why can't the website limit the symbol set to the ones the device supports?
	- routes with nameless waypoints
	- some routes on the device do not go away after a sync
	- duplicated waypoints show up
- support is very bad

## Suggested/desired improvements

- allow to upload **basic** GPX files !!!!!!
- replace the "lost sat" message with an audible warning and an indicator in the status area
- a track can be shown "permanently" on the map ("show on map"), but there is no way to remove the track if you don't remember what its name was; you have to go through all tracks and find the one that says "hide on map". in other words, there should be a list of tracks that are shown on the map.
- hide pages that can't work, such as various sensors. These should appear once sensors are connected to the device.
- limit map symbols to those the device can show
