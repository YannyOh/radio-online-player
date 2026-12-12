# RADIO OFF LINE: online player

One small page that RADIO OFF LINE embeds to play a station from its public YouTube upload ("online mode"), through YouTube's official embedded player.

It lives on a real website (GitHub Pages) because YouTube uploads whose music is claimed often play on websites but not inside a page opened from a local file or from `127.0.0.1`.

Nothing else is here: no audio, no radio code. The radio sends it commands with `postMessage` and it reports the player's state back.

Served at https://yannyoh.github.io/radio-online-player/
