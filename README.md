# Незаметные штуки (Unnoticed Things)

A single by Грёбаный бал (_Gryobany bal_); words by Роман Попов (_Roman Popov_), music by Vova Zakharov.

On the site: https://vovazakharov.com/music/songs/unnoticed-things

## Files

- `unnoticed_mix.flac` — the mix, unmastered: what the master was made from, converted to 44.1 kHz from the 48 kHz WAV render.
- `Грёбаный бал - Незаметные штуки.flac` — the master, as the site plays it, picked in a blind test.
- `Грёбаный бал - Незаметные штуки.mp3` — its 320k MP3 copy, which the site streams.
- `mastering/` — the script that made the master: `master.py`, the `spectrum.py` it imports, and their `requirements.txt`.

## How it was mastered

```sh
pip install -r mastering/requirements.txt
python mastering/master.py unnoticed_mix.flac metel.flac unnoticed_master.flac --strength 0.5
```

with `ffmpeg` on `PATH` and `metel.flac` downloaded from below. Matchering
matches the mix to the reference, half of the EQ difference between that match
and the mix goes onto the mix, and a limiter keeps a decoded mp3 under -1 dBTP.
`master.py`’s docstring has the whole chain.

Three references each mastered the mix; Vova picked this one blind, each played
at the same loudness.

## The reference

`metel.flac`, the Грёбаный бал master of «Метель» (_Metel’_, “Snowstorm”), at
[vovas-music/poko@666e857](https://github.com/vovas-music/poko/blob/666e857f8b0e017f76e12e76447f66643d4713ad/%D0%93%D1%80%D1%91%D0%B1%D0%B0%D0%BD%D1%8B%D0%B9%20%D0%B1%D0%B0%D0%BB%20-%20%D0%9C%D0%B5%D1%82%D0%B5%D0%BB%D1%8C.flac) (`Грёбаный бал - Метель.flac`).

It is linked rather than copied here, since it already lives in this organization.
