#### I'm really proud of this project as I'm relatively new to PWA tech.

It's my _xteenth_ attempt at a fully functioning (read: it works offline, i.e. with no network) PWA (progressive web app).

https://dev.antinazi.org is its url. For offline functionality, it needs to be added to a phone's (or computer's) homescreen. To do that on **iOS**, open the site in any browser. Use the "share arrow" to "add to homescreen", an option that'll appear when you tap the share button. Keep the Boolean (switch) set to "on" (green) to add as a PWA (progressive web app). Then add it; an icon and name will appear. It opens standalone meaning it's not a bookmark that opens in a browser. It opens "in itself", just like a native app.

Now, the cool part. It works offline 100%. **100% offline**. That's right - turn off your WiFi, turn off your cellular, hit that airplane mode and watch the magic. Tap the PWA's icon and it opens ... to a black page. Wait several seconds (the time it takes any shitilly created website to begin appearing when online) and voilà - the homepage with its list of books and other literature is suddenly there. Tap on any link, and give it some time again - several seconds just like the homescreen (you're offline so even 5 minutes would be a bit miraculous) - and that specific book or piece of literature opens. So the next time your on the subway with no access, pop open my literature PWA and you'll have a dozen+ books and more to read.

**Android**:

Go to https://dev.antinazi.org in Chrome (no other browser will work). Tap the Menu symbol [three dots (⋮)]. Select "Add to Home screen. Choose "Install app" (or "Add to Home screen" if available). Confirm Installation - A dialog will appear; tap "Install" to confirm. The PWA will now appear on your home screen with its custom icon. And it'll function fully offline 100% just like on iOS (even better from what I understand).

***NOTE***. Any page that's to be viewed offline should be browsed once while online - this tells the service worker (just some modular `JavaScript` code) to store a copy of each visited page. _Then it'll all be available at your fingertips, literally_.

* For a _really in-depth look at my process_ see [antifa-productions.github.io](https://antifa-productions.github.io/literature-pwa/) _and for my work itself_ see [this repo](https://github.com/Antifa-Productions/literature-pwa).