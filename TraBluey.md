# TraBluey privacy policy

The game's website: [trabluey.com](https://trabluey.com)

Effective 24 December 2026 · applies to TraBluey for Android 0.4.0 and later until updated

## What TraBluey is

TraBluey is a game for children and adults. Squishy jelly creatures, the TraBlueys, live in a room that is the phone's screen: tilting the phone rolls them, a finger pokes them, they hop, eat peas, sing and fall asleep at night. Players make their own TraBlueys and earn hops, the game's own points, to spend in its shop on toys and room items. Players can open a portal to a phone or tablet right next to them and send a TraBluey through it, so TraBlueys travel from device to device and collect stamps and messages on the way.

## The short version

- TraBluey has no accounts and no analytics. Nobody signs in, and we never ask for a name, an e-mail address or a location.
- One small advertising banner, from Google AdMob, shows on the start screen and in the game's shop, never while playing in the room. Everyone sees ads suitable for children and not based on what they do, unless the player told the game they are 18 or older.
- Your TraBlueys, settings and hops are kept on your device.
- When you open a portal, the game sends a TraBluey and a first name to the phones right next to you that also opened one.
- So that TraBlueys can make long journeys and find their way home, the game tells our server about each hop: the device's id, the TraBluey, and roughly where the hop happened (an area about 30 km across, worked out from the internet address, which is then forgotten). Never a name.

## What is stored on your device

The TraBlueys you make or receive, your settings, your hops, the items you bought in the game's shop, and the state of the room. They are encrypted with a key that never leaves the device, and they are not copied to any backup or to a new device. Deleting a TraBluey in the game or uninstalling the app deletes this data from the device.

## The age

At the second start the game asks once for the player's year of birth; "Not now" skips it. The year is kept on the device, encrypted, and never sent anywhere. Until it is answered the game treats the player as a child. It decides three things: from 13 a player can type their own name; from 13 (since version 0.5.0) a player can write and read typed messages; and from 18 the ads may be personalised (see below). Settings shows the age group; a younger one can be chosen at any time, an older one only after a grown-up answers a question.

## Ads

To keep TraBluey free, one banner from Google AdMob shows at the top of the start screen and of the shop. There are no ads in the room, no full-screen ads and no ads that pay hops. Every ad is limited to content suitable for all ages (rated G).

- **Children, teenagers and anyone whose age the game does not know** (everyone under 18): the game asks Google for ads treated as directed at children: not personalised, no remarketing.
- **Players 18 and over:** ads may be personalised. Where the law requires consent (the European Economic Area, the United Kingdom and Switzerland), only after the player agrees in Google's consent form, which the game shows at start and which can be changed later.
- The game never lets Google read the device's advertising ID, nor use Android's own ad ID, ad attribution or interest topics: the app does not have the permissions for them.

