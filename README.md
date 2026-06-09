English | [简体中文](README_zh_CN.md)

# Asri-w

Asri-w is a personal export-focused variant of [mustakshif/Asri](https://github.com/mustakshif/Asri) for [SiYuan](https://github.com/siyuan-note/siyuan). It keeps Asri's refined interface foundation and adds a small set of styles for HTML pages exported from SiYuan.

The purpose of this branch is practical: exported notes should carry the same visual intent as the original document. Covers, title icons, and code blocks are treated as part of the page design rather than incidental output.

![HTML export cover preview](docs/export-cover.png)

## About Asri

[Asri](https://github.com/mustakshif/Asri) is a modern SiYuan theme by mustakshif. It is known for a calm editing environment, careful light and dark mode treatment, subtle material effects, and a layout system that keeps the interface out of the way while writing.

Asri-w builds on that work. It does not try to replace the upstream theme; it keeps the original structure and narrows its own changes to the export experience needed in this workspace.

## Features

### Exported Title Icons

When an exported H1 title includes a SiYuan icon attribute, Asri-w renders the icon above the title card. This keeps the document identity visible in shared HTML pages, especially for course notes, topic summaries, and long-form articles.

### 3:1 Export Covers

HTML export covers are tuned around a 3:1 header image. Wide illustrations and diagrams can sit at the top of the page, followed by a soft wave transition and a centered title card. The result is closer to a finished article page than a raw export.

### macOS-Style Code Blocks

Code blocks use a macOS-inspired frame with window dots, a language label, and a restrained copy control. The style is intended for technical notes and tutorials where code needs to remain readable and visually settled after export.

![macOS-style code block preview](docs/code-block.png)

## Installation

1. Download and extract the theme package.
2. Open SiYuan.
3. Go to `Settings - Appearance - Theme`.
4. Open the theme folder from that page.
5. Move the extracted `Asri-w` folder into the theme folder.
6. Restart SiYuan.
7. Return to `Settings - Appearance - Theme` and select `Asri-w`.

## Usage

- Set a wide document cover before exporting HTML. A 3:1 image gives the most consistent result.
- Add a SiYuan icon to the document title if the exported title card should include an icon.
- Set language names on code blocks so the exported code header can display them.
- Export the document as HTML from SiYuan. The export cover, title card, and code block styles are applied by the theme CSS.

## Notes

- This branch is maintained for personal use and a specific HTML export workflow.
- Export styles depend on SiYuan's current exported HTML structure and may need adjustment if that structure changes.
- For the full upstream theme and ongoing original updates, use [mustakshif/Asri](https://github.com/mustakshif/Asri).

## Credits

Asri-w is based on [Asri](https://github.com/mustakshif/Asri) by mustakshif. Thanks to the original author for the design foundation and theme architecture.

## License

See [LICENSE](LICENSE).
