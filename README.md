Hi, I'm Caio, a web developer in Catalonia. I mostly write Vue and TypeScript, and I care about the part most forms get wrong: whether they work with a keyboard and a screen reader.

### Teselia

My main side project is [Teselia](https://teselia.caicesardev.com), a set of small accessible form inputs. Each one is written in Vue 3 and shipped as a Web Component, so it works in any stack or from a plain `<script>` tag. They submit with native `<form>`s, aim for WCAG 2.2 AA out of the box, and run their tests in Chromium, Firefox and WebKit on every pull request.

| Package | What it does | |
| --- | --- | --- |
| [`@teselia/phone`](https://www.npmjs.com/package/@teselia/phone) | International phone number with a searchable country list. Submits E.164. | 1.0 |
| [`@teselia/otp`](https://www.npmjs.com/package/@teselia/otp) | One-time code field. A single real input drawn as cells, so paste and SMS autofill keep working. | 1.0 |
| `@teselia/password` | Show/hide, requirements checked as you type, a Caps Lock warning, and no fights with password managers. | in progress |

### Also here

- [uncode-builder-abilities](https://github.com/caicesardev/uncode-builder-abilities): a WordPress plugin that lets an AI agent edit WPBakery and Uncode pages through MCP. It uses the real builder elements and checks every edit against the live builder before saving anything.
- Older Python and C# desktop tools (PyDownload, Notepy, CSV to Access). I wrote them while learning and leave them up as they are.

At work I build hotel booking engines and WordPress sites.

[caicesardev.com](https://caicesardev.com) · caicesardev@gmail.com
