# Garmin Foretrex 801

A sturdy but not very reliable wrist-worn GPS device.

- US: https://www.garmin.com/en-US/p/pn/010-02759-00/
- BE: https://www.garmin.com/nl-BE/p/858933/

## Positive aspects

- 2xAAA battery - this was the main reason I bought this device

# The rest is negative

# THIS SYSTEM IS TOTALLY UNRELIABLE

# IT \*S\*U\*C\*K\*S (\*)

(\*) completely.

1. The Explore web app is HORRIBLE. Its behaviour is not user friendly, difficult to understand or predict
1. Syncing is HORRIBLE

WHO DEVELOPED THIS SYSTEM ???????????

Overall, Garmin software gives an EXTREMELY bad impression which gives me NO reason to buy more devices from them.

REALLY BAAAAAAAAAD.

As the Dutch saying goes: *"Ga daarmee naar den oorlog"* ... (Go to war with that...)

## What goes wrong

- GPX handling

The [GPX exchange format](https://en.wikipedia.org/wiki/GPS_Exchange_Format) does not seem to be respected by Garmin.

It used to accept GPX files created with [Viking 1.7](https://viking-gps.github.io/).
As a result:

- it was possible to organise a massive amounts of routes (not necessarly on the device)
- routes were nicely presented with named waypoints
- Viking (or probably any GPX software) is a FAR superior way to manage routes and waypoints than the Explore website. By far. It allows to give names to nodes, especially endpoints of routes.

An earlier update forced me to tweak GPX files.

Now it stubbornly refuses all that. It imposes you to use the Explore website.
So what do you do if you're out of reach of the Internet?

- device
	- when changing the recording interval, gaps appear; apparently, recording is paused during this operation
	- it does not list how much of each object type (wpt, rte, tk, or number of nodes of rte/tk) it has. there is no way to know if the device is fully synced.
	- waypoint names are limited to 8 chars
	- the eternal "LOST SATELLITE RECEPTION. OK?" breaks whatever you were doing. Just change the sat indicator to indicate that sat reception is (temporarily) lost!
	- "stealth" mode
		- prevents recording of waypoints. WTF???
	- the list of nearest waypoints often contains loads of unnamed waypoints due to other processes creating these
	- GPS altitude is not reliable. My mobile phone gives a better GPS altitude readout than this device.
	- several **totally useless and stupid** options such as mobile phone notifications
	- why a track shows a computed area beats me. nothing explained in the manual.
	- delete waypoint : confirmation is set to YES, so a mistake is easily made
	- unsolved bugs
	- sometimes, show track *on* map (which is different from "show map") does not work
	- there is no easy way to hide a track that is shown separately on the map. One has to remember which track that was, or open all tracks and find "HIDE"
	- cardinal directions seem buggy; a waypoint that is located SE to current position is reported as "E"...
- user manual
	- does not mention the firmware version (so... is it up-to-date with the new features?)
	- is incomplete
- firmware updates
	- my version: v4.16
	- the firmware update process (via mobile app) is obscure
- the mobile app 
	- my version: v4.17.3
	- has numerous negative reviews on the [Google Play store](https://play.google.com/store/apps/details?id=com.garmin.android.apps.explore). The Desktop version reviews are just as bad.
-	- SYNCING IS TOTALLY OBSCURE!!! even if disabling all collection syncs in the mobile app, all sort of items still remain on the device
	- and then things become serious. the app warns that some collections may be too large to sync. WHY DOESN"T THE WEB APP WARN FOR THIS???
	- keeps trying to run in the background
	- when selecting a waypoint, it keeps trying to show an inverted 3D map
	- **BUG:** tracks created from routes show up gigantic differences in distances (eg a route of 114km is converted to a track of 336km...)
- website https://explore.garmin.com
	- the export function is UNRELIABLE. data is not completely exported. **in fact, teh Garmin software struggles to handle the GPX format.**
	- waypoints created get odd date-time information, so you can't really sort b latest created
	- **I lost a massive amount of objects because I (probably) removed it from the device, so the @#$%^& system assumed the objects were to be removed completely. DUCK!!!!!**
		- I lost hundreds of waypoints, routes and recorded tracks for a trip I had done in Paris . THIS TOTALLY SUCKS!!!!
		- lost several collections that contained various objects
	- sometimes you lose the connection to the server...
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
	- routes appear without any named waypoints. it is not possible to know the direction of the route with FOLLOW.
	- a huge amount of nameless waypoints appear when activating a route. this reduces the utility of the "nearest waypoint" feature significantly. it is also probable that this will clog the waypoint memory, maybe making it impossible to add more waypoints on the go.
	- almost all routes have no named begin not endpoint, so when activating a route, it is unclear what the begin or endpoints are
	- not all routes on the device are synced to the website
	- **BUG** duplicate tracks (with different lengths) appear.
	- **BUG** idem for duplicated routes
	- workaround for duplicates seem to be to 
		- unselect syncing of all collections in the app (which should remove most objects from the device) 
		- then delete any remaining objects on the device
		- then re-sync.
	- tracks are difficult to use: the device only shows a BEGIN and END and a line
	- not all map symbols can be shown on the device. or receive a different symbol. why can't the website limit the symbol set to the ones the device supports?
	- routes with nameless waypoints
	- some routes on the device do not go away after a sync
	- duplicated waypoints show up
- support is very bad

# IN SHORT: THIS IS A HORRIBLE SYSTEM.

Not sure I will ever buy another piece of Garmin hardware.

## Suggested/desired improvements

- allow to upload **basic** GPX files !!!!!!
- the Library panel takes a lot of space and should be collapsible
- replace the "lost sat" message with an audible warning and an indicator in the status area
-  *one* track can be shown "permanently" on the map ("show on map"), but there is no way to remove the track if you don't remember what its name was; you have to go through all tracks and find the one that says "hide on map". in other words, there should be a list of tracks that are shown on the map.
- hide pages that can't work, such as various sensors. These should appear once sensors are connected to the device.
- limit map symbols to those the device can show
