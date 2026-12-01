# Any tab: drive a page that was not built for Reins

> Put the driver into a browser tab from outside, with the browser extension, a pasted line or a loader. What each of the three needs, what an agent can then do, and what holds.

## A tab becomes a surface

A page that was built for Reins embeds the driver and declares its actions. Every other page can be driven too: the driver is put into the tab from outside, the tab becomes a surface at your hub, and an agent can ask to attach to it. You are asked in the page first, you see the indicator while an agent is attached, and Pause, Stop, the [panel](../concepts/permission-levels.md) and the [chat](../concepts/chat.md) are there as on any other surface.

There are three ways to do it. They differ in where the driver runs and in who opens the socket to the hub:

| | The extension | Pasted code | A loader |
|---|---|---|---|
| What you do | load the extension once; press a button on the tab | paste about 220 KiB into the tab's console | paste, or bookmark, about 500 characters that fetch the code from a URL |
| The driver runs in | a world of its own: the page's scripts cannot reach it | the page's own world | the page's own world |
| The socket to the hub is opened by | the extension | the page | the page |
| A page whose Content Security Policy forbids the connection | works | does not | does not |
| A page whose Content Security Policy forbids other scripts | works | works | does not |
| The hub admits the tab because | you started it with `--allow-extension <id>`, once | the code carries a pass (`--allow-paste`, once), or you named the page's origin | the same; a bookmark and a tag carry no pass |
| It ends | when you take the tab back, the tab leaves the site, or the extension goes | with the document: a reload ends it | with the document |

Use the extension unless you cannot install one.

> [!NOTE]
> The [any-tab guide](../reference/tab-guide.md) marks every statement about a real browser. **Run** means `npm run test:tab` checks it in a real Chromium, with a real hub and a real agent. **Stand-ins** means the conformance suite checks it with the browser played by test doubles. **Not run** means it was written from the browser's documentation and never tried. This page keeps those marks.

## Read this first

> [!WARNING]
> **What an attached agent can do in such a tab is everything you can do there with the mouse and the keyboard.** The page declared no actions, so an agent works through the UI tree: it sees every control the page exposes and can press, fill and scroll any of them. One Allow at attach covers all of it. There is no second question for "Send", "Buy" or "Delete", and no permission level changes that: a level decides declared actions, and such a page declares none.

Hand a tab over for an agent only when that is what you mean. Password, card and one-time-code fields are never read and never typed into, and the panel lets you switch single scopes off for an agent.

## The extension

The extension is part of the package, as a folder a Chromium browser loads directly. It is not in a browser's store.

```bash
npx --no -- reins-tab extension
```

In the browser, open `chrome://extensions`, switch on "Developer mode", press "Load unpacked" and choose the folder the command printed. The extension asks for three permissions:

| Permission | What it is for |
|---|---|
| `activeTab` | the tab you opened the extension's window on, and no other, until that tab leaves the site |
| `scripting` | to run the driver in that tab |
| `storage` | the hub's address, a surface key if you give one, and which tabs are handed over |

Its window shows its id. Start a hub that takes tabs from it:

```bash
node "$HOME/.reins/reins.mjs" up --allow-extension <the id>
```

No origin has to be named. A tab the extension brings is admitted whatever site it shows, because you chose that tab in your own browser; a web page that opens a socket to the hub itself is still held to the hub's [allowlist](../concepts/roles-and-trust.md).

Then open the extension on a tab and press "Let an agent drive this tab". The window says where the tab stands:

| The window says | It means |
|---|---|
| "This tab is yours alone. No agent can see it or reach it." | not handed over |
| `handed over`: "The hub lists this tab. An agent may now ask to connect, and you are asked in the page before it can." | the tab is a surface at the hub |
| `no hub`: "No hub took the connection at ws://127.0.0.1:7346/." | nothing listens there, or the hub was not started with this extension's id. The window shows both commands above, with the id filled in, and a button to copy each |
| `refused`, with the reason | the hub answered and said no: it wants a surface key, or the page is of a kind it only takes by name (below) |
| `asking`: "A request is waiting for your answer in the page. Nothing has run." | a consent prompt is up in the tab, or a request waits in its panel |
| "This tab cannot be handed over." | the browser's own pages, another extension's, and the store are closed to every extension |

