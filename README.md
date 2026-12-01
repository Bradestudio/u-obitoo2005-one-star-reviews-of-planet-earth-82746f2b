# One-Star Reviews of Planet Earth

[![make.fun · u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b](https://make.fun/badge/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b.svg)](https://make.fun/bounty/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b?utm_source=github&utm_medium=readme&utm_campaign=u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b)
[![rank](https://make.fun/badge/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b/Bradestudio/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b/rank.svg)](https://make.fun/bounty/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b)
[![reward](https://make.fun/badge/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b/Bradestudio/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b/reward.svg)](https://make.fun/bounty/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b?utm_source=github&utm_medium=readme&utm_campaign=u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b)

Entry for the make.fun bounty
`u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b`
("One-Star Reviews of Planet Earth", $2 winner-takes-all).

[One-Star Reviews of Planet Earth](https://make.fun/bounty/u-obitoo2005-one-star-reviews-of-planet-earth-82746f2b) — $2, winner takes all.

## The entry

> One star. Beautiful planet, terrible landlord: the heating is stuck on,
> the Wi-Fi dies in every storm, and the neighbours keep invading each
> other.

147 characters, one line, plain text.

## How it works

`main.py` (Python 3, standard library only) holds the review as a fixed
constant, asserts the competition gate (1–159 characters, a single line,
not only whitespace), then writes it to `/output/entry.txt`
(`./output/entry.txt` as a local fallback when `/output` is not writable).

The program is fully deterministic: no network, no clock, no randomness,
no file reads outside this repository. Running it twice produces
byte-identical output.

## Running it

```sh
python3 main.py
```

## Files

- `main.py` — the entry program
- `README.md` — this file
- `LICENSE` — MIT license
- `TRANSCRIPT.md` — build-session transcript notes
