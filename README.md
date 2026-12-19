# NEXORA

Free everyday tools in one page. Calculators, converters, text helpers, image tools and planners that run in your browser. No sign-up, no server, no build step.

**Live site:** `https://YOUR-USERNAME.github.io/nexora/` (replace with your own link after enabling GitHub Pages)

## What's inside

43 tools in five groups.

| Group | Tools |
|---|---|
| Everyday | Calculator, Age, Percentage, Discount, EMI, Tip splitter, Date difference, Unit converter (including cent and acre), GST, Amount in words (lakh/crore), BMI |
| Text | Word counter, Case converter, Remove extra spaces, Text to slug, Sort lines, Duplicate line remover, Find and replace, Lorem ipsum |
| Developer | JSON formatter, Base64, URL encoder, UUID generator, Password generator, Hash generator, HTML entity tool, Color picker |
| Files | Image resizer, Image compressor, Image format converter, Image to data URL, QR code maker, Text file maker, CSV to JSON, JSON to CSV |
| Planning | Focus timer, Countdown, Daily checklist, Quick notes, Savings calculator, GPA calculator, Reading time, Random picker |

## Handy features

- **Smart search box.** Type `18500 + 18%` or `2 acre to cent` on the home page and the answer appears instantly.
- **Live results.** Most tools update as you type, with a one-tap Copy button.
- **Pin and recent.** Star a tool to keep it at the top. Recently used tools show up too.
- **Dark mode** that follows your device and can be switched by hand.
- **Keyboard shortcuts.** `/` or `Ctrl+K` jumps to search, `Esc` closes a tool.
- **Works on phones.** Tools open as a bottom sheet on small screens.

## Privacy

Text, files and images are processed on your device and are never uploaded. Two things use the internet:

- Google Fonts, for the page typography.
- The QR code maker, which loads a small open-source library ([qrcode](https://github.com/soldair/node-qrcode), pinned to v1.5.4) from jsDelivr the first time it is used.

Notes, the checklist and pinned tools are stored in your browser's local storage. Clearing site data erases them.

## Run it

It is a single HTML file.

- **Locally:** download `index.html` and open it in any modern browser.
- **GitHub Pages:** push to a repo, then go to **Settings > Pages**, choose branch `main` and folder `/ (root)`, and save.

## Project layout

```
index.html   the whole app: HTML, CSS and JavaScript
README.md    this file
LICENSE      MIT license
```

## Adding a tool

Tools live in the `T` array inside `index.html`. Each entry looks like this:

```js
{n:"Tool name", c:"Everyday", i:"＋", d:"One-line description.",
 f:[["a","Label","number","placeholder"]],
 fn:v => "result for " + v.a}
```

- `n` name, `c` category (Everyday, Text, Developer, Files or Planning), `i` icon, `d` description.
- `f` is the list of fields: `[id, label, type, placeholder, options, default]`. Types are `text`, `number`, `date`, `area`, `sel`, `check` and `color`.
- `fn` gets the field values as `v` and returns text, `[text, note]`, or a DOM element. It re-runs as the user types.
- Add `b:"Button label"` for tools that should run only on a button press, and `g:1` to also run once when opened.

## License

MIT. See [LICENSE](LICENSE).
