# Random Password Generator

A single-file password generator written in plain HTML, CSS and JavaScript. No frameworks, no build step and no server. Open it in a browser and it works.

Passwords are generated entirely in your browser with the Web Crypto API. Nothing is sent anywhere, and passwords are never saved to disk.

## Features

- **Length from 4 to 128 characters**, set with a slider or by typing a number
- **Character sets:** uppercase, lowercase, numbers and symbols, each on or off
- **Skip look-alikes:** leaves out characters that are easy to confuse (`I l 1 O 0 o | \` '`)
- **At least one of each:** makes sure every selected set shows up at least once
- **Excluded characters:** type any characters a site rejects and they'll never be used
- **Strength meter:** shows entropy in bits and the size of the character pool
- **Color-coded output:** numbers and symbols are tinted so the password is easier to read back
- **One-click copy**, plus a list of the last 10 passwords from the current visit
- **Remembered settings:** your options are saved in `localStorage` (passwords are not)
- **Light and dark themes** that follow your system setting
- **Accessible:** keyboard friendly, visible focus rings, 44px touch targets, and respects reduced-motion settings

## Getting started

1. Save the code as `index.html` (or any name ending in `.html`).
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari).

That's it. To host it, drop the file on any static host such as GitHub Pages, Netlify or Vercel.

> The clipboard API only works on secure origins (`https://` or `localhost`). If you open the file straight from disk and Copy is blocked, select the password and copy it by hand, or serve it locally:
>
> ```bash
> npx serve .
> # or
> python3 -m http.server
> ```

## How it works

### Secure randomness

Every random choice comes from `crypto.getRandomValues()`, the browser's cryptographically secure random number generator. `Math.random()` is never used, because it isn't designed to be unpredictable.

### No modulo bias

A simple `randomNumber % poolSize` makes some characters slightly more likely than others whenever the pool size doesn't divide evenly into 2³². The `randInt` function avoids this with **rejection sampling**: it throws away any value in the uneven leftover range and draws again.

```js
const randInt = (max) => {
  const limit = Math.floor(0x100000000 / max) * max;
  const buf = new Uint32Array(1);
  let x;
  do {
    crypto.getRandomValues(buf);
    x = buf[0];
  } while (x >= limit);
  return x % max;
};
```

### Guaranteeing each character set

When **At least one of each** is on, the generator:

1. Picks one random character from each selected set
2. Fills the remaining length from the combined pool
3. Shuffles the whole thing with a Fisher–Yates shuffle (also driven by the secure RNG)

The shuffle matters. Without it, the guaranteed characters would always sit at the start of the password in a predictable order.

### Strength estimate

Strength is measured as entropy:

```
bits = length × log2(pool size)
```

| Bits   | Label       |
| ------ | ----------- |
| < 40   | Too weak    |
| 40–59  | Weak        |
| 60–79  | Fair        |
| 80–109 | Strong      |
| 110+   | Very strong |

For example, 20 characters drawn from all four sets (94 characters) gives about 131 bits.

This is the strength of a _randomly generated_ password. It doesn't apply to passwords people make up themselves, which are far more predictable.

## Customizing

| What to change        | Where                                           |
| --------------------- | ----------------------------------------------- |
| Colors                | CSS variables in `:root` at the top of the file |
| Symbol set            | `SETS.sy` in the script                         |
| Look-alike characters | `AMBIG` in the script                           |
| Length range          | `min` / `max` on the `#len` and `#lenN` inputs  |
| Default length        | `value` on the same two inputs                  |
| Strength thresholds   | the `levels` array inside `meter()`             |
| History size          | `if (history.length > 10)` in `generate()`      |

## Privacy

- Passwords are generated locally and never leave the page.
- The **Recent** list lives only in memory and is gone when you reload or close the tab.
- Only your settings (length, checkboxes, excluded characters) are written to `localStorage`. If storage is blocked, the page still works and just won't remember them.

## Possible next steps

- A passphrase mode (e.g. `ocean-tiger-velvet-42`) using a word list
- Generate several passwords at once
- A "pronounceable" option for passwords you have to type often