What the extension does, and what was run of it:

1. **It runs the driver in the tab you handed over, in its top document, and nowhere
   else.** Not in a frame inside the page, not in another tab, not before you press the
   button. **Stand-ins** (`TB-1`), and **run** for the tab that was handed over.
2. **The driver has a world of its own.** A content script shares the document with the
   page and none of its JavaScript objects. The page's scripts cannot reach the driver,
   cannot speak on its port to the extension, and never see a surface key. **Run**: from
   the page, `typeof ReinsAdopt`, `Reins`, `ReinsTab`, `__reinsOut`, `__reinsIn` and
   `chrome.runtime` are all `undefined`.
3. **The extension opens the socket, not the page.** The driver asks the extension's
   service worker for a socket, and the worker dials the hub and carries the frames. So
   the page's Content Security Policy does not matter, and the browser has no reason to
   ask whether that site may reach programs on this device. **Run**, on a page that sends
   `default-src 'none'; connect-src 'none'`.
4. **It tells the hub which site the tab shows, and takes that from the browser.** The
   worker states the origin the browser reports for the document that asked, never
   anything the page sent. The hub believes it because the socket's `Origin` header is the
   extension's own, which the browser writes and no page or other extension can send.
   **Stand-ins** (`CS-5`, `CS-1`), and **run**: the hub listed the tab under the page's
   origin, and its audit record names the extension (`via`).
5. **It follows the tab on that site, and stops when the tab leaves it.** A reload or a
   link to another page of the same origin gets a driver again, as a new surface; the
   agent's grant ended with the old document and it asks again. A document of any other
   origin gets none, and the tab is then not handed over any more, also not when it comes
   back: only you hand it over again. **Run**, with a test extension that the browser
   let into both sites; with the real one the browser itself ends `activeTab` when the tab
   leaves the origin (**not run**, see section 7).
6. **The driver lives no longer than the extension.** Its frames travel through the
   worker and nowhere else, and the worker tells every live document every 2 s that it
   runs. A document that has not heard it for 10 s hands its driver no frame, asks once,
   and stops the driver for good 5 s later. That is the lease of an adopted Electron app
   ([docs/ELECTRON.md](../reference/electron-guide.md)), and it is decided by the clock, not by a timer the
   page could clear. Removing or switching off the extension is noticed at once, by its
   port closing (**not run**).

### Verified, or not

Without a surface key the tab's prompt and indicator say "Unverified hub", and the hub
lists the tab as unverified. Both are true: the extension cannot tell your hub from
another program that listens on its port, and the hub cannot tell the extension from a
program on this machine that sends the extension's `Origin`. A key settles both. Give the
hub one for the app id every handed-over tab uses, `browser-tab`:

```bash
npx --no -- reins-hub --profile guarded --allow-extension <the id> --surface-key browser-tab=.reins/browser-tab.key --require-key
```

Then open "Settings" in the extension's window and paste the content of that file into
"Surface key". The key is kept in the extension's storage and handed to the driver's own
world, never to the page's. **Run**: a hub that requires keys refused the extension
without one (the window said `refused` and named the key), and with the key the hub listed
the tab as verified and the prompt carried no warning.

The same settings hold the hub's address, for a hub on another port. It has to be on
`127.0.0.1` or `localhost`; anything else is refused when you save it. **Run**.

See [Surface keys](./surface-keys.md) for what a key proves.

## Pasted code

```bash
npx --no -- reins-tab paste | clip          # Windows; pbcopy on macOS, xclip -selection clipboard on Linux
```

