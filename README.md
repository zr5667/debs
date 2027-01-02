# zr5667 Repo

Tweaks, apps and games for jailbroken iPhones. Most are made for **iOS 12** and built with an iPhone 6 on 12.5.8 in mind.

## Before you install

- You need a jailbroken iPhone with tweak injection (Substrate or Substitute) working.
- Some tweaks also need PreferenceLoader. Your package manager should install it for you.
- If there is more than one version, pick the newest.
- After installing a tweak, **respring**. Close and reopen any apps it affects.
- For the two games with two files: `rootful_iphoneos-arm` is for older jailbreaks such as those on iOS 12. `rootless_iphoneos-arm64` is for rootless jailbreaks on iOS 15 and later.

| Package | What it does | Works on |
|---|---|---|
| [NoAdChoices](#noadchoices) | Blocks ads in games and apps | iOS 12 |
| [PrivacyCenter](#privacycenter) | Shows which apps used your data | iOS 12, A7 to A11 |
| [BattInfo](#battinfo) | Charging speed and battery temperature | iOS 12 |
| [SOSBars](#sosbars) | Signal bars with no SIM | iOS 12 |
| [BootGIF](#bootgif) | Custom boot GIF, logo and sounds | iOS 12 |
| [DashBridge](#dashbridge) | Opens iPhone apps on CarPlay | iOS 12 |
| [MemEdit](#memedit) | Changes numbers in offline games | iOS 12 |
| [Reboot Userspace Slider](#reboot-userspace-slider) | Restarts iOS from the power off screen | iOS 12 |
| [AppStore++](#appstore) | Installs older versions of apps | iOS 11 and later |
| [Real EAS](#real-eas) | Real AMBER Alerts and weather warnings | No iOS limit listed |
| [Fake EAS Prank](#fake-eas-prank) | Made-up emergency alerts | No iOS limit listed |
| [SatCount](#satcount) | Counts the satellites your iPhone detects | iOS 12 |
| [Hotspot Share](#hotspot-share) | Shares files over your hotspot | iOS 12 and later |
| [Flappy Bird](#flappy-bird) | Flappy Bird clone | iOS 12.2 and later |
| [S.M.T.H.](#smth) | Phone throwing game | iOS 11 and later |
| [Send Me To Hell](#send-me-to-hell) | Phone dropping game | iOS 11 and later |

---

## Tweaks

### NoAdChoices

Blocks ads in App Store games and apps, including the ones with the AdChoices icon. Covers Google AdMob, Meta, AppLovin MAX and ironSource.

**How to use**
1. Go to **Settings > NoAdChoices**.
2. **Block ads** (on by default) stops banners and pop-up ads.
3. **Block reward ads** (off by default) stops the videos behind "watch an ad for tokens" buttons. You won't get the reward while it's on. It also blocks all Unity Ads.
4. Force-close your games and reopen them after changing a switch.

**Good to know:** ads from companies not listed here can still appear.

### PrivacyCenter

Adds a privacy pill to Control Center, like newer iPhones. It shows which app recently used your location, camera, microphone, photos, contacts, calendars or reminders.

**How to use**
1. Respring, then reopen any apps that were already running.
2. Open Control Center. The pill names the app that used your data in the last 15 minutes.
3. Tap the pill for the full list. Use the tabs to filter by Location, Camera, Mic or Other.
4. Tap **Clear**, then **Clear all?** to erase the history.

**Good to know**
- It only records activity from after you installed it, and the log stays on your phone.
- Apps that block tweaks may not appear, so an empty list isn't proof that nothing was used.

### BattInfo

Adds charging speed and battery temperature to the Battery page in Settings.

**How to use:** go to **Settings > Battery**. Plug in to see the charging speed, or unplug to see how fast the battery is draining.

**Good to know:** charging slows down as the battery fills up or gets warm. New readings can take a little while to appear.

### SOSBars

Shows signal bars in the status bar when there's no SIM, based on the cell towers your phone can hear. It only reads the signal and doesn't change anything.

**How to use:** install it and respring. With no SIM in the phone, the bars appear by themselves. There are no settings.

**Good to know:** the bars don't guarantee that an emergency call will connect.

### BootGIF

Plays your own GIF in place of the Apple logo when the system restarts while jailbroken. It can also play startup and power off sounds, and replace the still power-on logo.

**How to use**
1. With Filza, put your files in `/Library/BootGIF/`:
   - `boot.gif` for the boot screen
   - `shutdown.gif` for the shutdown screen
   - `startup.mp3` and `shutdown.mp3` for the sounds
   - `bootlogo.png` for the power-on logo (optional; otherwise it uses a frame of your GIF)
2. Go to **Settings > BootGIF** and choose what to turn on.
3. Use the **Ringer switch** options to choose when sounds can play. They use the media volume.

**Good to know**
- The startup sound plays at the first unlock after a boot. Powering off waits up to 8 seconds for its sound.
- The shutdown GIF and power off sound play when you use Reboot Userspace Slider 1.1.0. The reboot waits for them, up to 8 seconds. A normal power off plays only the sound.
- **Replace power-on logo** changes a system file, and is off by default. Wait 20 seconds after switching it before you power off. Uninstalling BootGIF puts Apple's logo back.
- The very first Apple logo can't be changed.

### DashBridge

*Experimental.* Opens apps you choose on the CarPlay screen, and can show iPhone notifications there.

**How to use**
1. Go to **Settings > DashBridge** and turn on **Enabled**.
2. Under **Show on CarPlay**, turn on the apps you want.
3. Turn on **Notifications on CarPlay** if you want notifications in the car.
4. Tap **Respring**, then connect to CarPlay and open the app there.

**Never watch video or use these apps while driving.** The keyboard is off while you drive.

### MemEdit

Finds numbers in a game's memory, such as coins, lives or speed, and lets you change or lock them. It only works in App Store games and apps.

**How to use**
1. In a game, hold three fingers still on the screen for about a second.
2. Pick a number type: **Whole** for things like coins, or **Decimal** for things like speed.
3. Start a search:
   - **Exact Value** for a number you can see.
   - **Unknown Value** for a hidden one.
4. Tap **Done**, make the value change in the game, then open MemEdit again. Type the new number, or choose **It Went Up**, **It Went Down**, **It Changed** or **It Stayed the Same**.
5. Repeat until only a few are left, then tap one to change it. **Lock** stops the game from changing it back. **Max** sets it to 2147483647.

**Good to know**
- **Only use it in offline games.** Online games can ban you, and values kept on their servers won't really change.
- Changing the wrong value, or setting a huge one, can crash the game. Changes to memory are gone when you close the game, unless the game saved them.
- If nothing matches, tap **New Search** and try another number type.
- Turn it off in **Settings > MemEdit**.

### Reboot Userspace Slider

Adds a **slide to reboot userspace** slider under the power off slider. It restarts iOS without a full reboot, which can fix glitches and reload tweaks.

**How to use**
1. Install it and respring.
2. Hold the power button until the power off slider appears.
3. Save your work, then drag the lower slider all the way to the right. Let go early to cancel.

**Good to know**
- **Made for the Amethyst jailbreak**, using its own userspace reboot command. It also supports Chimera 1.6.2 or later. On other jailbreaks the phone may fully reboot, and you would have to jailbreak again.
- If the slider says **failed** with a number, the restart didn't start. 79 means no userspace reboot command was found.
- There are no settings. To remove the slider, uninstall the tweak.

### AppStore++

Lets you install older or newer versions of apps from the App Store. This is an unofficial fix of CokePokes' tweak: version lists now come from public databases, because the original servers no longer answer.

**How to use**
1. Open the App Store and find the app.
2. Press and hold its Get, Update or Open button, then choose the upgrade/downgrade option.
3. Tap a version to install it. The list shows each version's date and whether it should run on your iOS.
4. Hold a version or swipe left on it to add a note, such as "Works" or "Not working".

**Good to know**
- For more options, such as blocking updates, press and hold the **Account** button in the App Store.
- If no versions are found, try **Manual Install**.
- If downgrades fail, try a different download type in the options.
- The original tweak says it logs download info for its version list, and that this can't be traced back to you.

---

## Alerts

Real EAS and Fake EAS can't be installed together. Installing Real EAS replaces Fake EAS.

### Real EAS

Shows real AMBER Alerts and severe weather warnings for your US state. Data comes from the National Weather Service and the National Center for Missing & Exploited Children.

**How to use**
1. Open **Real EAS** and allow notifications.
2. Type your state's two letters, like `FL`. Add a county if you only want its weather warnings, or leave it empty for the whole state.
3. Turn on **AMBER Alerts**, **Severe Weather** or both.
4. Choose a sound and how often to check (30 seconds, 1 minute or 2 minutes).
5. Tap **Test in 5 Seconds** to see what an alert looks like.

**Good to know**
- **Don't rely on this app alone in an emergency.** It needs internet, so alerts can be late or missed.
- Checking more often uses more battery.
- The county setting doesn't filter AMBER Alerts, or warnings that aren't issued by county, such as hurricanes.

### Fake EAS Prank

Sets off a made-up emergency alert with your own text and sound.

**How to use**
1. Open **Fake EAS** and write the name, title and message.
2. Choose a look: **Notify** (a real iOS notification), **Banner**, **Pop-up** or **Full**.
3. Pick a sound (CAF, MP3, OGG, M4A or WAV), or keep the built-in buzzer.
4. Choose what sets it off:
   - a time, with the option to repeat every day
   - a button combo of 3 to 8 volume presses, less than 1.5 seconds apart
5. Tap **Test in 5 Seconds**, then go to the Home Screen or lock the phone.

**Developer Mode** runs your own JavaScript each time the alert goes off.

**Good to know:** it only shows on the phone it's installed on. Keep the message obviously silly, so nobody panics or calls 911.

---

## Apps

### SatCount

Shows how many GPS, GLONASS, Galileo and QZSS satellites your iPhone detects, and how many it's using for your position.

**How to use**
1. Open **SatCount** and allow location access.
2. Hold the phone still under open sky. It needs at least 4 satellites for a position.

**Good to know:** if it says the tweak isn't loaded, re-run your jailbreak, check that tweaks are on, then reopen the app.

### Hotspot Share

Shares files with nearby phones over your Personal Hotspot, even without a SIM. The other phone only needs a browser.

**How to use**
1. Open **Hotspot Share** and tap **+** to add photos, videos or files. You can also copy files into `/var/mobile/Documents/HotspotShare` with Filza.
2. Turn off Airplane Mode and turn on **Personal Hotspot**.
3. Turn on **Share files**.
4. On the other phone, join your hotspot, then open the address shown in the app or scan its QR code.

**Good to know**
- If the hotspot switch is missing, close Settings, wait 15 seconds and open it again.
- It also works when both phones are on the same Wi-Fi.
- Anyone on the same network who opens the address can download the files, so turn sharing off when you're done.
- It replaces the Share tweak by Amine Rostane, and includes a modified version of it (GPL-3.0).

---

## Games

### Flappy Bird

A Flappy Bird clone rebuilt for iOS 12. Original project by Brandon Plank and ThatcherDev, based on the game by Dong Nguyen.

**How to use:** tap to flap and fly between the pipes. In the game's settings you can change the pipes, birds, physics, day and night, vibration and sounds. You can also save replays of your rounds.

### S.M.T.H.

An unofficial iPhone rebuild of the Android game S.M.T.H. by Carrot Pop. It measures how high you throw your phone.

**How to use**
1. Enter a nickname, then throw the phone straight up and catch it.
2. Switch the height between **M**, **FT** and **CM**.
3. Share a result to load the rankings. **My Score** shows your best and last throws.

**Good to know**
- **You can easily break your phone or hurt someone.** Stay outdoors, away from people, over something soft.
- It attaches your location to scores you submit. You can say no when iOS asks.

### Send Me To Hell

An unofficial parody of S.M.T.H. that measures how far your phone falls. Not made by or connected to Carrot Pop.

**How to use**
1. Enter a username. Don't use your real name.
2. Pick a mode: by hand, from a building, or from a drone.
3. When it says to, let go. Don't throw it: throws don't count.
4. In the settings, choose whether to film drops, save graphs to Photos and share your scores.

**Good to know**
- **A falling phone can kill someone.** Never drop it where anyone could be underneath, and never climb or lean over an edge for a score.
- The phone may break. Drop it onto something soft.
- If you share scores, your username, heights, dates and types of drop are public.
