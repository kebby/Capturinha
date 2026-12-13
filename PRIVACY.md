# Privacy Policy

Capturinha is a local screen and audio recording tool for Windows. It does not collect, transmit, or share any personal data.

## What Capturinha accesses

- **Screen content:** Capturinha captures the image of the selected display using the Windows Desktop Duplication API while a recording is active.
- **System audio:** If audio capture is enabled, Capturinha records the audio played through the selected output device (WASAPI loopback). It does **not** access microphones or other input devices.
- **Global hotkey:** Capturinha registers the global hotkey Win+F9 to start and stop recordings. It does not log keystrokes.

## Where data is stored

- **Recordings** are written only to the output folder configured in the app (by default the user's *Videos* folder).
- **Settings** are stored in a local `config.json` file in the application's working directory.

Nothing leaves your computer unless you move or share the files yourself.

## What Capturinha does not do

- No telemetry, analytics, or crash reporting
- No network connections and no online accounts
- No data shared with third parties

## Deleting your data

Delete the recordings from your output folder and remove `config.json` to delete all data created by Capturinha.

## Contact

Questions about this policy: https://github.com/kebby/Capturinha/issues
