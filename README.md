# dictate

Toggle-style voice dictation for Linux. Press a hotkey to start recording, press it again to transcribe and type the result into whatever window is focused.

Two modes:

- **`dictate`** — sends audio to OpenAI Whisper API (fast, accurate, requires API key)
- **`dictate-offline`** — uses local Faster-Whisper model (no API key, works offline, slower)

## How it works

1. First press: starts recording audio from your microphone
2. Second press: stops recording, transcribes the audio, types the text into the active window
3. Desktop notifications show status at each step

## Install

### Dependencies (online mode)

```bash
sudo apt install sox libsox-fmt-all curl jq xdotool bc
```

### Dependencies (offline mode)

```bash
sudo apt install pulseaudio-utils ydotool
pip install faster-whisper
```

### Setup

```bash
# Clone
git clone https://github.com/david-nelson-elske/dictate.git
cd dictate

# Copy the script you want to your PATH
cp dictate ~/.local/bin/dictate

# For online mode: set up your API key
mkdir -p ~/.config/dictate
cp env.example ~/.config/dictate/env
chmod 600 ~/.config/dictate/env
# Edit ~/.config/dictate/env and add your OpenAI API key
```

### Bind to a hotkey

In your desktop environment, bind `dictate` to a global hotkey. For example:

- **GNOME**: Settings > Keyboard > Custom Shortcuts
- **KDE**: System Settings > Shortcuts > Custom Shortcuts
- **i3/Sway**: `bindsym $mod+d exec dictate`
- **Hyprland**: `bind = $mainMod, D, exec, dictate`

## Configuration

The online script reads `OPENAI_API_KEY` from `~/.config/dictate/env` (or from your shell environment). The file should contain:

```
OPENAI_API_KEY=sk-your-key-here
```

## How it handles edge cases

- **No audio captured**: notifies and exits cleanly
- **Recording too short** (< 0.2s): skips transcription
- **API errors**: shows the error message in a notification
- **No speech detected**: notifies instead of typing nothing
- **Process cleanup**: sends SIGINT to sox so the WAV header is written properly

## License

MIT