To show ads, measure them and prevent fraud, Google's Mobile Ads SDK in the game sends Google: the device's internet address (from which a general location may be estimated), interactions with the app and the ads (such as the app starting and taps on ads), diagnostic information (such as crashes and how long the app takes to start) and an app set ID (an id the same for one developer's apps on the device, which can be reset). It is sent encrypted. The game passes Google nothing else: not the year of birth, the player's name, or anything about the TraBlueys. Google handles this data under its [privacy policy](https://policies.google.com/privacy); how Google uses data from apps that show its ads: [policies.google.com/technologies/partner-sites](https://policies.google.com/technologies/partner-sites).

Without Google Play services or an internet connection, or when consent is refused where it is needed for any ad, no ad is shown and the banner's place stays empty.

## What is sent through portals

A portal opens only when a player holds a finger on the room's floor. Portals link only to phones and tablets nearby whose players opened a portal too. While they are linked, the game sends to those devices:

- **A first name** shown on their portal. The game picks a random first name from its own list; a player can draw another one in Settings. A player aged 13 or over (by the year of birth below) can also type one there (letters only, at most 12; checked as typed messages are, see below). The device's own name is never sent.
- **An id and a colour** for the device. The id is made from the device's Android ID by a one-way calculation: it can't be turned back into the Android ID, stays the same after reinstalling the game, and is not linked to the person. It is not a hardware id.
- **A TraBluey**, when the player sends one: its colour, shape, size, voice, made-up name, coloured spots and the list of the ids of the devices it has visited. The device that receives it keeps it. It can carry one message for each trip: one the player picked from the game's own list (such as "Good night!") or, since version 0.5.0, one the player typed (see "Typed messages").

### Typed messages (since version 0.5.0)

Players aged 13 or over (by the year of birth above) can type a short message for a TraBluey's next trip: at most 30 characters, letters and a few numbers, never more than two digits in a row. The game checks it against a list of bad words before it is sent, and again on every device before it is shown. The list covers English and several other languages, but not messages written in Japanese, Korean or Chinese letters: those are not checked for bad words. No person reads a message first, and the filter can miss something.

The message becomes part of that TraBluey. It travels with it to every device it visits, and players aged 13 or over there can read it; younger players, and players who gave no age, see no typed message. It can't be taken back once the TraBluey has left. Please never write a real name, an address or anything else private.

A player can hide all messages from the device that sent one, or report the message as nasty, which also hides them.

### How devices link

Devices connect directly through Google Play services' Nearby Connections, Wi-Fi Direct, Bluetooth or the home Wi-Fi network, and every link is encrypted with a new key. Nothing is sent over the internet. Nearby Connections is provided by Google Play services, which Google operates under its [privacy policy](https://policies.google.com/privacy).

## What our server receives, and why

The server lets TraBlueys travel far and come home to the device that made them, and protects them from players who misbehave. When the game is online it sends:

- **The device's id** (described above) and a key the game made for this installation, which signs every message so nobody else can send in the device's name.
- **Each TraBluey that arrives** through a portal: the same details the portal sent (colour, shape, made-up name, spots, ids of the devices it visited, and its messages, ready-made or typed). The server keeps the newest copy, so a TraBluey can come home.
- **Which TraBlueys are on the device** (their ids), every 15 minutes while the game runs.
- **A message a player reported as nasty**: which TraBluey brought it, on which trip, and which device reported it. A device reported by three others is paused from journeys for 30 days, and its typed messages are hidden meanwhile. Reports that no other device joins can make the server ignore a device's reports for a while.
- **That the game refused a word a player typed**, never the word itself: after the third time in 30 days the device is paused from journeys for 30 days.

**Roughly where:** the server looks up the internet address of the device reporting a hop in a table of areas about 30 km across, keeps only the area, and forgets the address. No internet address is stored or logged. The game never asks for, reads or sends the device's location. The table comes from [IP Geolocation by DB-IP](https://db-ip.com) (CC BY 4.0).

**Not sent:** names of people or devices, the year of birth, the player's typed name, contacts, photos, or anything from other apps.

Our server and Google's ads are separate: neither receives what the other does from the game.

## Where the server is, and how the data is protected

- The server runs on DigitalOcean in London, United Kingdom, under UK data protection law (UK GDPR). The EU recognises the UK's protection as adequate.
- Every message travels encrypted (HTTPS), and the game accepts only our server's certificate.
- The server's database and its backups are encrypted.

## How long, and deleting it

- Anything the server has not heard about for six months is deleted: a TraBluey nobody reported, a device that has not been online. Reports are forgotten after 60 days, refused words after 30 days. A typed message is kept as long as the TraBluey that carries it.
- To have a device's data deleted at once, in Settings tap "Delete" beside "Travel data" (a grown-up answers a question first): its data, its key and the copies of the TraBlueys it made are deleted, and its id is removed from every other TraBluey's record on the server. Copies on other players' devices can't be reached by us; the id in them says nothing about the person.
- Uninstalling the game deletes everything on the device. TraBlueys out travelling can still come home to it later on the same device.

## Permissions

- **Nearby devices, Bluetooth and Wi-Fi:** to find and link the phones of a portal.
- **Location (Android 12 and older only):** those Android versions allow a Wi-Fi Direct or Bluetooth search only with this permission. TraBluey never reads or stores your location.
- **Internet and local network:** to connect to other devices on the same home Wi-Fi, to talk to our server, and to load the ad banner, as described above.
- **Vibration:** a small buzz when a TraBluey bumps the glass. You can switch it off in Settings.

## Children

TraBluey is made for children and adults. The server receives no name, contact or precise location from anyone, including children; the device id and an area about 30 km across are used only to let TraBlueys travel and come home. Ads for anyone under 18, or of unknown age, are requested as directed at children, never personalised, from Google's ad service, which is certified for Google Play's Families programme. Grown-ups can see and change the player name and the age group in Settings at any time.

## The website trabluey.com and donations

The website trabluey.com sets no cookies, has no analytics and loads nothing from other companies' sites. Your browser picks the page's language by itself. Our server keeps no record of who visits. The website is delivered through Cloudflare, which processes technical data such as your IP address to deliver and protect it, under [its own privacy policy](https://www.cloudflare.com/privacypolicy/).

The "Support TraBluey" button on the website opens PayPal; nothing is sent to PayPal before you press it. If you make a gift, PayPal handles the payment under [its own privacy policy](https://www.paypal.com/de/legalhub/paypal/privacy-full) and shows us your name, your email address, the amount and any note you write. We use these only to receive the gift and for our tax records. Gifts are not linked to the game: it doesn't know whether you made one.

## Changes

If a later version changes anything on this page, we will update it before that version is released and change the date above.

## Contact

Questions about privacy: [trabluey@gmail.com](mailto:trabluey@gmail.com)
