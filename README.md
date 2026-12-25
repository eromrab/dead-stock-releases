# Dead Stock downloads

[Download the latest DeadStock.exe](https://github.com/eromrab/dead-stock-releases/releases/latest/download/DeadStock.exe) for 64-bit Windows. There is nothing to install.

This is a test version. It needs the internet to start a run, it updates itself, and it will stop working after its end date or when it is retired. Your saved progress is kept.

## status.json

The game reads this file before the first run each time it is opened.

- `minimum`: the lowest version that can still be played. Raise it to retire older versions.
- `until`: the last day the game can be played, as YYYY-MM-DD.
- `message`: an optional note to show players when their version has ended.
