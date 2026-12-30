# Noir

**A black and grey glass desktop for Windows 11.** Noir swaps the Windows taskbar for a thin glass bar, puts a small island at the top of the screen for music and timers, and tidies the desktop away when you leave.

You can try it first without changing anything, and quitting brings your old taskbar back.

![A dark desktop with Noir: a thin glass bar along the bottom, and an island at the top showing a song and the calendar](docs/desktop.jpg)

### [Download Noir.zip](https://github.com/shaashhh/Noir/raw/main/Noir.zip)

For Windows 11 on a 64-bit Intel or AMD PC. Also available: [the setup guide as a PDF](docs/Noir-setup-guide.pdf).

**Contents:** [Features](#features) · [Set it up](#set-it-up) · [Make it yours](#make-it-yours) · [Shortcuts](#shortcuts) · [Going back to normal](#going-back-to-normal) · [If something's off](#if-somethings-off) · [Your data](#what-it-does-with-your-data) · [Credits and licence](#credits-and-licence)

## Features

**The bar**
- Thin, centred glass bar with your apps, memory, processor, Wi-Fi, sound, battery and clock
- Floats on the desktop, and becomes one see-through strip over full-size windows
- A small arrow in the corner puts it away and brings it back
- App icons in black and white, or in their original colours
- A separate icon for each Chrome, Edge or Brave profile
- Adjustable thickness, icon size and sections you can drag around

**The island**
- Sits at the top of the screen, and only while something is going on
- Shows music, timers, calls, downloads, volume, your next event and headphone battery
- Point at it to open the player and calendar

**The home panel**
- Music player, focus timer, to-do list, calendar and notifications in one place
- Keeps the last things you copied, ready to use again

**Windows and search**
- Alt + Tab in 3D: cover flow, a flip-through stack, or a plain grid
- Its own Start menu, with search for apps, files, settings and sums
- Quick settings for Wi-Fi, Bluetooth, sound for each app, brightness and power

**When you walk away**
- After a minute your icons fade, and the day, clock, calendar and to-dos appear on a soft dark background
- Move the mouse and everything is back where it was
- A matching lock screen with the day and a calendar

**Looks**
- Four palettes: Noir, Graphite, Smoke and Silver
- Make your own in a small text file. Changes show as soon as you save
- Glass behind File Explorer, Settings and right-click menus

![The home panel in all four palettes: Noir, Graphite, Smoke and Silver](docs/palettes.jpg)

## Set it up

> [!NOTE]
> Noir is a small personal project. It's new, lightly tested, and not signed by a company, so Windows will warn you about it. Start with the trial in step 2.

### 1. Unzip it somewhere it can stay

1. Right-click `Noir.zip` and choose **Extract All**.
2. Type `C:\Noir` as the place, then press **Extract**.
3. Open the **Noir** folder inside.

Don't start it from inside the zip, and don't move the folder later. These are the files you'll use:

| File | What it does |
| --- | --- |
| **1 Try it** | Runs next to your normal taskbar |
| **2 Start** | The real thing: replaces the taskbar |
| **3 Quit** | Switches Noir off, and your taskbar returns |
| **4 Bring my taskbar back** | Only if it ever goes missing |
| **5 Remove** | Clears Noir from your PC |

### 2. Double-click "1 Try it"

If a small window asks, press **Run**. On the blue screen, press **More info**, then **Run anyway**.

Click through the short welcome: pick a colour, and leave **Start with Windows** off for now.

<img src="docs/welcome.jpg" width="520" alt="The welcome screen, asking for a palette and where the bar should go">

### 3. Have a look around

- Click the **greeting** on the bar. Music, a focus timer, to-dos and your calendar open.
- Play a song, then point at the **island** at the top.
- Click the **Wi-Fi and battery** part for quick settings.

The trial leaves your keys, taskbar and lock screen alone, so the shortcuts don't work yet.

<img src="docs/home.jpg" width="330" alt="The home panel with music, a focus timer, copied things and the calendar">

### 4. Like it? Switch over

Double-click **3 Quit**, then **2 Start**. The Windows taskbar hides and Noir takes its place.

To have it there every time you turn your PC on, go to **Settings → General** and switch on **Start with Windows**.

<img src="docs/island.jpg" width="520" alt="The island at the top of the screen, small, with a cover and a sound wave">

## Make it yours

Right-click an empty part of the bar and choose **Settings**. Changes show straight away.

![Noir's settings, open on the Appearance page with the palettes and icon colours](docs/settings.jpg)

| To change | Go to |
| --- | --- |
| Your name | General → What to call you. Until then it uses your Windows name |
| Colours | Appearance → Palette, or Your own palettes to make one |
| Icons | Appearance → App icons |
| The bar | Bar → Thickness, and switches for what's on it |
| Weather | Weather and accounts → Town. There's no weather until you pick one |
| Idle screen | Appearance → Idle after |
| Lock screen | Appearance → On the lock screen, too |

The lock screen only works while Windows is set to show a **Picture** there: Windows Settings → Personalisation → Lock screen. Quitting Noir brings your own picture back.

![The lock screen: the weekday in large letters above a calendar, on a soft dark background](docs/lock-screen.jpg)

## Shortcuts

| Keys | What they do |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>A</kbd> | Hide everything, or bring it all back |
| <kbd>Win</kbd> | Start menu and search |
| <kbd>Alt</kbd> + <kbd>Tab</kbd> | Flip through your windows in 3D |
| <kbd>Win</kbd> + <kbd>A</kbd> | Wi-Fi, Bluetooth, sound and brightness |
| <kbd>Win</kbd> + <kbd>V</kbd> | Everything you copied lately |
| <kbd>Win</kbd> + <kbd>1</kbd>…<kbd>9</kbd> | Open or switch to an app on the bar |
| Right-click an app | Pin it, unpin it, or close it |

Over a full-size window the bar becomes a see-through strip, and the arrow in the corner puts it away:

![The bar lying over a maximised window, with a small arrow pointing down in the corner](docs/arrow-shown.jpg)

The arrow stays, so you can bring the bar back:

![The same window without the bar; only the arrow is left, pointing up](docs/arrow-hidden.jpg)

This is what you see after a minute away:

![The idle screen: the weekday in large letters, the time, a calendar and to-dos on a soft dark background](docs/idle.jpg)

## Going back to normal

- **Switch it off:** double-click **3 Quit**. Your taskbar and your own lock screen picture come back.
- **Remove it for good:** double-click **5 Remove**, then delete the `C:\Noir` folder. To erase your Noir settings too, press <kbd>Win</kbd> + <kbd>R</kbd>, type `%LOCALAPPDATA%` and delete the `Noir` folder there.
- **Get a newer version:** double-click **3 Quit**, extract the new zip over the old folder, then **2 Start**. Your settings stay.

## If something's off

| Problem | Try this |
| --- | --- |
| There's no **Run anyway** button | Smart App Control is on. It blocks every unsigned app and [can't make an exception for one](https://support.microsoft.com/windows/smart-app-control-faq-285ea03d-fa88-4d56-882e-6698afdb7003). Turning it off lowers protection for all your apps, so skipping Noir is a fair choice |
| My taskbar is gone | Double-click **4 Bring my taskbar back** |
| The bar covers the bottom of my window | Use the arrow, or switch on Settings → Bar → Keep space for the bar |
| An app vanished from the bar | It was hidden, not unpinned. Settings → Bar, at the very bottom: Show again |
| Alt + A clashes with another app | Pick other keys, or Off, under Settings → Shortcuts |
| The glass looks flat | Windows' energy saver turns see-through effects off. Also check Windows Settings → Personalisation → Colours → Transparency effects |
| It feels slow with a moving wallpaper | Settings → Appearance → Background: choose Wallpaper instead of Live |
| I get no message pop-ups from Noir | That's on purpose. Windows still shows its own. To change it, open Settings → Notifications |

## What it does with your data

- There's no account and no tracking. Your to-dos, settings and copied text stay on your PC.
- Noir remembers what you copy, so that Win + V works. You can switch that off under Settings → Privacy.
- It listens for its shortcut keys, as any app with shortcuts does.
- It goes online only for things you set up yourself, such as weather or a calendar link. It never updates by itself.

## Credits and licence

Noir is built on [Smooth](https://github.com/fursonek/smooth) by fursonek, with parts from [Windows All-in-One Utility](https://github.com/rafatahmed210907/desktopsoftware-claude). Like Smooth, it's free software under the [GPL-3.0](LICENSE).

The pictures are previews with sample content, so icons and lettering look slightly different on your PC. Not connected with Microsoft.
