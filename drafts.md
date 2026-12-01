# Drafts

**English** | [Português](drafts.pt-BR.md)

A guide for creating, comparing, and approving versions of a page before changing the
project. It covers how to store drafts, keep them isolated, configure them, and bring only
what was approved into the project. It works with any language, framework, or visual
identity.

To see the result, open the [working example](example/drafts.html) in your browser. It needs
no installation or internet connection.

## How to use this guide

1. Copy this guide, the `example/` folder, and the `LICENSE` file into the same folder in
   your project's documentation. This keeps the example links and images working. If you
   copy only one language, remove the link to the other one at the top of the guide.
2. Follow the steps in [Adapting it to a project](#adapting-it-to-a-project).
3. Record your project's choices in another file and keep this guide generic.

Each rule has one of these levels:

- **Required:** part of drafts in every project.
- **Recommended:** the default. A project can change it if it records the reason.
- **Optional:** depends on the project's needs.

If a passage does not state a level, the rule is **required**.

## Overview

A draft is a local, isolated copy of a page, or a new page that does not exist in the
project yet. It uses fictional data and lets you compare structures, content, and visual
versions without changing the official system.

| Part | What it does |
|---|---|
| **List** | Shows every draft on the machine, organized in folders |
| **Draft** | Shows the page in an iframe, separate from the official system |
| **Settings panel** | Changes the device, theme, layout, data, and variation, from the left edge |
| **Tool** | Creates, checks, compares, applies, and deletes, always asking for confirmation when needed |

![Draft with the settings panel open high on the left and the DevTools collapsed low on the right](example/images/en/03-draft.png)

The most important rules are:

1. Each page has **only one draft**. Its versions are kept as variations.
2. The draft uses **only local copies**, never official files.
3. The draft uses **only fictional data** and does not access the system.
4. Drafts stay **only on the developer's machine**. They never go into Git, a build, or a
   server. The only exception is limited [cloud AI](#cloud-ai) use.
5. Drafts can be accessed only **in the local environment and on the same machine**.
6. The project receives **only what was approved**, after a preview and confirmation.

## Folders and files

```text
drafts/
├── _index.json         groups, the drafts in each group, and their order
├── _shared/
│   ├── clone/          copies used by more than one draft
│   └── .base/          originals of those copies
└── orders/
    ├── meta.json       title, route, description, date, and label
    ├── draft.tsx       builds the page and its options
    ├── clone/          copies used only by this draft
    ├── .base/          originals of those copies
    ├── data/           Data options
    └── variations/     versions of the page
```

Names and extensions can vary by technology. `.base/`, `data/`, and `variations/` exist only
when needed.

| Rule | Level |
|---|---|
| Each draft has its own folder | Required |
| All drafts are at the same level, and groups exist only in the index | Required |
| Copies in `clone/` use the same path as the official file | Required |
| `.base/` keeps the original as it was when it was copied; only the tool uses this folder, and nobody edits it | Required |
| Shared copies stay only in `_shared/` | Required |
| A draft does not use another draft's folder, and `_shared/` does not use any draft's files | Required |
| Symbolic links are not allowed | Required |
| Names that start with `_` are reserved, and no draft can use them | Required |
| Changing the title or group does not change the folder's name or location | Required |

For example, `clone/pages/orders.tsx` is the copy of `pages/orders.tsx`, and
`.base/pages/orders.tsx` is the original from that moment.

A new file that may go into the project is kept in `clone/`, at its planned path and without
`.base/`. Files used only to test ideas are kept in `variations/`.

### meta.json

```json
{
  "title": "Orders",
  "route": "/orders",
  "description": "Compare the current list with a card version.",
  "date": "2026-11-27",
  "status": "in-review",
  "set": "orders"
}
```

`route` can be official or planned, and is empty when the page has no route. `status` is one
of the [labels](#labels). `set` is **optional** and identifies related pages that keep the
same choices in the panel.

### Index

`_index.json` is the only file that defines the list's groups and order:

```json
{
  "groups": [
    {
      "name": "Public",
      "drafts": ["home", "about"],
      "groups": [
        { "name": "Account", "drafts": ["sign-in", "create-account"], "groups": [] }
      ]
    },
    { "name": "Admin", "drafts": ["admin-products"], "groups": [] }
  ],
  "root": ["error-page"]
}
```

`drafts` and `root` use each draft's folder name. Groups can follow routes, subroutes, or
system areas, such as public and admin. There are at most **3 levels**.

| Situation | Result |
|---|---|
| The draft is not in the index | It appears at the end of the root. No draft is hidden |
| The index lists a draft that does not exist | The list shows a warning and lets you remove the entry |
| The root order changes, or a draft is moved there | The tool saves the order shown, including drafts that were not in the index |
| The index has an error | The tool does not replace it. All drafts appear at the root, with a warning. Organizing and deleting are blocked until the file is fixed |

## Isolation

### What a draft can use

| File | Allowed? |
|---|---|
| Files in its own folder, except `.base/` | Yes |
| Copies in `_shared/clone/` | Yes |
| External libraries the project already has installed, such as React | Yes |
| A library installed only for the draft | No, because this changes versioned files |
| A package with project code, even in `node_modules` | No. It counts as official |
| Official components, layouts, functions, types, styles, colors, fonts, images, settings, and routes | Only as a copy |
| Another draft's files | No |

The tool looks for each copy in this order:

1. In the draft's own `clone/`.
2. In `_shared/clone/`.
3. If it finds nothing, it **shows an error**. It never uses the official file.

A file in `_shared/` looks only in `_shared/`. If a draft needs a different version, it uses
its own copy.

### Separate page

Copying the components is not enough. If the draft opens inside the system, the official
styles and structure can still change it.

| Rule | Level |
|---|---|
| The draft page does not load the system's structure or styles | Required |
| The tool opens `draft.tsx` and passes it the chosen options | Required |
| The draft imports nothing from the tool, and the tool adds no official components to it | Required |
| The draft opens in an iframe on both desktop and phone, and the panel stays outside it | Required |
| The tool and the draft exchange only [known messages](#messages-between-the-tool-and-the-draft) and check where they came from | Required |
| If the technology allows it, the iframe uses `sandbox="allow-scripts"` without `allow-same-origin` | Recommended |

Without `allow-same-origin`, the draft cannot access the tool's page, cookies, or data saved
in the browser. Do not use `allow-scripts` and `allow-same-origin` together when the iframe
and the tool have the same origin: the page in the iframe could remove the `sandbox`. If the
technology requires the same origin, do not rely on `sandbox`, and apply all the other blocks
in this guide.

> [!IMPORTANT]
> These rules prevent accidental access, but they are not complete protection against
> malicious code. Do not use unknown code in drafts.

### Checks

There are two checks because the first may miss a path built by the code:

1. **Before opening:** the tool checks imports, styles, images, fonts, and symbolic links.
2. **While loading:** it refuses any file outside the draft, `_shared/`, and the allowed
   libraries. It also refuses `.base/`.

If something is blocked, the draft **does not open**. The screen shows the file that made
the request, what it tried to use, and how to fix it.

![Screen explaining which file was blocked and how to fix it](example/images/en/09-blocked.png)

## Data and system access

| Rule | Level |
|---|---|
| Data is fictional. Customer or user data, passwords, tokens, and keys are not allowed | Required |
| The server checks access, but sends the page only the draft's data and files | Required |
| The signed-in user's data never reaches the draft, not even before the page appears | Required |
| Reads use only `data/`. If a response is missing, the request is blocked and a message shows what is missing | Required |
| Actions such as saving, deleting, or paying are simulated, show a discreet message, and disappear on reload | Required |
| A link opens the other page's draft. If there is none or the link is external, a message appears | Required |
| Only links from the DevTools and the drafts tool can leave the draft | Required |
| Cookies and data saved by the page are separate and temporary. Panel choices are saved separately | Required |
| Images and fonts come from local copies | Required |
| External services, such as chat, payments, and analytics, do not load | Required |
| The camera, microphone, location, and notifications are simulated | Required |
| Only files generated by the page itself with fictional data can be downloaded | Required |

Data can come from a temporary test database that contains only fictional data. Generating
data never deletes or replaces a draft.

### Blocked by default

Only what is allowed works. Use two layers:

1. **Simulation:** responds to actions and shows messages. It covers requests, forms, links,
   page changes made by code, new windows, cookies, saved data, and downloads.
2. **Content Security Policy (CSP):** the browser blocks connections that get past the
   simulation. Other CSP rules control scripts, styles, images, and fonts.

| CSP rule | What it blocks |
|---|---|
| [`connect-src`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/connect-src) | Connections made with `fetch`, XHR, WebSocket, EventSource, and `sendBeacon` |
| [`form-action 'none'`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/form-action) | Form submissions. It must be set separately because it does not use the `default-src` value |

These two CSP rules **do not control links, cookies, or data saved in the browser**. Those
cases need the blocks in the simulation.

If the development server needs to update the screen when a file changes, allow only the
exact address used for that. This exception cannot give access to the system.

## Where drafts stay and who can access them

These conditions are **required** and apply together:

1. The project is in the local environment.
2. Access comes from the same machine.
3. The user is signed in, **if the project has login**.

| Situation | List and drafts |
|---|---|
| Local environment, on the same machine, with a signed-in user or in a project without login | Open |
| Project with login and no signed-in user | Do not open |
| Tunnel, local network, or another device | Do not open |
| Staging, production, or any other environment | Do not open, even for someone with permission |

A setting such as `APP_ENV=local` **is not enough**. A tunnel, such as ngrok, can make the
local environment available on the internet.

| Rule | Level |
|---|---|
| The server checks all three conditions on every drafts route and file | Required |
| In projects with login, any signed-in user has access, with no permission check | Required |
| The server accepts only allowed local addresses, such as `localhost` | Required |
| Drafts use a port separate from the system's, and it accepts connections only from the same machine | Required |
| With Docker, this port is also available only on the same machine, for example with `127.0.0.1:PORT:PORT` | Required |
| This port is never used in a tunnel | Required |
| Draft files are served only through this port, including by the development server | Required |
| If local access cannot be confirmed, it is refused | Required |
| The server does not rely only on information sent by the client or by a proxy | Required |

In projects with login, the drafts server checks the session with the system without
receiving user data. At the same address, such as `localhost`, changing the port **does not
separate cookies**. This is why the draft cannot read or change the system's cookies, and the
server uses the session only to check the login, without changing cookies.

A real phone cannot open drafts. Use the simulated phone and, to test on a device, apply the
approved version to the project.

### Protection against publishing

| Where | Required protection |
|---|---|
| **Git** | The whole folder is ignored. A safeguard blocks commits and pushes with drafts, even if they were force-added |
| **Git server** | An automatic check also rejects code with drafts |
| **Build** | Draft code is left out, and official styles do not read the drafts folder, even in builds made on the developer's machine |
| **Other transfers** | The folder is left out of Docker images, archives, copies to servers, and published packages |
| **Before publishing** | The tool checks the final package, including compiled code, styles, and source maps |

If the final check finds a draft or cannot finish, **publishing stops**.

`.gitignore` alone does not protect a build made on the machine. The Git server check happens
only **after** the code gets there, and it does not undo the push. Anyone who controls the
machine can also turn the safeguards off. They are there to prevent mistakes.

### Backup

Backup is **optional**. If there is one, it stays only on the developer's disk, in the
computer or on an external drive, and never in the cloud. The folder also stays out of file
syncing services. Without a backup, deletion is permanent, because drafts are not in Git.

## Addresses

The list is at `/dev/drafts`. Each draft uses that address followed by the official or
planned route:

| Page | Draft address |
|---|---|
| `/orders` | `/dev/drafts/orders` |
| `/orders/1042` and `/orders/1043` | `/dev/drafts/orders/1042` and `/dev/drafts/orders/1043`, with the same draft |
| `/`, in the `home` folder | `/dev/drafts/home`, because `/dev/drafts` is the list |
| No route, in the `error-page` folder | `/dev/drafts/error-page` |

- Pages with parameters use the same draft. Different examples go in Data. Tabs and filters
  also stay in the page's draft.
- A folder name cannot match another draft's address.
- If a route already has a draft, the tool shows which one and does not create another.
- If a manual change duplicates a route, the list shows a warning, and the drafts open by
  folder name until the problem is fixed. If one of those folder names matches the route,
  that address opens that folder. If none matches, the screen asks you to choose one.

The drafts port is different from the system's port, but the path stays the same.

## List

![Tree list, with ungrouped drafts at the root, after the folders](example/images/en/01-list.png)

| Rule | Level |
|---|---|
| A dedicated route shows every draft found on the machine | Required |
| Folders, subfolders, and drafts form a tree in a single block | Required |
| Ungrouped drafts sit directly at the root, **after the folders**, with no "Ungrouped" folder | Required |
| Inside a group, drafts appear before subgroups | Required |
| The list has search by name, route, and description, a label filter, and a "New draft" button | Required |
| Labels can be changed in the list, and the settings icon edits drafts and groups | Required |
| Closed folders stay closed on the next visit | Required |
| An empty group stays in the list until it is removed | Required |
| Each folder shows how many drafts it has, including those in subgroups | Recommended |
| Each draft shows its title, route, label, and date | Recommended |
| The description appears while searching or filtering | Recommended |
| Search ignores case and accents and keeps every folder open | Recommended |
| After an action, focus returns to the item used or moves to the new draft | Recommended |

Organizing the list changes only `_index.json`. No files are moved. On a phone, the date can
be hidden to leave room for the title and label. **(Optional)**

![List on a phone screen](example/images/en/08-list-phone.png)

## Settings panel

The panel is on the left and configures **only the open draft**. The DevTools, if the project
has it, is on the right and gives access to the tools. Keeping them apart makes each one's
purpose clear.

| Rule | Level |
|---|---|
| The icon sits high on the left edge and appears only in drafts | Required |
| The panel closes when you leave it | Required |
| Option lists have a maximum height and scroll internally | Required |
| The panel is always the same size; gray slots fill the places without an option | Required |
| On narrow screens, the desktop view is not available | Required |
| The panel uses its own code and styles and does not depend on the DevTools or official components | Required |

### Position and opening

These rules are **recommended**:

| Feature | Default |
|---|---|
| Height | The top of the icon is 20% below the top edge |
| Icon | A 32 × 24 px tab with adjustment controls, against the edge and with rounded right corners |
| Color | Neutral, at 50% opacity when idle and fully visible on hover, on focus, or when the panel is open |
| How it opens | Click, tap, or keyboard, but not hover |
| Direction | Right and down, from the icon |
| Width | 224 px, or less on a narrow screen |
| Maximum height | Leaves 16 px free at the bottom of the screen; if it does not fit, the whole panel scrolls internally |
| Layer | Below modals and drawers |
| Printing | The panel does not appear |

The tab and the panel work as a single piece:

1. **Opening:** the panel stretches in 320 ms, and the tab moves with it in 280 ms. The
   content starts to appear after 200 ms.
2. **Closing:** the content disappears in 100 ms, and the panel collapses in 200 ms.
3. **Accidental clicks:** options accept clicks only after 320 ms. This delay does not affect
   the keyboard.
4. **Motion:** the curve is `cubic-bezier(0.2, 0.8, 0.2, 1)`. Animation is turned off for
   people who prefer reduced motion.

The open panel can cover the title or the start of the content. That area is visible again
when the panel closes.

### Closing

Closing when you leave the panel is **required**. The other behaviors are **recommended**.
The panel closes when:

- the pointer leaves it, after 200 ms; if the pointer comes back sooner, it stays open;
- the user clicks or taps outside it, including inside the draft;
- keyboard focus moves outside it, including into the draft;
- the user clicks the icon, presses Esc, opens the DevTools, or leaves the draft.

Other behaviors:

- Clicking an option does not close the panel. Choices stay in effect after it closes.
- If the last action was on the keyboard and focus is in the panel, it stays open even if the
  pointer leaves. This keeps it from closing while someone types. If the last action was with
  the mouse, it closes when the pointer leaves.
- Keep track of the last action. Do not rely only on `:focus-visible`: a text field has that
  state even when it is clicked with the mouse.
- If Esc closes the panel while focus is inside it, focus returns to the icon.

The page that contains the iframe does not receive clicks, key presses, or focus changes made
inside it. It may also miss the pointer moving straight from the panel to the iframe. This is
why the draft notifies the tool through
[messages](#messages-between-the-tool-and-the-draft).

### Groups

Groups appear in this order. What each one changes is **required**. The order and controls
are **recommended**:

| Group | What it changes | Control |
|---|---|---|
| Device | Draft width: desktop or phone | Icons |
| Theme | Light or dark theme, only in the draft | Icons |
| Layout | The surrounding structure, such as header and footer, sidebar, or header only | Searchable combobox |
| Data | Content, quantity, profile, and states, such as empty, loading, or failed | Searchable combobox |
| Variations | How the content looks and is organized, with the same data | Vertical list |

Device and Theme sit side by side. Each icon has a tooltip and a screen reader name.
**(Recommended)** On desktop, the iframe fills all the available space. On the simulated
phone, it is 390 px wide. **(Recommended)** The project can add other groups. **(Optional)**

### Fixed size and lists

The height limit, internal scrolling, and gray slots are **required**. The measurements and
other details are **recommended**:

- The variations list has **5 slots** of 32 px, 4 px apart. The project can use 4, as long as
  every draft uses the same number.
- If there are too few options, gray slots complete the list. For example, 3 variations leave
  2 gray slots. They cannot be clicked or focused, and screen readers ignore them.
- If there are more options than slots, the list scrolls internally. A number next to the
  group name shows the total number of options.
- When the panel opens, the list shows the chosen option.
- A long name is cut off with an ellipsis, and the tooltip shows the full name.
- A group without options stays in the panel. The combobox is disabled, with the text "No
  options in this draft", and the list shows only gray slots.
- The combobox list opens over the other groups without changing the panel's size. It shows up
  to 5 items at a time and scrolls internally.

With the measurements in this guide, the width is about 224 px. The height depends on what
the project uses:

| Project | With one row of helpers | Without helpers |
|---|---|---|
| With the DevTools | 500 px | 468 px |
| Without the DevTools, with the [links row](#drafts-and-the-devtools) | 544 px | 512 px |

### Combobox

![Data combobox filtering options while typing](example/images/en/05-search.png)

These rules are **recommended**:

- The list is filtered with each letter. The search ignores case and accents.
- With no results, "No options found" appears, and the current choice does not change.
- The up and down arrow keys move through the list, and Enter chooses the highlighted item.
- The first Esc closes only the list. The second closes the panel.
- If the user leaves without choosing, the field shows the current option again.
- The list stays inside the panel. Do not use the browser's `<select>`: its list can open
  outside the panel and make it close during the choice.
- The field uses `role="combobox"`, and the list uses `role="listbox"` with `role="option"`
  items. `aria-expanded`, `aria-controls`, and `aria-activedescendant` keep screen readers
  informed.
- On touch screens, the field's text is at least 16 px. This prevents some browsers from
  zooming in when it is tapped.

### Narrow screens

![Panel on a narrow screen, with a gray slot in place of the desktop icon](example/images/en/07-phone.png)

Not offering the desktop view on narrow screens is **required**. The other details are
**recommended**:

- Below **768 px** wide, the Desktop option does not appear, and the draft uses the phone
  view.
- The rule is based on the available width, not the type of device. This means it also applies
  to a narrow window on a computer.
- A gray slot takes the icon's place, and the panel keeps its size.
- The previous choice is kept. If there is enough width again, the option reappears with that
  choice.

### Helpers

Helpers are custom shortcuts for testing the draft. They are **optional**, and each project
defines its own. Without helpers, this row does not appear.

If there are helpers, these rules are **recommended**:

- They sit in a row at the **end of the panel**, **aligned to the right**.
- Each one is only a 16 px icon in a 28 × 28 px area, with no text, border, or background.
- Icons use a neutral color and stand out only on hover or focus.
- Each icon has a tooltip and a screen reader name.
- All of the project's drafts use the same helpers, to keep the panel's size.

Helpers never save anything to the system. **(Required)** The example has two, only as an
illustration: **Show toast** and **Reset options**.

## How the options work

Layout, Data, and Variations are independent. Changing one option does not change the others.

1. **Combinations:** every allowed combination works. If there is a "Current" version, it also
   follows Layout and Data, and uses copies, never official files.
2. **Exceptions:** an option that does not work with the others is disabled and explains why.
   Exceptions are kept in `draft.tsx`, with the options.
3. **Profiles:** these go in Data. Combine a profile with another state only when it helps, as
   in "Administrator, no products".
4. **Initial option:** this is the first one in the list. If a saved choice no longer exists
   or does not work with the others, the draft uses a valid combination.
5. **Saved choices:** these are kept in the browser, separately for each draft, including
   Device and Theme. Changing the draft's theme does not change the system's preference.
6. **Shared layout:** the choice applies to every draft that offers the same layout.
7. **Related pages:** drafts with the same `set` keep the same choices. If a page does not have
   the chosen option, it uses its own initial option. **(Optional)**
8. **Address:** it can open a combination with parameters that start with `draft-`, such as
   `?draft-data=empty&draft-variation=cards`, without changing the saved choices. If the user
   changes an option in the panel, only that choice is saved, and its parameter is removed from
   the address.

![Draft with a sidebar in the dark theme and one disabled variation](example/images/en/04-sidebar-dark.png)

Create only the options that help you decide something. For example, 3 layouts, 4 data sets,
and 3 variations make 36 combinations. Automated tests open every allowed combination, and the
main ones are checked visually.

## Messages between the tool and the draft

The tool adds a loader to the page, separate from `draft.tsx`, to exchange these messages:

| From | Message | What it reports |
|---|---|---|
| Tool | `options` | The options in use |
| Draft | `ready` | It can receive the options |
| Draft | `interaction` | Only the type: `hover`, `pointer`, `focus`, or `escape` |
| Draft | `action` | An action was simulated |
| Draft | `navigate` | A link's path |
| Draft | `missing-data` | The path of a read with no response |

| Rule | Level |
|---|---|
| Both sides check who sent the message and ignore unknown messages | Required |
| Messages do not include page content or anything the user typed | Required |
| Paths are sent without the query or hash, which can contain data | Required |
| `hover` is sent when the pointer moves in the draft, at most once every 100 ms and without its position | Recommended |
| `hover` uses the same 200 ms delay to close the panel; late messages are ignored | Recommended |

Check that `event.source` is the other window. When there is an origin, also check
`event.origin` and pass the exact address to `postMessage`. An iframe with `sandbox` and
without `allow-same-origin` has no origin of its own. Only in that case, use `"*"` as the
target, but keep checking `event.source`.

## Drafts and the DevTools

Drafts work with or without the [DevTools](https://github.com/brBertolli/devtools). Neither
depends on the other.

| | Draft settings panel | DevTools |
|---|---|---|
| **Purpose** | Configure the open draft | Open the development tools |
| **Where it appears** | Only in drafts | On every page |
| **Position** | High on the left | Low on the right |
| **How it opens** | Click, tap, or keyboard | Hover, click, tap, or keyboard |

**Without the DevTools**

- The panel has a row with links to the list and the official page. It comes before the
  helpers and is always the same size. If there is no official page, a gray slot takes its
  place.
- The official page has no link to the draft.
- The "Development" link in the list appears only if that page exists.

![Panel without the DevTools, with links to the list and the official page](example/images/en/06-without-devtools.png)

**With the DevTools**

- It also appears on draft pages, **outside the iframe** and with its own files.
- The Drafts item and the link between the official page and the draft are in its menu. These
  links are not repeated in the draft settings panel.
- Only one of the two menus is open at a time, and they do not cover each other.

### Connection

- Links use the full address, including the port, because the system and the drafts use
  different ports.
- The system's server asks the drafts server only for the address that matches the current
  page. It does not read the draft files.
- If the drafts server is off, the link to the draft does not appear, and the system keeps
  working.
- If one of the tools does not exist, the other keeps working without errors.

On the tool's page, the two menus exchange only these events:

| Event | When it happens | Result |
|---|---|---|
| `devtools:open` | The DevTools opens | The draft settings panel closes |
| `drafts:open` | The draft settings panel opens | The DevTools closes |
| `drafts:interaction` | The user interacts with the iframe; it reports only the type | `hover` works like moving the pointer out of the menu; the other types close both menus |

## A draft's life cycle

Copying, updating, applying, and deleting always require confirmation.

### 1. Create

**From an existing page:**

1. The tool shows everything it will copy and asks for confirmation.
2. The page and anything only it uses go to `clone/`. Anything other pages also use goes to
   `_shared/`.
3. Server code, database access, passwords, and keys are never copied. If they are mixed with
   the interface, they are separated without changing the official project.

![Confirmation with the files to be copied and where each one goes](example/images/en/02-copy.png)

**From a new page:** it starts empty or uses copies from `_shared/`. The fictional data can
help plan the backend, but it is not a rule for it.

**When copies already exist:**

- If the copy in `_shared/` is different from the current official file, the developer chooses
  whether to use that copy, make one only for the draft, or update the shared one.
- If the file is in another draft's `clone/`, the new draft does not use that copy. The tool
  copies the official file to `_shared/` or only to the new draft, as the developer chooses.
  The other draft does not change.
- Before changing, updating, or deleting anything in `_shared/`, the tool shows every affected
  draft.

### 2. Follow changes

When an official file changes, the tool only shows a discreet message in the draft's details.
**It never updates the copy on its own.** If the developer asks for the update, it compares
the saved original, the draft, and the current official file before asking for confirmation.

### 3. Approve

The developer chooses a variation. Layout and Variation can be approved separately. Data is
only for testing and never goes into the project.

### 4. Apply

1. The tool compares the saved original, the draft, and the current official file.
2. It shows a preview of only what was approved, without fictional data, other variations, or
   panel code.
3. The change is applied only after confirmation.
4. If there is a conflict, or if what was approved cannot be safely separated, **nothing is
   saved**. The change goes through normal development.
5. After it is applied, the change goes through the project's tests and review.

Official code **never imports anything from a draft**.

### 5. Start another round

Updating the copies and the "Current" version is optional and requires confirmation. New ideas
are added as variations, and the old ones stay until they are deleted.

### 6. Delete

The tool shows what has not been applied yet, warns that deletion may be permanent, and asks
for confirmation. The draft is also removed from the index. Copies in `_shared/` stay there,
and those that are no longer used are only pointed out.

## Labels

Each draft has one of these labels. The values can be used in `meta.json`:

| Label | Value | When to use it |
|---|---|---|
| **In progress** | `in-progress` | Ideas are still being created. This is the initial label |
| **In review** | `in-review` | It is ready to be evaluated |
| **Approved** | `approved` | The choice was made, but it is not in the project yet |
| **Implemented** | `implemented` | The approved version is in the project and passed its tests |
| **Discarded** | `discarded` | None of the ideas will be used, but the draft stays in the list until it is deleted |

A new round goes back to **In progress**. Changing the label **never applies changes or deletes
the draft**.

## Cloud AI

Cloud AI can work on drafts, with limits. **The parts it reads are sent to the provider**,
even if the files stay on the computer. This is the only exception to keeping everything on the
machine. The provider may store or use this content depending on the plan, settings, and terms
of service.

Before using it, the developer checks the provider's and the client's rules. If this use is not
allowed, only local AI is used. A local check also looks for real data, passwords, tokens, and
keys beforehand, but it may not find everything.

### Instructions for AI

Copy these rules into the project's AI instructions. They are **required**, but they **do not
replace the technical safeguards**:

```text
- Read or change a draft only when the developer asks.
- Read only the files the task needs.
- Use only fictional data. If you find real data, passwords, tokens, or keys, stop and
  say so without repeating them.
- Do not send the drafts folder to cloud sessions, remote repositories, or storage
  services.
- Do not publish drafts, screenshots, or pieces of code on pages, artifacts, or links,
  even private ones.
- Use screenshots only in the conversation, when the task needs them, and only with
  fictional data.
- Do not send the content to other websites, integrations, or external tools.
- Do not include code or project information in web searches.
- Never use an official file in a draft. Use a copy in clone/ or _shared/clone/.
- Do not edit .base/, create symbolic links, install a library only for a draft, or turn
  off protections.
- Do not copy, update, apply, or delete anything without confirmation.
```

## Adapting it to a project

### 1. Run a small test

Before creating drafts for the whole project, test one page with the same technology. Check the
separate page, the iframe, both checks, the port, the login, and the build. Also test dialogs,
focus, shortcuts, and scrolling inside the iframe. Continue only when every protection works.

### 2. Prepare the folder and safeguards

Choose where the folder will go. Before creating the first draft, set up `.gitignore`, the Git
safeguards, the build, Docker, other transfers, and the final check.

### 3. Create the drafts server

Use a separate port that accepts connections only from the same machine. Check access on every
route and file. In projects with login, check the session without receiving user data.

| Technology | What to watch for |
|---|---|
| Laravel with Vite | Do not load drafts through the main entry point or include their folder in its styles. Data shared with every page cannot reach the drafts |
| Next.js | A route inside the system can also use its main layout and styles. Use a separate application. `NODE_ENV` alone is not enough to identify the local environment |
| Static site | Use a server only for development and leave drafts out of the published version |
| Others | Make sure the official structure, styles, data, and routes are left out |

### 4. Create the tool

Build the checks, list, iframe loader, messages, simulation, and life cycle steps. In the
example, the panel's configuration is in `DRAFT_PANEL`:

| Field | What it defines |
|---|---|
| `slots` | The number of slots in the lists |
| `closeDelay` | The delay before closing, in milliseconds |
| `readyDelay` | The delay before options accept clicks; it must match `--draft-open` |
| `groups` | Groups, controls, and an option's minimum width (`minWidth`) |
| `helpers` | Helpers; if the list is empty, the row does not appear |

Each draft provides its own options and exceptions. An exception lists the choices that do not
work together and explains why:

```js
const conflicts = [
  {
    when: { layout: "sidebar", variation: "summary" },
    reason: "Sidebar and Summary on the side don't fit together."
  }
];
```

### 5. Apply the visual identity

The list and the panel use only `--draft-*` tokens. Set their values in the light and dark
themes. You can copy the project's colors, but do not connect these tokens to the official
styles. This keeps them isolated.

| Tokens | What they control |
|---|---|
| `--draft-bg`, `--draft-surface`, `--draft-text`, `--draft-muted` | Backgrounds and text |
| `--draft-border`, `--draft-field`, `--draft-hover` | Borders, fields, and hover background |
| `--draft-focus`, `--draft-on-focus` | Focus, the main button, and its text |
| `--draft-notice`, `--draft-notice-text`, `--draft-danger` | Warnings and dangerous actions |
| `--draft-in-progress`, `--draft-in-review`, `--draft-approved`, `--draft-implemented`, `--draft-discarded` | Label colors |
| `--draft-radius`, `--draft-font`, `--draft-z` | Corner radius, font, and layer |
| `--draft-top`, `--draft-tab-width`, `--draft-tab-height`, `--draft-panel-width` | Panel position and size |
| `--draft-open`, `--draft-close`, `--draft-ease` | Panel animation |

### 6. Record the project's choices

Create another file, such as `drafts-project-name.md`, with:

- the folder's location, the port, and the allowed addresses;
- how access and login are checked;
- the allowed libraries and the screen update exception, if there is one;
- the safeguards for Git, the build, and each way of publishing;
- the groups, layouts, helpers, and DevTools connection, if there is one;
- the cloud AI rules;
- the recommendations that changed and why;
- the results of the small test, open questions, and decision history.

## Checklist

### Isolation and data

- [ ] The draft uses only its own folder, except `.base/`, copies in `_shared/clone/`, and
      external libraries that are already installed.
- [ ] Tests try to use each type of forbidden file and confirm that it is blocked.
- [ ] In a test project, changing an official file does not change the draft.
- [ ] The page does not load the system's structure, styles, or shared data.
- [ ] The signed-in user's data does not appear in the draft or in the server's response.
- [ ] Tests try each type of way out and fail if any request reaches the system or an external
      service.
- [ ] A read with no response is blocked and shows what is missing.
- [ ] Messages that are unknown or come from somewhere else are ignored.

### Access and publishing

- [ ] Drafts open only in the local environment, on the same machine and, if the project has
      login, for a signed-in user.
- [ ] Tests confirm that another address, another device, and a tunnel to the system do not
      give access to the drafts or their files.
- [ ] The drafts port accepts connections only from the same machine, including with Docker.
- [ ] The draft does not read or change the system's cookies.
- [ ] The Git safeguards block a force-added draft.
- [ ] A test draft is not included in the build's code, styles, or source maps.
- [ ] Tests cover every way the project is published.
- [ ] Publishing stops if the final check finds a draft or does not finish.
- [ ] If there is a backup, it stays only on the developer's disk.

### List and addresses

- [ ] Every draft found appears in the list, even if it is not in the index.
- [ ] Ungrouped drafts are at the root, after the folders.
- [ ] An error in the index does not make the tool replace it.
- [ ] The list shows duplicate routes and entries without a draft.
- [ ] The tool does not create two drafts for the same route.
- [ ] The home page, routes with parameters, and pages without a route open at the right
      address.
- [ ] Organizing the list does not move files.

### Panel and options

- [ ] The panel is high on the left and does not depend on the DevTools.
- [ ] The panel closes when you leave it, even if the pointer moves straight to the iframe.
- [ ] A click, focus, or Esc inside the iframe also closes the panel.
- [ ] The panel is always the same size, with few or many options.
- [ ] Lists have a maximum height and scroll internally, and gray slots fill the gaps.
- [ ] On narrow screens, the desktop view is not available.
- [ ] Every allowed combination works, and the others explain why they are blocked.
- [ ] Opening a combination from the address does not change the saved choices.
- [ ] With the DevTools, only one menu is open at a time. Without it, the links are in the
      draft settings panel.
- [ ] The panel and the list work with a mouse, touch, and a keyboard, in the light and dark
      themes.
- [ ] The preference for reduced motion is respected.

### Life cycle and AI

- [ ] Copying, updating, applying, and deleting require confirmation.
- [ ] Before a change in `_shared/`, the affected drafts are shown.
- [ ] A conflict does not change any files.
- [ ] Only what was approved goes into the project, without fictional data or other variations.
- [ ] Official code imports nothing from the drafts.
- [ ] Changing the label does not apply changes or delete the draft.
- [ ] The AI instructions are in the project, and the provider's and client's rules have been
      checked.

## About the example

The [working example](example/drafts.html) uses a fictional store created only for this guide.
Everything is in a single file, and nothing is sent outside the page.

- **Demo controls:** these simulate the environment, login, DevTools, type of access, and an
  error in the index. They also change the theme and the number of Orders variations. They are
  not part of the tool and were hidden in the screenshots.
- **What to try:** Orders has several options and one disabled combination. Order details keeps
  the same choices. Coupons shows a blocked file. Profile and New profile use the same route.
- **What to reuse:** blocks **1** and **2**, in the CSS and JavaScript, are references for the
  panel, the list, and the iframe. Block **3** and the simplified DevTools are only for the
  demo.
- **What is saved:** panel choices and closed folders are saved in the browser. Other changes
  disappear on reload.
- **Iframe:** the example uses `sandbox` and a CSP in a real iframe. Its content is in the same
  file, in a `<template>`, rather than in a draft folder.
- **Limit:** the example has no server or draft files. It shows the design and simulates the
  actions, but it **does not provide the file isolation, separate port, or safeguards**
  required by this guide. The block in Coupons is also simulated. Addresses use `#` instead of
  real routes.

The example and screenshots are also available in Portuguese. If the example changes, update
both versions and retake the screenshots in `example/images/`. If the example and the text
differ, follow the text.
