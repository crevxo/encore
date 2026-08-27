# Encore

A macro recorder for macOS. Record what you do once, replay it as many times as
you like. It also repeats one key or click on an interval
without recording anything.

## The two modes

**Repeat:** Pick a key or mouse button, set how often it fires, press the play
hotkey. Interval, a random amount of variation, and how long each press is held
are all adjustable.

**Record:** Press the record hotkey, do the thing, press it again to stop.
Encore captures keystrokes, clicks and scrolling, and optionally mouse
movement. Play it back at normal speed, faster or slower, once or on a loop.

Recordings save to a library. Double-click a row to load it.

## Hotkeys

Four: record, play, stop and repeat. They work anywhere, including full-screen
games, which is the point of having them. Click a key in settings, then press
the one you want; Delete clears it, Esc cancels.

## Permissions

Accessibility, because Encore types and clicks on your behalf and listens for
hotkeys while other apps are in front. It shows a banner with an **Allow…**
button until that's granted.

## Installing

Download the zip from the [**Releases page**](../../releases/latest), unzip it,
and drag **Encore.app** into your Applications folder.

macOS will then refuse to open it, most likely claiming the app **"is damaged
and can't be opened."** It isn't damaged. That is what macOS says about any app
not signed with a paid Apple developer certificate. To clear it, run this once
in Terminal:

```
xattr -dr com.apple.quarantine /Applications/Encore.app
```

That removes the "downloaded from the internet" flag. It's a standard macOS
command and worth looking up rather than taking my word for it. After that the
app opens normally for good.

**Apple silicon only** (M1/M2/M3/M4). It will not run on an Intel Mac.

## Updates

Encore checks this repository for updates when it opens. It asks before
downloading or installing anything.

## Source

The source is in a private repo. This one holds the builds.

## Bugs

Open an [issue](../../issues). This has run mostly on my own Mac, so real
reports are useful.
