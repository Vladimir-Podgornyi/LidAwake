<p align="center">
  <img src="docs/images/icon.png" width="128" alt="LidAwake app icon: a closed laptop with amber rays on a dark blue background">
</p>

<h1 align="center">LidAwake</h1>

<p align="center">A macOS menu bar app that keeps your Mac awake, even with the lid closed.</p>

<p align="center">macOS 13+ · Apple silicon · MIT</p>

<p align="center">
  <a href="https://www.producthunt.com/products/lidawake?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge&amp;utm_campaign=badge-lidawake" target="_blank" rel="noopener noreferrer"><img alt="LidAwake - Close your MacBook. Your Mac keeps working | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1318804&amp;theme=light&amp;t=1795339173448"></a>
</p>

## The code here and the app in Releases

The code in this repository is the free version of LidAwake, 1.2.1. It is frozen: it gets no new features and is no longer released. From 1.4.0, [Releases](https://github.com/Vladimir-Podgornyi/LidAwake/releases) hold LidAwake with the Pro modes, which turn on with a license key. Without a key that app works like the free version, with these differences:

- Without a key, Sleep when idle also waits while a program writes a large file to disk, so a large download or video export keeps the Mac awake.
- When you enter a key, the app sends it to Polar (`api.polar.sh`) once to activate it for this Mac, and once more if you release the Mac. Without a key nothing is sent there.
- The app is built from closed code, not from the code here.

If you want an app built only from the open code, build it yourself as described in [Build from source](#build-from-source).

<p align="center">
  <img src="docs/images/demo.gif" width="360" alt="Animation in dark mode with the Amber accent: Keep Screen On and then Run with Lid Closed are selected, the settings are expanded, protections and Sleep when idle are switched on and off, and the settings are collapsed">
</p>

## Why LidAwake

- Keeps the Mac running with the lid closed; no external display is needed.
- Stops by itself when the Mac gets hot, when the battery runs low, when the timer ends or when the work is done, and can run only while charging.
- Can wake the Mac at a set time every day, keep it running while the work goes on and let it sleep when the work is done.
- If the app quits unexpectedly or stops responding, normal sleep returns by itself within two minutes.
- Open source (MIT), no account and no analytics. The only network activity is a daily check for updates and offers, and it can be turned off.
- The interface is in English, German, Russian, Simplified Chinese, Japanese, French, Spanish, Brazilian Portuguese, Korean and Italian.

LidAwake is an open-source alternative to apps like Amphetamine and to the `caffeinate` command for keeping a Mac awake, including with the lid closed and no external display.

## What it does

LidAwake keeps a Mac from sleeping in two situations: when you step away from the desk, and when the laptop is closed and travels with you. It lives in the menu bar, has no Dock icon, and offers one switch with three positions, so only one mode can be on at a time.

The window shows the three modes as cards; only the selected one carries its short description. Below them are the LidAwake Pro card, Settings, What's new and How to use LidAwake. In Settings, the Sleep and wake and General sections can be collapsed. What's new opens by itself the first time a version with news starts.

| | Off | Keep Screen On | Run with Lid Closed |
|---|---|---|---|
| For | normal use | stepping away from the desk | the road |
| Screen | as usual | stays on | may turn off and lock |
| Closing the lid | the Mac sleeps | the Mac sleeps | the Mac keeps running |
| Helper | not used | not used | required |
| Protections | none | timer only | all five |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/window-dark.png">
    <img src="docs/images/window-light.png" width="357" alt="The LidAwake window with Run with Lid Closed selected and the settings collapsed">
  </picture>
  <img src="docs/images/keep-screen-on.png" width="354" alt="The LidAwake window with Keep Screen On selected and the Turn off after timer under the mode cards">
</p>

## Protections

Each protection is turned on separately in Settings.

| Protection | What it does | Default |
|---|---|---|
| Stop when the Mac gets hot | Ends the mode when macOS reports the thermal state as serious or critical | on |
| Stop on low battery | Ends the mode when the Mac runs on battery and the charge is at or below the limit (10 to 50 %). Not used while Only while charging is on, because the mode is already paused on battery | on, 20 % |
| Only while charging | Pauses the mode on battery power and resumes it when power is connected. The Turn off after timer keeps counting during the pause | off |
| Turn off after | Ends the mode after the chosen time (30 min to 8 hours), counted from the moment it was switched on | off, 2 hours; set once to 4 hours when Sleep when idle and watched apps first meet, see [Watched apps](#watched-apps) |
| Sleep when idle | Ends the mode when nothing has been working on the Mac for the chosen time (10 to 60 min) | off, 20 min; turns itself off when the mode ends |

The timer applies to both modes; the other four protections apply only to Run with Lid Closed.

In Run with Lid Closed, the protections and the timer run in the privileged helper, not in the app, so they keep working if the app crashes or stops responding. If the battery level, the power source or the thermal state cannot be read while the matching protection is on, the mode turns off.

When a protection ends or pauses the mode, LidAwake shows a notification and the reason in its window. While Run with Lid Closed waits for power, the window shows a LidAwake paused banner. If the app was not running when the mode ended, it shows the reason the next time it starts.

Lock screen when the lid closes (on by default) locks the screen as soon as the lid is closed in Run with Lid Closed. It uses a private macOS function; if a macOS version does not have it, the window says so.

### Sleep when idle

Turn it on when the Mac has a long job to finish with the lid closed: an AI coding agent such as Claude Code or Codex, a build, a video render. When the job is done, the mode ends. With the lid closed, the Mac then goes to sleep; with the lid open, the usual macOS sleep settings apply.

Each minute the helper looks for four signs of work:

- the processor load, averaged over the minute, is above about 1.5 cores;
- a program asks macOS not to sleep, as the `caffeinate` command does;
- programs started by an app from [Watched apps](#watched-apps) used the processor;
- the keyboard, mouse or trackpad was used.

A minute with none of them is a quiet minute. When the chosen number of quiet minutes is reached, the mode ends. A sleep request, work in a watched app or input starts the count over. A short burst of load only holds the count where it is; load that lasts three minutes in a row starts it over.

Not counted: network and disk activity by itself, so a download keeps the Mac awake only if the program downloading asks macOS not to sleep, as Safari does; sleep requests from the services of macOS itself; a program that has stopped and is waiting for your answer.

While the mode is on, the row in Settings shows what is keeping the Mac awake or how many quiet minutes have been counted.

Sleep when idle applies to one session. When Run with Lid Closed turns off, for any reason, the setting turns itself off too, so the next session keeps the Mac awake until you turn it on again.

If a tool does not ask macOS to stay awake and uses little processor time, LidAwake cannot tell that it is working. Start it through `caffeinate`, which holds a sleep request until the command exits:

```sh
caffeinate -i make release
```

### Watched apps

A coding agent in an editor thinks on a server and barely uses the processor, so on its own it can look idle. Watched apps in Settings fixes that: choose the editor or terminal you run it in. When a program that app started, together with the programs it started in turn, uses more than 0.5 seconds of processor time in a minute, LidAwake counts that minute as work; a program that only waits does not. The app's own processes, its windows included, are not counted as its work; typing or clicking in it counts as keyboard and mouse use, as in any other app. The window lists the apps that are open now and the watched apps that are not, and marks the ones whose started programs are working.

<p align="center">
  <img src="docs/images/watched-apps.png" width="472" alt="The Watched apps window: Code is watched and its started programs are working; Dia, Finder and Spark are open and not watched">
</p>

The first time Sleep when idle is on and the list has an app, in either order, Turn off after is set to 4 hours if it is off, so a stuck app can't keep the Mac awake forever; if a mode is running, this happens when it ends. This happens once, until the list is emptied, and not when Sleep when idle is on only for a session started by Wake at or for a list kept from a version before 1.2.0. You can change it in Settings.

<p align="center">
  <img src="docs/images/settings-blue.png" width="349" alt="The LidAwake window in Run with Lid Closed with the Safety settings expanded and the Blue accent">
  <img src="docs/images/settings-amber.png" width="359" alt="The LidAwake window in dark mode in Run with Lid Closed with Safety and Sleep and Wake expanded and the Amber accent">
</p>

A closed laptop in a bag cools poorly. The protections reduce the risk; they do not remove it. The thermal protection reacts only to what macOS itself reports as overheating: in tests on a MacBook Air (M1) under full CPU load, the system reported a nominal thermal state throughout, so this protection has never been seen to trip.

### Watching a movie on an external display

To keep a movie playing on a TV or monitor with the lid closed, connect power, choose Run with Lid Closed, and turn off Lock screen when the lid closes and Sleep when idle first: a locked screen would cover the movie, and a video player does not count as work for Sleep when idle. If macOS switches the external display to another desktop when the lid closes, turn off Automatically rearrange Spaces based on most recent use in System Settings > Desktop & Dock. LidAwake Pro has a Movie on a TV mode that does this setup by itself.

## Wake at

Closed the Mac for the night, but need it in the morning for a scheduled job? Turn on Wake at in Settings and choose the time. Every day at that time the Mac wakes up, and if it is on power, LidAwake turns on Run with Lid Closed with Sleep when idle for that session: the Mac keeps running while the work goes on and goes back to sleep when it is done.

- On battery, the mode is not turned on and the Mac goes back to sleep. With the lid closed, macOS wakes a Mac on battery only briefly and does not tell apps about it, so the activity log shows the missed wake the next time the Mac wakes up.
- The mode is turned on only after a wake at the chosen time, and only when Off is selected. If the Mac is already awake at that time, nothing changes.
- LidAwake must be running. If it is not, the Mac wakes up and goes back to sleep.
- The helper schedules the next two wakes with macOS; `pmset -g sched` lists them under `com.vladimirpodgornyi.LidAwake.helper`. Turning Wake at off, or unregistering the helper, removes them.

## Activity log

Activity log in Settings opens a window with what happened and when: a mode was turned on or off and why, the session was paused on battery and resumed, the Mac went to sleep and woke up, the Mac woke up on schedule or missed a scheduled wake. With Sleep when idle on, it also shows what kept the Mac awake (a program, a watched app whose started programs are working, processor load with the busiest process, or the keyboard and mouse) and when the quiet minutes started to count.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/activity-log-dark.png">
    <img src="docs/images/activity-log-light.png" width="466" alt="The Activity log window with modes turned on and off">
  </picture>
</p>

The log keeps the last 200 events in a file on this Mac, `~/Library/Application Support/com.vladimirpodgornyi.LidAwake/activity-log.json`, readable only by your user account. It is never sent anywhere. Clear in the log window empties it.

## Automatic logout

macOS can log you out after a period of inactivity. The setting is in System Settings > Privacy & Security > Advanced… > Log out automatically after inactivity; the Advanced… button is at the bottom of Privacy & Security. Logging out quits all apps, LidAwake included, so the mode ends with the session. LidAwake only reads this setting; it does not change it or work around it.

When the setting is on and Keep Screen On or Run with Lid Closed is selected, the window shows macOS will log you out with the delay, the path to the switch and a button that opens the Advanced… window of Privacy & Security directly (on macOS 26; on other versions it may open Privacy & Security itself). The warning is not shown when Turn off after is on and set no longer than the logout delay, because the timer ends the mode first. The warning can be dismissed with its close button; it comes back only if the logout delay is set shorter than it was when dismissed. The setting is read again each time the window opens and whenever the mode changes.

To see what LidAwake reads:

```sh
/Applications/LidAwake.app/Contents/MacOS/LidAwake --auto-logout-status
```

It prints `auto-logout=` followed by the delay in seconds, or `auto-logout=off`.

## LidAwake Pro

The code here stays free and open source. From 1.4.0 the app in Releases has the Pro features, which turn on with a license key:

- **Movie on a TV.** Close the lid and the movie keeps playing on a TV or monitor, by cable or AirPlay; LidAwake brings the player back to the external display by itself.
- **Waits for downloads.** With Sleep when idle on, the Mac stays awake while a large file downloads and sleeps when the download is done.
- **Waits for video exports.** With Sleep when idle on, the Mac stays awake while a video renders and sleeps when the export is done.
- **In a Bag.** One switch for a closed Mac in a bag: it stops at the first sign of heat, at 40% battery and after the time you set (1 to 4 hours), and these protections can't be weakened.
- **Stay Online.** The screen stays on, and Teams, Slack and Discord keep showing you as online for 1 to 4 hours.
- **Bag Guard.** In Off, puts the Mac back to sleep when something keeps it awake with the lid closed on battery.

The key is sold at [erstgebaut.de/lidawake](https://erstgebaut.de/lidawake/).

## Install

1. Download the DMG from the [latest release](https://github.com/Vladimir-Podgornyi/LidAwake/releases/latest).
2. Drag LidAwake to Applications.
3. Open LidAwake from Applications. Its icon appears in the menu bar.

Or install it with [Homebrew](https://brew.sh):

```sh
brew install --cask vladimir-podgornyi/tap/lidawake
```

Then open LidAwake from Applications.

Launch at login is on by default and is set up on the first launch from Applications. After login the app starts in Off and does not turn a mode on by itself.

The first time you choose Run with Lid Closed, LidAwake registers its helper and asks you to allow it once in System Settings > General > Login Items & Extensions. No password is asked. The window has a button that opens that section. If you allow LidAwake within five minutes, the mode turns on by itself; otherwise choose Run with Lid Closed again. The helper is installed only when the app is in the Applications folder.

Requirements:

- macOS 13 or later.
- A Mac with Apple silicon. For Intel Macs there is a test build in a pre-release on the [Releases](https://github.com/Vladimir-Podgornyi/LidAwake/releases) page; an official Intel build will come later.

LidAwake is developed and tested on a MacBook Air (M1) with macOS 26. Version 1.1.0 was also checked on macOS 13.6 in a virtual machine: the app starts and Run with Lid Closed turns on with the helper. Closing the lid cannot be tested in a virtual machine, and macOS 14 and 15 have not been tested. The Glass appearance is available only on macOS 26 and later.

## Updates

Once a day the Apple silicon build reads one small file from this repository, [`update.json`](update.json), at `https://raw.githubusercontent.com/Vladimir-Podgornyi/LidAwake/main/update.json`. It holds the number of the latest version and, sometimes, an offer for LidAwake Pro:

```json
{"version": "1.2.0",
 "offer": {"percent": 20, "price": "9.99", "sale": "7.99",
           "until": "2026-12-03", "url": "https://buy.polar.sh/..."}}
```

`offer` is optional. From the file the app reads only the version number and, when present, the discount in percent, the old and new price in euros, the last day of the offer and the payment link. The link is accepted only on `buy.polar.sh` or `erstgebaut.de`; an offer that fails any check is ignored. All words in the window come from the app itself, never from the file. While an offer runs, until the end of its last day in your time zone, the LidAwake Pro card under the mode cards and the What's new window show the discount; it is kept until then, so it stays visible offline, and is removed when a later file has no offer. The reply may be at most 4 KB and redirects are not followed.

If the file cannot be read, the app asks `github.com` for the number of the latest release, and if that gives no answer the app can use, `api.github.com`; these replies carry no offer. The Intel build skips the file and the offers: it asks `github.com`, sends a second request to see whether that release has an Intel disk image, and falls back to `api.github.com`. The requests carry no data about you or your Mac; their User-Agent contains only the app version. Nothing is downloaded. If a newer version exists, the window shows Update available with a Download button that opens the releases page. A failed check is silent.

The check is turned off with the Check for updates toggle in Settings; when it is off, no requests are made and no offer is shown. Updates are installed by hand: download the new DMG, choose Quit LidAwake, and drag LidAwake over the old copy in Applications. Finder does not replace the app while it is running.

If LidAwake was installed with Homebrew, update it with:

```sh
brew upgrade --cask lidawake
```

Homebrew quits LidAwake and unregisters its helper before replacing the app. LidAwake registers the helper again the next time you choose Run with Lid Closed.

Under the mode cards the window shows a LidAwake Pro card. Clicking it opens erstgebaut.de/lidawake in the browser, or the payment link of a running offer; the app makes no request for it.

LidAwake makes no other network requests and contains no analytics. The helper does not use the network.

## How it works

Run with Lid Closed sets the system flag `SleepDisabled` (`pmset -a disablesleep 1`). A privileged helper, a launchd daemon that runs as root, sets and clears it.

- **Lease.** The helper keeps the flag only while the app keeps renewing the session: the app renews every 30 seconds, and the lease lasts two minutes of awake time. If the renewals stop, the helper clears the flag and normal sleep returns. Quitting LidAwake turns the mode off first.
- **Leftovers.** The system starts the helper at boot and after a crash. On start it clears a flag that it set earlier and, if that fails, retries every 30 seconds. With nothing to do it exits after two minutes. When the app starts, it also ends a session left over from its previous run.
- **Signature check.** The helper accepts connections only from LidAwake signed with the developer's Developer ID, and the app talks only to a helper signed the same way. Another program cannot change the flag through the helper.
- **Someone else's flag.** If `SleepDisabled` was set by another program, LidAwake does not clear it. The helper records the flags it sets in `/Library/Application Support/com.vladimirpodgornyi.LidAwake`. If the other program clears its flag during a LidAwake session, the helper sets the flag again and treats it as its own.

Keep Screen On does not use the helper. It holds a power assertion that prevents idle display sleep, as `caffeinate -d` does.

## If the Mac does not sleep

Check the flag:

```sh
pmset -g | grep SleepDisabled
```

`SleepDisabled 1` means sleep is disabled. `SleepDisabled 0` or no such line means it is not.

To clear the flag by hand, first set LidAwake to Off or quit it, otherwise the helper sets the flag again on the next renewal. Then run:

```sh
sudo pmset -a disablesleep 0
```

This also clears a flag that another program has set.

If Sleep when idle ended while a program was asking the Mac to stay awake, the helper may have failed to read the sleep requests. It writes these failures to the system log, with the code macOS returned:

```sh
/usr/bin/log show --last 1d --predicate 'subsystem == "com.vladimirpodgornyi.LidAwake.helper"'
```

## Uninstall

If LidAwake was installed with Homebrew, first turn off Launch at login in Settings, then run:

```sh
brew uninstall --cask lidawake
```

This quits LidAwake, which turns the mode off, runs `LidAwake --uninstall-helper` to unregister the helper and remove the wakes it scheduled, and removes LidAwake from Applications. With `--zap` it also moves the settings file `~/Library/Preferences/com.vladimirpodgornyi.LidAwake.plist` to the Trash. The activity log in `~/Library/Application Support/com.vladimirpodgornyi.LidAwake` and the helper's folder in `/Library/Application Support` are left in place; remove them with the commands in step 5 below.

Without Homebrew:

The helper's launchd job is registered from inside the app bundle, so remove it before deleting the app.

1. In the LidAwake window, choose Off, open Settings and turn off Launch at login.
2. Choose Quit LidAwake.
3. Unregister the helper:

   ```sh
   /Applications/LidAwake.app/Contents/MacOS/LidAwake --uninstall-helper
   ```

   The command prints the helper state and exits. It also removes the wakes scheduled for Wake at.
4. Move LidAwake from Applications to the Trash.
5. Optionally, remove the settings, the activity log and the helper's folder:

   ```sh
   defaults delete com.vladimirpodgornyi.LidAwake
   rm -r "$HOME/Library/Application Support/com.vladimirpodgornyi.LidAwake"
   sudo rm -r "/Library/Application Support/com.vladimirpodgornyi.LidAwake"
   ```

## Build from source

You need macOS and Xcode; the scripts call `swift build`, `xcrun actool` and `codesign`. The project is a Swift package without an Xcode project file.

```sh
scripts/build-app.sh                # builds build/LidAwake.app
ARCH=x86_64 scripts/build-app.sh    # builds an Intel app in build/x86_64/LidAwake.app
scripts/install-app.sh              # quits a running LidAwake and copies the app to /Applications
scripts/check-localizations.sh      # checks that every interface string exists in all ten languages
```

`build-app.sh` signs with a Developer ID Application certificate of team `ZW984867UC` from the keychain, or with the identity in `SIGN_IDENTITY`. Without such a certificate it signs ad hoc and prints a warning that the privileged helper will not work in this build. The app and the helper accept each other only with a Developer ID signature of that team. Run with Lid Closed has not been tested in a build signed any other way.

`build-app.sh` builds for Apple silicon (`ARCH=arm64`, the default) or for Intel (`ARCH=x86_64`), never both in one app, and stops if a binary has another architecture.

`scripts/release.sh` builds, notarizes and packs the DMG for a release; with `ARCH=x86_64` it makes `LidAwake-<version>-intel.dmg`. It needs the Developer ID certificate of that team and a `notarytool` keychain profile.

## Languages

The interface is in English, German, Russian, Simplified Chinese, Japanese, French, Spanish, Brazilian Portuguese, Korean and Italian. The language follows the system settings. To use another of these languages for this app only, choose LidAwake in System Settings > General > Language & Region > Applications and select the language.

Korean translation reviewed by Moon.

## License

[MIT](LICENSE)
