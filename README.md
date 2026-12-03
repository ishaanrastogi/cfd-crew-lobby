# CFD Crew Lobby

The CFD Crew's free group voice call that runs in the browser, for up to 10 people.

- **Voice call:** audio only, so it uses little data. Voices go straight between phones, so there's no server to pay for.
- **Camera recorder:** opens the back camera and records video with sound (your voice, plus everyone else's if you want). Nobody else sees your camera. Clips are saved on your phone, and you can save or share them from the list.
- **Location sharing:** tap Location to show everyone where you are on a map, with how far away each person is. It's shared only while you keep it on.
- **Speed:** while someone shares their location, their speed shows above their circle and on their map pin. It turns red above 120 km/h. Tap **Show speed** under the map to list everyone fastest first.

## Use it

Open the site and enter the crew passcode (ask the crew; it is not stored in this code). Then type your name, pick your look (an icon, your initials or your own photo) and join a room. Tap **Invite** to send friends the link.

Keep the page open on screen while recording. Phones pause the camera and location when you switch to another app.

## Settings

Everything is in `index.html`. The settings block near the bottom of the file lets you change the room limit, which camera opens first, and add a TURN relay for people on networks that block direct calls.

Built with [Trystero](https://github.com/dmotz/trystero) (MIT) for connections and [Leaflet](https://leafletjs.com) (BSD-2-Clause) with © OpenStreetMap contributors for the map.
