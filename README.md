# Drafts

**English** | [Português](README.pt-BR.md)

A guide for creating and comparing versions of a page before changing the project. Drafts
stay only on the developer's machine and use local copies, with no access to the official
system. The guide works with any language, framework, or visual identity.

A tree list shows every draft, organized in folders. Ungrouped drafts are at the root, after
the folders.

![Tree list with every draft on the machine](example/images/en/01-list.png)

Each draft opens in an iframe, separate from the system. A settings panel on the left edge
changes the device, theme, layout, data, and variation. It works with or without the
[DevTools](https://github.com/brBertolli/devtools), which sits on the right edge.

![Draft with the settings panel open on the left edge](example/images/en/03-draft.png)

This repository contains a guide and a working example. It is not a package to install: you
build the tool in your project by following the rules in the guide.

## Main rules

- Each page has only one draft, with several layout, data, and variation options.
- A draft never uses official files, only local copies.
- It uses only fictional data and does not access the system.
- Drafts stay out of Git, builds, and servers. The only exception is limited cloud AI use.
- Access is allowed only in the local environment, on the same machine and, if the project
  has login, for a signed-in user.
- Only what was approved goes into the project, after a preview and confirmation.

> [!IMPORTANT]
> `.gitignore` and `APP_ENV=local` alone do not protect drafts. A local build can include
> them, and a tunnel can make them available on the internet. Follow every protection in the
> guide.

## Get started

1. Download or clone this repository.
2. Open `example/drafts.html` in your browser. It needs no installation or internet
   connection.
3. Read the [guide](drafts.md) and follow
   [Adapting it to a project](drafts.md#adapting-it-to-a-project). Start with the small test.
4. Use the [checklist](drafts.md#checklist) to review the result.

The example shows the design and simulates the actions. It has no server and does not provide
the file isolation, separate port, or safeguards required by the guide.

## What's included

| Content | English | Portuguese |
|---|---|---|
| Guide | [drafts.md](drafts.md) | [drafts.pt-BR.md](drafts.pt-BR.md) |
| Working example | [drafts.html](example/drafts.html) | [drafts.pt-BR.html](example/drafts.pt-BR.html) |
| Screenshots | [images/en](example/images/en) | [images/pt-BR](example/images/pt-BR) |

On GitHub, the example links show the source code. To see an example working, open the
downloaded file in your browser.

## License

Available under the [MIT License](LICENSE). You can use, modify, and distribute this
material. Include the copyright and license notice in all copies or substantial portions.
