# Notion reader for RayNeo iO glasses

Read your Notion pages on your glasses, hands free, using only the dial.

![A sample glasses screen: page title, progress bar, four lines of text and a row of buttons](screen.svg)

*A drawing of one screen, with made-up text.*

This is a personal project, built with Claude in December 2026. It is not made or approved by RayNeo, Notion or Anthropic. The code is not shared. This page gives you enough to build your own version with Claude, though yours will not be exactly the same.

This page describes version 28 of the app.

## What it does

- Lists the Notion databases and pages you choose to share.
- Shows a database's views and groups, ten items at a time.
- Reads a page with a progress bar, in three text sizes.
- Scrolls by itself if you want (every 10, 15 or 20 seconds).
- Returns you to the last page you read.
- Marks an article **Read**, **Do this week** or **Refer back**, and saves that in Notion.
- Moves to the previous or next article in the list.

## What you need

| Item | Version we used |
|---|---|
| RayNeo iO glasses (prescription lenses optional) | Strix OS 1.0.9.8 |
| iPhone with the RayNeo app, developer mode on | App 1.1.11 |
| Mac, on the same Wi-Fi as the iPhone (for building and updating the app) | |
| [Node.js](https://nodejs.org) (needs 22.18 or later on version 22, or 24.11 or later) | 26.15.1 |
| RayNeo developer tools (`@rayneo/rapp-pack`) | 1.0.0 |
| A Notion workspace where you can create a connection | |
| Claude, with access to your project folder | Claude desktop app |

Windows and Android are not tested. Newer versions may behave differently.

RayNeo's official guide: <https://open.rayneo.com/portal/guide/index.html>

## Set up Notion

1. Open [Notion's developer page](https://app.notion.com/developers/connections) and create an internal connection. You must be a workspace owner.
2. Allow it to **read content**. Also allow **update content** if you want the Mark read buttons to work.
3. Give it access to only the pages and databases you want on your glasses. Sharing a page also shares the pages inside it.
4. Copy the connection's token. Treat it like a password.

To use the Read buttons, your database needs a property named exactly **Status** (type *Select* or *Status*) with these choices:

| Choice | Needed? |
|---|---|
| Read | Yes |
| Refer back | Yes |
| Inbox | Yes. Used when you undo |
| Do this week | Optional. Adds a third button |

Without **Read** and **Refer back**, you can still read pages, but the buttons don't appear.

## Build and run

We suggest a separate user account on your Mac, so the tools can't reach your personal files.

**1. Create a project.** In Terminal, run these one at a time:

```sh
npx -p @rayneo/rapp-pack@1.0.0 rapp init NotionReader --id com.example.notionreader
cd NotionReader
npm install
```

- The first line downloads RayNeo's tools and creates a starter app in a new folder. `com.example.notionreader` is your app's ID; change `example` to your name.
- `cd` moves you into that folder.
- `npm install` downloads what the project needs.

These follow RayNeo's guide. We have not re-run them on a clean computer.

**2. Ask Claude to build it.** Put this README and `screen.svg` in the project folder, give Claude access to the folder, and paste:

> Read README.md. Build this Notion reader in this project. First ask me about my Notion pages and what I want to change. Explain each Terminal command before I run it. Never ask me to paste my Notion token into the chat.

**3. Send it to your glasses.**

```sh
npm run dev
```

This builds the app and shows a QR code. In the RayNeo app, open DevTool, then **Project live updates**, tap **Scan project QR code** and confirm. Each time the code is saved, the app updates on your glasses.

**4. Enter your token** in the app's screen on your iPhone, never in a chat.

Press **Control + C** in Terminal to stop. **The app stays on your glasses and still opens and loads your pages**, so your Mac is only needed to build or update it. Your iPhone and an internet connection are still needed.

We tested this once, just after stopping. We have not tested it after restarting the glasses or phone.

## How to use it

| Action | Result |
|---|---|
| Turn the dial | Move through a list, or change screen while reading |
| Turn back from the first item in a list | Jump to the buttons; turn back again to return |
| Press on a list | Open the item |
| Press while reading | Open the menu |
| Turn past the last screen | Move along the buttons |

## Design specs

**Screen:** 540 × 220 pixels. Space around the edges: 16 left and right, 8 top, 6 bottom. Usable width: 508.

**Colours:** green `#44FF66`, black `#000000` (see-through on the glasses), dim green `#0F3D18`.

**Text**

| Size | Font size | Line height | Lines while reading | Lines with buttons | Rows in a list |
|---|---|---|---|---|---|
| Small | 18 | 24 | 7 | 5 | 6 |
| Medium (starting size) | 24 | 32 | 5 | 4 | 4 |
| Large | 28 | 36 | 4 | 3 | 4 |

Titles, percentages, status and button words are size 18.

**Top of the screen:** title on the left, percentage on the right, both at 40% brightness. Below them, a progress bar 6 high with rounded ends (radius 3). Status appears in brackets after the title, and at the right edge in lists.

**Focus**

- The item you are on is at 100% brightness. Other list rows and buttons are at 40%.
- In lists, the focused row moves to the left edge. Other rows are set in by 3 spaces.
- The focused button is filled. Others are outlined.
- No carets or underlines.

**Buttons**

- 30 high, 11 space left and right of the longest word, 5 apart.
- Outline 2, corner radius 8 outside and 6 inside.
- Always at the bottom, in one row. A long row slides, with ‹ › arrows.
- A button keeps its width when its word changes.

| Screen | Button order |
|---|---|
| Menu while reading | Continue, Back, Home, Aa (text size), Auto-scr (auto-scroll), Subpages, Hide |
| End of an article | Back, Home, Mark read, Do this week, Refer back, Prev, Next, Top |
| List | Back, Home, Aa |
| Home screen | Last read, Aa |

Buttons that don't apply are left out. One level below Home, Back is left out.

## Tips for building it

These are problems we met. Tell Claude about them early.

| Problem | What worked |
|---|---|
| Text looked pushed to the left | Break lines using the width of each letter (we assumed the font is Roboto Condensed) |
| No border setting for buttons | A green box with a smaller black box on top |
| Buttons moved when text size changed | Fix the row to the bottom of the screen |
| A dial press can arrive in two ways | Handle both the Enter key (13) and a hidden on-screen button, placed off screen so no green dot shows |
| Dial direction | Key codes 39 and 40 mean forward, 37 and 38 back |
| Notion lists came back without Status | Ask for each property by name |

| Connection trouble | Fix |
|---|---|
| QR code expired (after about 5 minutes) | In a second Terminal tab, run `npx --no-install rapp pair` for a new code |
| Phone stopped receiving updates | In DevTool, tap **Disconnect the computer**, restart `npm run dev`, and scan again |
| A command you type does nothing | That window is running the app. Press **Command + T** for a new tab, then `cd` into your project folder |

## Privacy and safety

- Your token is stored in the app on your phone. Don't put it in code or chats.
- The app should only talk to Notion. It should never create or delete anything, and should change only Status, and only when you press a button.
- Keep the pairing QR code private, and use your home Wi-Fi.
- Never run these commands with `sudo`.
- Check any code before you run it, including code Claude writes. You can ask Claude to explain it.

## Limits

- Text only. Pictures show as `[Picture]`.
- Very long pages are cut after 300 blocks.
- A database loads up to 1,000 pages.
- Notion needs an internet connection.
