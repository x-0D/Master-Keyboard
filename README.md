# Master Keyboard for Bazzite and SteamOS

Master Keyboard redesigns Steam’s on-screen keyboard for **Bazzite and SteamOS Gaming Mode**. The Decky Loader plugin adds function keys, text editing shortcuts, controller feedback and customizable keyboard themes for handheld play.

[**Download the latest release for Decky Loader**](https://github.com/soullegacyvn-ux/Master-Keyboard/releases/latest)
· [See the keyboard in use](#see-the-keyboard-in-use)

![Master Keyboard poster showing cropped keycaps from Jade Enamel, Wukong, RTC-86, RTR-85 and Cyber Alloy](master-keyboard.png)

## What’s inside

- **Fn and navigation.** Reach F1–F12, Escape, Home, End, Page Up, Page Down and the four arrow keys from the on-screen keyboard.
- **Text editing.** Select all, cut, copy, paste, undo and redo with dedicated buttons. Tap Ctrl or Alt to hold it for a shortcut.
- **Typing preview.** See the text you’re typing above the keyboard, with Space gestures for moving the cursor and selecting text.
- **Split Keyboard.** Bring the keys within reach of both thumbs in Gaming Mode.
- **Key press effects.** Choose RGB Flash, RGB Underglow, Spring, Spark or Edge Wave under **Layout & feedback → Key press effect**. With full motion, RGB Underglow sends a line of color beneath nearby keys in the same row. Edge Wave reaches neighboring keys on four sides. Saved Ripple and Glow selections move to RGB Flash and RGB Underglow, respectively. Select Standard for Steam's usual press feedback. When Steam requests reduced motion, effects fade in place unless **Full effect motion** is enabled.
- **Visible controller feedback.** A filled focus color shows your selected key. Pressed and held keys sink and darken.
- **Custom appearance and sound.** Adjust the keyboard height, theme colors, background opacity, focus color and typing sound.

Everything above is included free of charge — there are no paid features, trials, license keys or unlockable content.

## See the keyboard in use

### Split Keyboard

Switch between Full and Split with the layout icon beside Typing Preview. The Split layout puts two groups of keys at the screen edges and keeps Space within reach on either side. Use **Decky → Master Keyboard → Typing shortcuts → Split keyboard** to choose your starting layout.

![Master Keyboard Split layout with a gap in the center and a Space key on each side](docs/features/split-keyboard.svg)

### Space gestures

In Gaming Mode, open **Decky → Master Keyboard → Layout & feedback** and turn on **Typing preview**. The **Preview on/off** button at the upper left of the keyboard also controls whether the gestures are available.

![Swipe horizontally on Space to move the cursor within your text. Tap Space to type one space.](docs/features/space-swipe.png)

![Hold Shift with one finger and swipe Space with the other to select text. Copy it, cut it from Fn, delete it with Backspace, or type to replace it.](docs/features/text-selection.png)

### Fn and editing shortcuts

Tap **Fn** to reveal **F1–F12**, navigation and editing commands. **Copy** and **Paste** are also available on the main layout.

![The Fn layer adds function keys, Home, End, Page Up and Page Down, plus Cut, Copy, Paste, Undo and Redo.](docs/features/fn-shortcuts.png)

## Install on Bazzite or SteamOS

### 1. Set up Decky Loader

If Decky is already installed, skip to the next section.

- **Bazzite** — Switch to Desktop Mode, open a terminal, and run `ujust setup-decky`. Follow the installer and return to Gaming Mode. [Bazzite Decky setup guide](https://docs.bazzite.gg/Handheld_and_HTPC_edition/Handheld_Wiki/)
- **SteamOS** — Switch to Desktop Mode and download the official Decky installer. Move `decky_installer.desktop` to your desktop, open it, and choose **Latest Release** when prompted. Then select **Return to Gaming Mode**. [Decky Loader installation guide](https://github.com/SteamDeckHomebrew/decky-loader#-installation)

### 2. Install Master Keyboard

1. In Desktop Mode, download the Master Keyboard install ZIP from [GitHub Releases](https://github.com/soullegacyvn-ux/Master-Keyboard/releases/latest) to **Downloads** and leave it zipped.
2. Return to Gaming Mode. Open the Quick Access Menu (**…**) and select the **Decky** plug icon.
3. Select the **Settings** gear. Under **General**, turn on **Developer mode**.
4. Open **Developer**, choose **Install Plugin from ZIP File**, select the downloaded ZIP, and confirm the installation.

After installation, open **Master Keyboard** in Decky, turn on **Enabled**, and select one of the included themes. Open Steam’s on-screen keyboard to try it.

### Update Master Keyboard

On **v1.2.0 or later**, open **Decky → Master Keyboard → Check for updates**. When a release is available, choose **Install update** and confirm in Decky.

For versions before v1.2.0, install the latest ZIP over your current copy. Your saved settings carry over.

To add Master Browser, open the Master Keyboard panel and select **Install Master Browser**. Decky installs the companion from its verified release ZIP.

If you use another Steam keyboard theme in CSS Loader, disable it before enabling Master Keyboard.

## Themes

Master Keyboard includes six ready-to-use themes: Industrial Gray, Translucent, Machined Alloy, Studio, Pastel Plush and Spectrum RGB. Every feature works with every included theme.

## Source and verification

The Decky client source, dependency lockfile, and third-party notices are here. See [Build and verify](BUILD.md) for instructions to reproduce the frontend and review what the plugin accesses.

## Feedback

To report an issue, include your handheld model, OS, Steam client channel, Decky version and the selected theme.

Master Keyboard’s interface and theme designs are copyright Vincent. Bundled third-party assets and dependencies retain their respective licenses. See `assets/ASSET-SOURCES.txt` inside the install ZIP.
