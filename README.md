Hi, I'm Caio, a web developer in Catalonia. I mostly write Vue and TypeScript, and I care about the part most forms get wrong: whether they work with a keyboard and a screen reader.

### Teselia

My main side project is [Teselia](https://teselia.caicesardev.com), a set of small accessible form inputs. Each one is written in Vue 3 and shipped as a Web Component, so it works in any stack or from a plain `<script>` tag. They submit with native `<form>`s, aim for WCAG 2.2 AA out of the box, and run their tests in Chromium, Firefox and WebKit on every pull request.

| Package | What it does |
| --- | --- |
| [`@teselia/phone`](https://www.npmjs.com/package/@teselia/phone) | International phone number with a searchable country list. Submits E.164. |
| [`@teselia/otp`](https://www.npmjs.com/package/@teselia/otp) | One-time code field. A single real input drawn as cells, so paste and SMS autofill keep working. |
| [`@teselia/password`](https://www.npmjs.com/package/@teselia/password) | Show/hide, requirements checked as you type, a Caps Lock warning, and no fights with password managers. |
| [`@teselia/date`](https://www.npmjs.com/package/@teselia/date) | A date you already know, like a birthday. Three fields in the order your language uses, no calendar. |
| [`@teselia/file`](https://www.npmjs.com/package/@teselia/file) | File attachments with a list you can edit. Choosing again adds files instead of replacing them. |
| [`@teselia/amount`](https://www.npmjs.com/package/@teselia/amount) | An amount of money, with points and commas read the way people write them. An ambiguous amount is an error, never a guess. |
| [`@teselia/select`](https://www.npmjs.com/package/@teselia/select) | A select with search for long lists. Finds an option by any part of its name, accents or not. |
| [`@teselia/multiselect`](https://www.npmjs.com/package/@teselia/multiselect) | The same search, for choosing several options. Each one you choose gets its own remove button. |

### Also here

- [uncode-builder-abilities](https://github.com/caicesardev/uncode-builder-abilities): a WordPress plugin that lets an AI agent edit WPBakery and Uncode pages through MCP. It uses the real builder elements and checks every edit against the live builder before saving anything.
- Desktop apps in Python and Qt. I wrote the first versions while learning and came back to rework them in 2026:
  - [GUIDownloader](https://github.com/caicesardev/GUIDownloader): paste a YouTube link, pick a format, and a cat stretches until the download is done.
  - [PyDownload](https://github.com/caicesardev/PyDownload): the bigger sibling, with a built-in browser and a download queue.
  - [Notepy](https://github.com/caicesardev/Notepy): a notepad with tabs and a live Markdown preview.
- [CSVToAccessGUI](https://github.com/caicesardev/CSVToAccessGUI): loads a CSV file into a Microsoft Access table. It's from 2022 and I've left it as it was.

[caicesardev.com](https://caicesardev.com) · caicesardev@gmail.com
