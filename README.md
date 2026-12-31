# Kurotōge: midnight duel

A low-poly 3D midnight racing game that runs in the browser. Start a career with $2,000 and an old Kitsune, build anything in the open garage, or play friends online with a four-digit room code.

## Career

- You start with **$2,000** and a stock Kitsune. Everything else is bought with cash.
- There are eight rivals, four on each map. Beat one in a best of three to earn cash, win their part and open the next one. The bay opens after your first win on the pass.
- A loss still pays a little. A rematch pays half. Grid races pay by place, and you choose their weather. Winning in rain pays 15% extra, in fog 30%. Clean driving, drifting and perfect launches pay extra.
- Beat all eight and **Kings' Night** opens: both bosses on one grid.
- Parts you buy fit every car you own, and each car remembers its own setup.
- Career is separate from the **Open garage**, where every part is free apart from the rivals' prize parts. Quick races and online races use the open garage.

## How parts work

Every part gives something and takes something. Bodies, kits, spoilers, exhausts, paint and rims are mostly taste: pick what you like to look at and listen to. The parts under the hood (engine tune, cooling, gearbox, brakes, differential, weight) do the heavy lifting. Engines come in small, mid-size and big: a V12 really is faster than a small four, and it is heavier and dearer too.

Seven boosts are tuned to be worth about the same over a lap: nitrous, overboost, anti-lag, slipstream kit, launch control, the hybrid battery and the Fizz Bottle, which Soda Pop hands over when you win.

## Maps

- **Kurotōge pass**: the mountain road on festival night, downhill, uphill or both. Lantern strings hang over the road, a village street is full of food stalls, paper floats glow at the hairpins, and fireworks go off for the winner. In rain the crowd brings umbrellas. In fog, follow the lanterns.
- **Mizuiro Bay**: a harbour city, about 80 seconds a lap, with gardens, a monorail and a glass tunnel under the sea. The weather decides how it looks. **Sunny** and **Rain** show glass towers over green hills, and a sunny race runs from dawn to morning. **Night fog** shows a black, chrome and blue city, through fog so thick that you see about 40 m. Fog lights add about 10 m. Each look brings its own rev counter, stereo and map. Duels are one lap per run. Grid and points races are three laps. The road splits: the high road has four quick bends, the low road is longer with three big ones. A green sign marks a narrow shortcut through the greenhouses.

**Drifting** scores points on both maps. Mizuiro Bay has drift zones, marked with colored kerbs, where points count double and sliding fills your boost. Hitting a wall loses the points you have not banked yet.

**The start:** during the countdown, tap the gas to keep the revs in the green until GO. That gives a perfect launch. Too many revs and the wheels spin.

**Boomerang:** race down, drift round the last traffic cone at the far end of the lot (the checkpoint) and race back up. Cars that have passed the checkpoint and cars that have not go straight through each other.

**Contact:** the driver who starts it gets a strike. It costs speed, boost and engine power, and each strike is worse than the last. A hard hit counts twice. A strike fades after 25 clean seconds. Rubbing side by side never gives a strike. A car riding a gutter can't get a strike or be knocked out.

**Watching:** once you finish an online race, or in any replay, press left or right to switch between drivers. On a controller use LB and RB, the D-pad or the left stick.

**License plates** show each driver's name on the back of the car. Pick the colors in the garage under **Style**, **Plate**.

## Put it online with GitHub Pages

1. Unzip the download. GitHub does not unzip files for you.
2. In your repository, choose **Add file**, then **Upload files**. Drag in everything from inside the unzipped folder: `index.html`, `cars.js`, `preview.jpg`, `firestore.rules`, `README.md` and the `music` folder. `index.html`, `cars.js` and `preview.jpg` must sit at the top level, not inside another folder. Commit the changes to your main branch.
3. Open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick your main branch and the `/ (root)` folder, and press **Save**.
4. After a few minutes the Pages screen shows your link. Share that link to play.

On GitHub Free, the repository must be public for Pages to work.

## Play online, 2 to 4 drivers

1. One player opens **Online** and presses **Host a room**.
2. The host picks the map, course and weather and shares the four-digit code.
3. Up to three others open the same page, enter the code, build a car and press **Ready**.
4. The host starts once at least one other driver is ready. Anyone who is not ready sits that one out.

**Two drivers** race a duel, best of three. The first front bumper across the line takes the run. **Three or four** race three times for points: 4 for first, then 3, 2 and 1. Last place starts at the front of the next race. If someone leaves, the others carry on. If the host leaves, the race ends.

No account is needed for room codes. Keep the game window visible during a race, because browsers pause hidden tabs.

## How online play works

The free public [PeerJS](https://peerjs.com) service introduces the browsers. After that each guest talks directly to the host, and the host passes positions on to the others, so the host's and each guest's browsers can see each other's IP address. The player with the best computer and connection should host. Some school, work and mobile networks block direct connections. If that happens, try another network.

## Graphics

The game starts on **Medium** quality. Choose **Low** on an older laptop or **High** on a gaming PC, and your choice is remembered on that device. High also turns on the full night lighting: shadows, light beams and mist. **Sharpness** on Auto lets the game soften the picture for a moment to stay smooth. There is an FPS counter in the same place, under **Settings**, and so is **Menu color**, which keeps the menus midnight blue or matches them to your car's paint. In a race, each map has its own dashboards that change with the weather. Under **Dashboard in races**, choose **Menu color** to race with the plain dashboard in that color instead.

## Libraries

[three.js](https://threejs.org) r128 and [PeerJS](https://peerjs.com) 1.5.4 (both MIT licensed) load from public CDNs, and the fonts load from Google Fonts, so players need an internet connection.

## Accounts and friends

**Updating from an earlier version:** paste the new `firestore.rules` into Firebase once more (step 2 below). Without it, everything else still works, but players cannot delete their account, and with much older rules a career is only saved on the device it was played on.

Players can log in with Google under **Friends**. They pick a unique driver name, their three saved cars and their career follow them to any device, and they can add friends by name and challenge anyone who is online. Other players see the driver name, when that player was last online (friends only) and the win record. They never see an email address or real name.

Accounts run on a Firebase project. To switch them on, the project owner does this once in the [Firebase console](https://console.firebase.google.com):

1. **Authentication**: turn on Google as a sign-in method. Under **Settings**, **Authorized domains**, add your GitHub Pages domain, for example `yourname.github.io`.
2. **Firestore**: create the database, open **Rules**, replace everything there with the contents of `firestore.rules`, and press **Publish**.

The Firebase settings inside `index.html` are meant to be public. `firestore.rules` is what protects the data. Never put a service account key or private key in this repository.

If the account service cannot be reached, racing, room codes and garage codes still work.

## Saved cars without an account

Three cars and the career are kept in each player's own browser. To move them, open **Settings**, press **Copy my code**, and paste the code on the other device.

## Privacy and link preview

The game has a **Privacy** page under **Settings** that lists what is saved and who can see it. Players delete their own account under **Friends**, **Delete my account**: the game erases their driver name, cars, career, last seen time, friendships and records, then their login. That needs the newest `firestore.rules` in Firebase. If you change what the game saves, update the Privacy page and the delete code in `index.html` too.

`preview.jpg` is the picture that shows when someone shares the link. If you move the game to another address, change the address in the `og:` lines near the top of `index.html`.

## Cars and rims
All nine cars and every rim are original designs built by code for this game. No outside 3D models are used.
