# Homebrew Tap for Local Whisper

On-device voice transcription with grammar correction for macOS. Runs locally on Apple Silicon.

## Install

```bash
brew install gabrimatic/local-whisper/local-whisper
```

## Setup

```bash
lw setup
```

`lw setup` downloads the default local model, puts Local Whisper into Applications, and opens it. The app asks for Microphone and Accessibility under its own name.

## Usage

Double-tap **Right Option** to record, tap to stop. Transcribed text goes to the clipboard.

```bash
lw                    # Status and help
lw setup             # Run first-time setup again
lw whisper "hello"    # Text-to-speech
lw listen             # Record and transcribe
lw config             # Edit settings
```

## Requirements

- macOS on Apple Silicon
- macOS 26 or later for the app; earlier macOS runs the engine without it
- ~3GB disk space (code + models)

## Maintaining the formula

The formula's Python resources must match the runtime dependency set in the
release's `uv.lock`, evaluated for the formula's Python on Apple Silicon. For a
new release, point `url` and `sha256` at the new tag tarball and drop any
`revision` line, then:

```bash
uv run scripts/formula_resources.py --write   # pin resources to the release lock
uv run scripts/formula_resources.py           # check; CI runs the same check
brew style Formula/local-whisper.rb
```

`--write` takes every URL and sha256 from PyPI. Update the `native-ui` resource
to the release's menu-app zip by hand. The `en-core-web-sm` resource is the
spaCy English model for read-aloud; move it only when the lock moves spaCy to
a new minor version.

## More

See the [main repository](https://github.com/gabrimatic/local-whisper) for full documentation.

## License

Copyright (c) 2025-2026 Soroush Yousefpour. All rights reserved. This tap is the official Homebrew source of Local Whisper, for installing it and nothing else. Copying, changing, and sharing the formula or the app is not allowed. See [LICENSE](LICENSE) (PolyForm Strict 1.0.0) and the [notice](https://github.com/gabrimatic/local-whisper/blob/main/NOTICE.md). Pull requests are closed.
