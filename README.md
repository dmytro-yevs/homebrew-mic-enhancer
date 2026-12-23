# homebrew-mic-enhancer

Homebrew tap for [Mic Enhancer](https://github.com/dmytro-yevs/mic-enhancer), a
macOS menu bar app that publishes your microphone, boosted and denoised, as a
virtual input called **Enhanced Microphone**.

## Install

```sh
brew install --cask dmytro-yevs/mic-enhancer/mic-enhancer
```

The cask installs `Mic Enhancer.app` into `/Applications` and the Enhanced
Microphone driver into `/Library/Audio/Plug-Ins/HAL` (Homebrew asks for your
password for the driver and restarts `coreaudiod`, so audio drops out for a
second). Then open Mic Enhancer from the menu bar, pick your physical
microphone, and choose **Enhanced Microphone** as input in your apps.

## Upgrade

```sh
brew update
brew upgrade --cask mic-enhancer
```

The microphone permission you granted is kept across upgrades.

## Uninstall

```sh
brew uninstall --cask mic-enhancer
brew untap dmytro-yevs/mic-enhancer
```

`brew uninstall` removes the app and the driver, restarts `coreaudiod`, and
leaves the local signing certificate in place, which is what lets a later
reinstall keep the microphone permission. `brew uninstall --zap --cask
mic-enhancer` also removes the certificate, the app's data and the permission.

## How updates land here

`.github/workflows/sync.yml` copies `Casks/mic-enhancer.rb` from the newest
release of the main repository, hourly and on demand from the Actions tab.

It reads the **release assets**, not the main repository's branch: the
checked-in cask is a template carrying version `0.0.0` and an all-zero
`sha256`, so that an unreleased copy cannot install anything. The sync refuses
to publish a file still in that state.

Each run also re-enables the workflow, because GitHub turns off schedules in a
repository without activity for 60 days. If it was disabled anyway, enable it
in the Actions tab and run it once by hand after a release.

## Notes

- Apple Silicon and macOS Sonoma or newer. The release builds a single arm64
  slice, not a universal binary.
- **Not notarised**: the project has no Apple Developer ID. On install the cask
  removes the quarantine attribute from its own bundle and re-signs it with a
  certificate generated on your Mac, which never leaves it. That certificate is
  what makes macOS treat an update as the same app and keep the microphone
  permission.

## License

The tap is provided as-is. Mic Enhancer is licensed under its upstream terms
(PolyForm Noncommercial 1.0.0).
