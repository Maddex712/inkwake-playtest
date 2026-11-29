# Inkwake beta

![The Inkwake title screen: the harbour of Saltmark among green islands](screenshots/title.jpg)

Inkwake is a cozy cartography roguelite. You sail a small boat into waters nobody has charted, ink the coastlines as you find them, and get home before the rations run out.

This is the beta. Thank you for trying it.

## In the game

![Sailing the Quiet Shallows, with the route home dotted in red ink](screenshots/sailing.jpg)

| | |
|---|---|
| ![Charting Saltmarsh Isle while a line is out for fish](screenshots/fishing.jpg) | ![An encounter at sea: the fishing fleet](screenshots/encounter.jpg) |
| Chart islands, fill the codex and cast a line between legs | Every voyage brings people and trouble to decide on |
| ![The Pale Expanse, a cold water of ice floes and grey rock](screenshots/pale-expanse.jpg) | ![The captain's book: choose a water, a difficulty and a contract](screenshots/captains-book.jpg) |
| Six waters to unlock, from warm shallows to the Pale Expanse | The captain's book: pick a water, a difficulty and a contract |

![The chandlery, where renown buys new colours for the land and paint for the boat](screenshots/chandlery.jpg)

## Download

Get the latest files from **[Releases](../../releases/latest)**:

- **Windows 10 or 11:** `Inkwake-playtest-win.zip`
- **Mac with Apple Silicon (M1 or newer):** `Inkwake-playtest-mac-apple-silicon.zip`
- **Mac with an Intel chip:** `Inkwake-playtest-mac-intel.zip`
- **Linux or Steam Deck:** `Inkwake-playtest-linux.tar.gz`

Not sure which Mac you have? Open the Apple menu and choose **About This Mac**. It says **Chip: Apple M…** or **Processor: Intel**.

## Windows

1. Unzip the file anywhere, for example your Desktop.
2. Open the `Inkwake` folder and run `Inkwake.exe`.
3. Windows may show "Windows protected your PC", because the game isn't signed yet. Click **More info**, then **Run anyway**.

Steam doesn't need to be running. F11 or Alt+Enter switches fullscreen.

## Mac

1. Download the zip for your Mac. Safari unzips it for you; otherwise double-click it.
2. Drag `Inkwake` into your **Applications** folder.
3. The game isn't signed by Apple yet, so macOS will refuse to open it and may call it damaged. It isn't. Open **Terminal** (in Applications, then Utilities), paste this line and press Return:

   ```sh
   xattr -cr /Applications/Inkwake.app && codesign --force --deep --sign - /Applications/Inkwake.app
   ```

4. Open Inkwake from Applications. You only need step 3 once per download.

Needs macOS 11 or newer. Steam doesn't need to be running. The green window button or Ctrl+Cmd+F switches fullscreen.

## Steam Deck

1. Hold the power button and choose **Switch to Desktop**.
2. Download the `.tar.gz`, right-click it and choose **Extract Here**.
3. In Steam, choose **Games**, then **Add a Non-Steam Game to My Library**, then **Browse**. Set the file filter to "All files" and pick `Inkwake/inkwake.sh`.
4. Go back to Gaming Mode and start Inkwake from your library. It opens fullscreen.

## Linux

```sh
tar -xzf Inkwake-playtest-linux.tar.gz
./Inkwake/inkwake.sh
```

## Controls

Mouse and keyboard, or any gamepad. The first voyage is a tutorial that walks you through everything.

## Saves

Your progress stays on your computer and carries over to newer beta builds.

## Feedback

Tell me anything: where you got stuck, what felt slow, what you kept coming back for, and any bugs, along with what you were doing at the time. Screenshots help a lot.