That puts the driver and the call that starts it on the clipboard: one line of minified
script, about 220 KiB. The command writes the code to standard output and everything it
has to say about it to standard error, so a pipe gets the code alone. The code is plain
ASCII, so a pipe or a clipboard that works in another code page, as a Windows shell's
does, cannot turn one of its characters into another. Open the tab's
console (F12), paste, press Enter. Chrome asks you to type `allow pasting` the first time
you paste into its console; that is the browser's own guard against pasted code, and worth
a thought every time.

### How the hub comes to admit the page

Here the page opens the socket itself, and a browser tells the server at the other end
one thing about the page that does so: its origin, `https://example.com`. It sends no id
of the tab and nothing else that tells one page from another (**run**: three tabs against
a server that prints what it gets). So the hub cannot see that you pasted something. It
needs another reason to let that page in, and there are two.

**A pass, in the pasted code.** Start the hub so that it takes passes, once:

```bash
node "$HOME/.reins/reins.mjs" up --allow-paste
```

By hand: `npx --no -- reins-hub --profile guarded --allow-paste`. From then on
`reins-tab paste` puts a pass into the code it prints, and you name no site, ever. A pass
is a short text signed with a key that only your account can read (`paste-key`, next to
the hub's token file). The pasted code offers it when it connects, and the hub lets the
page in, whatever site it is.

- **Ten minutes.** A pass has to be used within ten minutes of being printed. Print the
  code when you are about to paste it.
- **One site.** Its first use ties the pass to the site it was pasted into. That site can
  go on using it for twelve hours, which is what lets the driver connect again after a
  dropped connection. No other site can use it at all.
- **Nothing kept.** The hub remembers passes in memory only. Start the hub again, or
  reload the tab after ten minutes, and you paste freshly printed code.

**Run**: on a hub that named no site at all, pasted code with a pass made the tab a
surface and an agent attached; the same pass pasted into a tab of another site let
nothing in; neither did a pass eleven minutes old, a pass under another key, or no pass.

**Or the page's origin, by name.** Without `--allow-paste`, or with `reins-tab paste
--no-pass`, the hub has to be told the site:

```bash
node "$HOME/.reins/reins.mjs" up --allow-origin https://example.com
```

`--allow-origin "*"` admits every website. It also lets any page you open list itself at
your hub without your pasting anything, which is what a pass is there to avoid.

`reins-tab paste` says on standard error which of the two the printed code relies on, and
why when it carries no pass (no hub running, or one that was not started with
`--allow-paste`).

### What the console says

In lines that start with `[Reins]`:

| The console says | It means |
|---|---|
| "this tab is now listed at the hub ... as a page of https://example.com" | it is a surface. `ReinsTab.stop()`, or a reload, ends it |
| "no connection to the hub at ...; trying again", with "it did not take the pass in this code" | the pass is older than ten minutes, was first used on another site, or the hub was not started with `--allow-paste` or was started again since. Print the code again and paste that |
| "no connection to the hub at ...; trying again" | no hub runs there, it does not admit this page, or the browser is asking in the address bar whether this site may reach programs on this device. It keeps trying |
| "this page's Content Security Policy does not let it connect to ..." | `connect-src` forbids the socket. Pasted code cannot change that: use the extension |
| "not started: the hub must be on this machine ..." | the code dials a hub on a loopback address and no other, whatever it is given |

**Run**, all four. `reins-tab paste --full` prints the readable build instead, and
`--hub ws://127.0.0.1:<port>` names another port.

```js
ReinsTab.start({ hub: 'ws://127.0.0.1:7346', pass, key, levels, scopes });   // all optional
ReinsTab.stop();
```

What differs from the extension, and why it matters:

- **The driver runs in the page's own world.** The page's scripts share every object
  with it. A hostile script in that page can answer a prompt in your place, and a surface
  key you pass is readable by all of them
  ([docs/SECURITY.md](../reference/security-model.md#what-reins-does-not-protect-against)). Use it on a page
  whose script you trust as you trust the agent.
- **It ends with the document.** A reload or a navigation takes the script away, and you
  paste again.
- **The page can read the pass.** It runs in the page's world too. What the page's scripts
  get from it is their own site's place in your hub's list, which the paste had just given
  it, for twelve hours at most. It works on no other site.

## A loader

A few lines fetch the same code from a URL and start it. `reins-tab serve` puts it on a loopback port and prints the loader:

```bash
npx --no -- reins-tab serve
```

This site publishes the same file, as it is in the package this site was built from. The loader for that copy, pinned to its hash:

```js
(function(){var s=document.createElement("script");s.src="https://reins.offensiveadhd.com/tab/reins-tab.js";s.integrity="sha384-yRBbC4TQTJJ0ZoEHIs1O856fgnhooPcgOlXp0RmDOixbqUZE5gGfvlhyNmtyXqHV";s.crossOrigin="anonymous";s.onload=function(){ReinsTab.start()};s.onerror=function(){console.error("[Reins] the script did not load: nothing answers at its address, its content is not what was pinned, or this page's Content Security Policy (script-src) forbids it")};(document.head||document.documentElement).appendChild(s)})();
```

A new version of the package is a new file at the same address, and a new hash: take the loader from this page again after an upgrade, or the browser refuses the script. The same loader as one tag for a page whose HTML you can edit:

```html
<script src="https://reins.offensiveadhd.com/tab/reins-tab.js" integrity="sha384-yRBbC4TQTJJ0ZoEHIs1O856fgnhooPcgOlXp0RmDOixbqUZE5gGfvlhyNmtyXqHV" crossorigin="anonymous" data-reins></script>
```

Everything that holds for pasted code holds for a loader, and the page has to be allowed to load the script as well: under a [strict Content Security Policy](./strict-csp.md) it is not fetched. The [guide](../reference/tab-guide.md#3-a-loader-a-short-payload-and-a-url) has the other forms and what pinning buys.

## What holds, and what does not

The threat table of [docs/SECURITY.md](../reference/security-model.md) has these as T88 to T95. In short:

- **A hub that takes tabs takes any site you hand it.** `--allow-extension` is not a list
  of sites. Your mail, your bank: whatever tab you press the button on becomes a surface
  that an agent with a credential of that hub may ask for. The consent prompt is what
  stands between; read it.
- **A local program can pose as the extension.** It sends the extension's `Origin` and
  states any site. It gets no real tab that way, only a place in the hub's list under a
  name of its choice, unverified. An agent that attaches there talks to that program.
  Surface keys are what closes this (section 1).
- **Pasted code and a loader put the driver within reach of the page.** The extension does
  not. On a page with script you do not trust, only the extension keeps the prompt yours.
- **A hub that takes passes takes any site you paste into.** Like `--allow-extension`,
  `--allow-paste` is not a list of sites. What decides is that the code came from your own
  `reins-tab paste`, minutes ago.
- **A pass lies on your clipboard for a while.** Whatever can read the clipboard in those
  ten minutes can use the pass first, for one site of its choosing, and yours is then
  refused. The console tells you so, and the consent prompt still stands before any agent.
- **Whoever gets you to paste code into a console gets that page.** That is true of any
  pasted code, with or without Reins. What this code adds is bounded: it dials a hub on
  your own machine and no other, and whoever is to drive the tab needs that hub's secret.
- **Other extensions.** One that has access to the page can read it, press in it, and
  answer a prompt, as before.
- **Not reviewed.** Unlike the parts listed under "Review" in the security document, this
  one has not been examined by a reviewer that did not write it.

## When it does not work

| Symptom | Cause | Fix |
|---|---|---|
| The window says `no hub` | no hub at that address, or it was started without this extension's id | run one of the two commands the window shows |
| `no hub`, and the hub does run with `--allow-extension` | the id is another's: the extension was loaded from another folder since | copy the id from the window again |
| The window says `refused`, "wants a surface key" | the hub requires keys, or holds one for `browser-tab` | paste the key under Settings, or start the hub without `--require-key` |
| `refused`, "not this kind of page" | a local file, or a sandboxed page | name its origin with `--allow-origin` (section 1) |
| "This tab cannot be handed over" on an ordinary site | an administrator's policy closes that site to extensions | none from here |
| The tab was handed over and is not after a link | the link left the site | hand it over again there |
| The prompt says "Unverified hub" | no surface key | section 1, "Verified, or not" |
| The agent's grant is gone after a reload | a grant belongs to a document | the agent attaches again, and you are asked again |
| Console: "it did not take the pass in this code" | the pass is older than ten minutes, was used on another site first, or the hub was started again | print the code again (`reins-tab paste`) and paste that |
| `reins-tab paste` says "It carries no pass" | no hub is running, or it was not started with `--allow-paste` | `up --allow-paste`, then print the code again |
| Console: "no connection to the hub" (pasted code without a pass) | the hub does not admit the page's origin | `up --allow-paste` and print the code again; or `up --allow-origin <origin>`, with the origin the console named |
| Console: the Content Security Policy line | `connect-src` of the page | use the extension |
| "the script did not load" (a loader) | nothing serves at the address, the bytes are not the pinned ones, or `script-src` | run `reins-tab serve`; print the loader again after an upgrade; or paste the whole code |
| The browser asks whether the site may reach other apps on this device | the page itself is opening a socket to this machine (pasted code, a loader) | allow it for that site, or use the extension, which does not make the page ask |

## What was tested

`npm run test:tab` runs [`scripts/tab-check.mjs`](https://github.com/offensiveadhd/reins/blob/main/scripts/tab-check.mjs) in a Chromium
it finds on the machine (`REINS_CHROMIUM` names another). It is not part of `npm test`:

```bash
npm run build
npm run test:tab
npm run test:tab -- --require          # fail, not skip, when no Chromium is found
npm run test:tab -- --shots <folder>   # also save pictures of the extension's window and of a prompt
```

It starts the browser with a profile of its own and a debugging pipe, loads the extension
through that pipe, serves test pages on a loopback port, starts real hubs in-process and
connects a real agent with the SDK. It needs a person, to press the extension's buttons and
to answer the prompt: it plays one with real mouse and keyboard input, and finds the
prompt's Allow and Deny through the accessibility tree. Nothing is installed into your own
browser profile.

26 checks, all passing on Windows 11 with Chrome 158.0.8127.90, headless: 13 for the
extension, 3 for pasted code, 4 for passes, 5 for loaders, and one for what a server
learns about the tab that connects to it.

**What it cannot do, and so what was not run:**

- **The click on the toolbar button.** That gesture is what grants `activeTab`, and nothing
  on a debugging connection makes it. The extension under test is therefore the real one
  with one change to its manifest: `host_permissions` for `127.0.0.1` and `localhost`,
  which lets it into the check's pages without the gesture. Its window is opened as a page
  with the tab named in the address. Everything from the press on "Let an agent drive
  this tab" onwards is the real thing. That `activeTab` is granted by the click, lasts
  while the tab stays on the origin and ends when it leaves is the browser's documented
  behaviour, not something this check saw. Load the extension and press the button once
  yourself.
- **Removing, switching off or updating the extension** while a tab is handed over.
- **Local files and sandboxed pages**, in a browser.
- **A page that requires Trusted Types**, with a loader.
- **A public `https:` page.** The check's pages are served from loopback, where the
  browser asks nothing before a page reaches this machine. What Chrome asks of a public
  site that opens a socket to `127.0.0.1` (pasted code, a loader) is in
  [docs/SECURITY.md](../reference/security-model.md#browser-access-to-loopback). The extension's worker
  opened its socket without any question in this run.
- **Edge, Brave and other Chromium browsers; Firefox and Safari.** The extension is
  Manifest V3 for Chromium. The hub also takes the origin of a Firefox or a Safari
  extension as a carrier; no such extension exists here.
- **A browser whose extensions an administrator manages.**

The conformance suite covers the rules with stand-ins for the browser: `CS-1` to `CS-5`
for the carried socket and `PS-1` to `PS-6` for passes (section 3 of the specification),
and `TB-1` to `TB-3` for the extension and the page code (section 15).
