# Kurotōge: midnight duel

A retro 3D midnight racing game that runs in the browser. Duel a rival, race a five-car grid, or play friends online with a four-digit room code.

## Maps

Choose the map under **Game mode**. Online, the host chooses it.

- **Kurotōge pass**: the mountain road, downhill, uphill or both.
- **Mizuiro Bay**: a harbour city at night, about 80 seconds a lap on a four-lane road, with a glass tunnel under the sea. Duels are one lap per run. Grid and points races are three laps, and the sun comes up on the last one. The road splits: the high road has four quick bends, the low road is longer with three big ones, and they take about the same time. A green sign marks a narrow shortcut through the greenhouses.

**Drifting** scores points on both maps. Mizuiro Bay has six drift zones, marked with pink and blue kerbs, where points count double and sliding fills your boost. Hitting a wall loses the points you have not banked yet. Your best score on each map is kept in the browser.

**The start:** during the countdown, tap the gas to keep the revs in the green until GO. That gives a perfect launch. Too many revs and the wheels spin.

**Boomerang:** race down, drift round the last traffic cone at the far end of the lot (the checkpoint) and race back up. Cars that have passed the checkpoint and cars that have not go straight through each other, so there are no head-on crashes.

**Contact:** the driver who starts it gets a strike. It costs speed, boost and engine power, and each strike is worse than the last. A hard hit counts twice. A strike fades after 25 clean seconds. Rubbing side by side never gives a strike.

**Watching:** once you finish an online race, or in any replay, press left or right (LB or RB on a controller) to switch between drivers.

**Garage:** the panel under the car shows its stats. Green and red blocks compare the part you picked with the one you started from. Pick a stat to read what it does. **Freeze car** (F on a keyboard, Y on a controller) stops the car turning.

**License plates** show each driver's name on the back of the car. Pick your plate, name and border colors in the garage under **Plate**. The colors are kept in that browser.

The four mountain rivals each use a part you can win by beating them in a duel: **Ember Rims** (Slope Rats, 30 kg lighter), **Night Pipes** (Night Shift), **Yokai Tyres** (Apex Yokai) and the **Ghost Wing** (Ghost King).

Three city rivals each use a part you can win by beating them in a duel: **Tide Tyres** (Tide Rider), **Manta Wing** (Manta GP) and **Abyss Kit** (Deep King). Won parts are kept in that browser. With an account, save a car that uses the part and it unlocks on your other devices too.

## Put it online with GitHub Pages

1. Unzip the download. GitHub does not unzip files for you.
2. In your repository, choose **Add file**, then **Upload files**. Drag in everything from inside the unzipped folder: `index.html`, `cars.js`, `firestore.rules`, `README.md` and the `music` folder. `index.html` and `cars.js` must sit at the top level, not inside another folder. Commit the changes to your main branch.
3. Open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick your main branch and the `/ (root)` folder, and press **Save**.
4. After a few minutes the Pages screen shows your link. Share that link to play.

On GitHub Free, the repository must be public for Pages to work.

## Play online, 2 to 4 drivers

1. One player opens the **Online** tab and presses **Host a room**.
2. The host picks the map, course and weather and shares the four-digit code.
3. Up to three others open the same page, enter the code, build a car and press **Ready**.
4. The host starts once at least one other driver is ready. Anyone who is not ready sits that one out.

**Two drivers** race a duel, best of three. The first front bumper across the line takes the run. **Three or four** race three times for points: 4 for first, then 3, 2 and 1. Last place starts at the front of the next race. If someone leaves, the others carry on. If the host leaves, the race ends.

No account is needed for room codes. Keep the game window visible during a race, because browsers pause hidden tabs.

## How online play works

The free public [PeerJS](https://peerjs.com) service introduces the browsers. After that each guest talks directly to the host, and the host passes positions on to the others, so the host's and each guest's browsers can see each other's IP address. The player with the best computer and connection should host. Some school, work and mobile networks block direct connections. If that happens, try another network.

## Graphics

The game starts on **Medium** quality. Choose **Low** on an older laptop or **High** on a gaming PC, and your choice is remembered on that device. There is an FPS counter in the same place.

## Libraries

[three.js](https://threejs.org) r128 and [PeerJS](https://peerjs.com) 1.5.4 (both MIT licensed) load from public CDNs, and the fonts load from Google Fonts, so players need an internet connection.

## Accounts and friends

Players can log in with Google under **Friends**. They pick a unique driver name, their three saved cars follow them to any device, and they can add friends by name and challenge anyone who is online. Other players see the driver name, when that player was last online (friends only) and the win record. They never see an email address or real name.

Accounts run on a Firebase project. To switch them on, the project owner does this once in the [Firebase console](https://console.firebase.google.com):

1. **Authentication**: turn on Google as a sign-in method. Under **Settings**, **Authorized domains**, add your GitHub Pages domain, for example `yourname.github.io`.
2. **Firestore**: create the database, open **Rules**, replace everything there with the contents of `firestore.rules`, and press **Publish**.

The Firebase settings inside `index.html` are meant to be public. `firestore.rules` is what protects the data. Never put a service account key or private key in this repository.

If the account service cannot be reached, racing, room codes and garage codes still work.

## Saved cars without an account

Three cars are kept in each player's own browser. To move them, open Car, Saved, press **Copy my code**, and paste the code on the other device.
