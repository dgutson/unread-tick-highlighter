# Accessible WhatsAppWeb

A Firefox add-on for WhatsApp Web. It replaces the grey double tick of your
messages that are delivered but not read yet with an `=` sign, in the same grey.
Read ticks (blue), the single tick and the clock keep their normal look. It helps
people who cannot tell the blue read tick from the grey delivered tick: the
difference becomes a shape.

The add-on is one CSS file, `ticks.css`. It reads no data and runs no script.

## How it tells read from unread

WhatsApp Web draws every tick as `<span aria-label="…"><svg><path d="…">`. The
span has no id or data attribute. The add-on finds a double tick in two ways:

- by the start of the icon's `path d` value.
- in a chat bubble, by its status label: `" Entregado "` (Spanish) or
  `" Delivered "` (English).

A read tick has one or both of these marks:

- the class `x1rv0e52`, which colors it blue. In a chat bubble the class is on
  the tick's span. In the chat list it is on the span's parent.
- in a chat bubble, the label `" Leído "` (Spanish) or `" Read "` (English).

Every double tick without these marks becomes `=`.

## Signs that WhatsApp changed and the add-on broke

- **Read messages show `=` too**: WhatsApp renamed the class. Bubbles still
  work in Spanish and English, through the label.
- **No `=` anywhere for days**: WhatsApp redrew the icons and renamed the
  labels.

To see the current markup, right-click a tick, choose **Inspect**, and compare
the `<span>` and its `<path d=…>` with `ticks.css`.

## Try it without installing

1. Open `about:debugging`, then **This Firefox**.
2. Click **Load Temporary Add-on** and choose `manifest.json`.

Firefox removes a temporary add-on when it restarts.

## Sign it and install it on any computer

Release Firefox installs only add-ons that Mozilla signed. Unlisted signing is
automatic and does not publish the add-on.

1. Create API credentials at <https://addons.mozilla.org/developers/addon/api/key/>.
2. Write them to `.amo.env` in this folder, with `chmod 600`:

   ```sh
   WEB_EXT_API_KEY=user:12345:67
   WEB_EXT_API_SECRET=…
   ```

3. Increase `version` in `manifest.json`. Mozilla signs each version once.
4. Sign:

   ```sh
   npx web-ext lint
   set -a; . ./.amo.env; set +a; npx web-ext sign --channel=unlisted
   ```

5. Drag the `.xpi` from `web-ext-artifacts/` into a Firefox window.

## Check the CSS

`test/fixture.html` builds WhatsApp's tick markup and applies `ticks.css`. Open
it in Firefox. Each row says PASS or FAIL, and the top line gives the total.

## License

MIT. Not affiliated with, endorsed by or sponsored by WhatsApp or Meta.
