# Kurotōge: midnight duel

A retro 3D midnight mountain-pass racing game that runs in the browser. Duel a rival, race a five-car grid, or play a friend online with a four-digit room code.

## Put it online with GitHub Pages

1. Unzip the download. GitHub does not unzip files for you.
2. In your repository, choose **Add file**, then **Upload files**. Drag in everything from inside the unzipped folder: `index.html`, `cars.js`, `firestore.rules`, `README.md` and the `music` folder. `index.html` and `cars.js` must sit at the top level, not inside another folder. Commit the changes to your main branch.
3. Open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick your main branch and the `/ (root)` folder, and press **Save**.
4. After a few minutes the Pages screen shows your link. Share that link to play.

On GitHub Free, the repository must be public for Pages to work.

## Play online

1. One player opens the **Online** tab and presses **Host a room**.
2. The host picks the course and weather and shares the four-digit code.
3. The other player opens the same page, enters the code, builds a car and presses **Ready**.
4. The host presses **Start duel**. It is best of three.

No account is needed for room codes. Keep the game window visible during a race, because browsers pause hidden tabs.

## How online play works

The free public [PeerJS](https://peerjs.com) service introduces the two browsers. After that the race data goes directly between them, so each player's browser can see the other's IP address. Some school, work and mobile networks block direct connections. If that happens, try another network.

## Graphics

The game starts on **Chromebook** quality so it runs on modest laptops. On a gaming PC, choose **High** under **Graphics** and your choice is remembered on that device. There is an FPS counter in the same place.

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
