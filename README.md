# macOS Audio Output Toggle Shortcut

This guide describes how to set up a single keyboard shortcut on macOS to toggle the system audio output between two specific devices (for example, `Mac mini Speakers` and `Scarlett 4i4 USB`).

## Prerequisites

- macOS with the Shortcuts app installed (standard on recent macOS versions).
- Homebrew installed.
- Two audio output devices you want to toggle between (names as shown in macOS sound settings).

## 1. Install `SwitchAudioSource`

1. Install the command-line tool via Homebrew:
   ```bash
   brew install switchaudio-osx
   ```
2. Verify it is available:
   ```bash
   SwitchAudioSource -h
   ```

## 2. Identify your audio output device names

1. List all available audio output devices:
   ```bash
   SwitchAudioSource -a -t output
   ```
2. Note the exact names of the two devices you want to toggle between. For example:
   - `Mac mini Speakers`
   - `Scarlett 4i4 USB`

These names must match exactly (including spaces and capitalization).

## 3. Create the toggle shell script

1. Create a directory for custom scripts if you do not already have one:
   ```bash
   mkdir -p ~/bin
   ```
2. Create the script file `~/bin/toggle_audio.sh` with the following contents (update device names if yours differ):
   ```bash
   #!/bin/zsh

   DEV1="Mac mini Speakers"
   DEV2="Scarlett 4i4 USB"

   # Adjust this path if Homebrew is installed somewhere else
   SWITCH="/opt/homebrew/bin/SwitchAudioSource"

   CURRENT=$("$SWITCH" -c -t output)

   if [ "$CURRENT" = "$DEV1" ]; then
     "$SWITCH" -t output -s "$DEV2"
   else
     "$SWITCH" -t output -s "$DEV1"
   fi
   ```
3. Make the script executable:
   ```bash
   chmod +x ~/bin/toggle_audio.sh
   ```

## 4. Test the script from Terminal

Run the script manually to confirm it toggles between the two devices:

```bash
~/bin/toggle_audio.sh
```

Each execution should flip the default output between `Mac mini Speakers` and `Scarlett 4i4 USB`.

## 5. Create a macOS Shortcut that runs the script

1. Open the **Shortcuts** app on macOS.
2. Click the **+** button to create a new shortcut.
3. Name it something like `Toggle Audio Output`.
4. In the shortcut editor, search for **Run Shell Script** and add that action.
5. Configure the action:
   - **Shell**: `/bin/zsh`
   - **Input**: `None`
6. In the script box, enter:
   ```bash
   export PATH="/opt/homebrew/bin:$PATH"
   ~/bin/toggle_audio.sh
   ```

## 6. Assign a global keyboard shortcut

1. With the shortcut editor open, click the small **info (i)** button in the top-right of the shortcut window to open the details panel.
2. In the details panel, locate the **Add Keyboard Shortcut** field/button.
3. Click it, then press the key combination you want to use (for example, `Control` + `Option` + `Command` + `A`).
4. Press **Return** to confirm.

Now, pressing that key combination anywhere in macOS will run the shortcut, which in turn executes the shell script and toggles the audio output between your two selected devices.

## 7. Optional: Menu bar access

If you also want to trigger the toggle from the menu bar:

1. In the shortcut details panel, enable the option to show the shortcut in the **Menu Bar**.
2. Use the Shortcuts icon in the menu bar to run `Toggle Audio Output` when needed.

## 8. Porting to another Mac

To recreate this setup on another machine:

1. Install Homebrew (if not installed).
2. Install `switchaudio-osx`:
   ```bash
   brew install switchaudio-osx
   ```
3. Copy `~/bin/toggle_audio.sh` to the same location on the new Mac (update device names if necessary).
4. Make sure it is executable:
   ```bash
   chmod +x ~/bin/toggle_audio.sh
   ```
5. Import or recreate the `Toggle Audio Output` shortcut in the Shortcuts app.
6. Reassign your preferred keyboard shortcut in the shortcut details.

Once these steps are complete, the same keyboard shortcut will toggle audio output between your chosen devices on the new machine.