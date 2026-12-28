# Tags for Markdown: Enhanced Styled Labels for Obsidian

Add visual flair to your Markdown documents with custom tag styles! **Tags for Markdown** lets you highlight and style labels within Markdown documents using simple syntax, customizable colors, and optional arrow indicators—all within Obsidian.

Also available for [VS Code](https://github.com/binarynoir/vscode-markdown-tags) and [VitePress](https://github.com/binarynoir/vitepress-markdown-tags).

[Documentation and live demo](https://binarynoir.com/plugins/markdown-tags/obsidian)

[![Support me on Buy Me a Coffee](https://img.shields.io/badge/Support%20me-Buy%20Me%20a%20Coffee-orange?style=for-the-badge&logo=buy-me-a-coffee)](https://buymeacoffee.com/binarynoir)
[![Support me on Ko-fi](https://img.shields.io/badge/Support%20me-Ko--fi-blue?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/binarynoir)
[![More tools](https://img.shields.io/badge/Website-binarynoir.com-8c8c8c?style=for-the-badge)](https://binarynoir.com)

![obsidian-markdown-tags](./screenshot.png)

## Features

### 🎨 Styled Tags

Highlight and style tags with ease using predefined or custom styles.

### 🖌️ Customizable Colors

Use predefined colors or specify custom hex codes for both background and foreground colors, enabling unlimited styling options.

### 📄 Flexible Syntax

Simple, flexible syntax options:

You can use either the `|` (pipe) or `/` (slash) character as a separator between tag components:

```markdown
((tag|label))
((tag/label))
((tag|label|background-color))
((tag/label/background-color))
((tag|label|background-color|foreground-color))
((tag/label/background-color/foreground-color))
((<tag|label)) <!-- Adds an arrow to the left -->
((<tag/label)) <!-- Adds an arrow to the left -->
```

> **Note:** Both `|` and `/` are supported as separators. Use whichever you prefer or fits your workflow. This is especially useful when using tags within markdown tables.

### 🌈 Supports a Variety of Colors

Choose from predefined colors (`grey`, `green`, `orange`, etc.) or use custom hex codes to suit your design preferences.

---

## Getting Started

1. **Install** the plugin from the Obsidian Community Plugins.
2. **Enable** the plugin in the Obsidian settings.
3. **Add Tags** in your Markdown files using the syntax below.

### Basic Syntax Examples

#### Status Tags

```markdown
((tag|todo)) ((tag|in-progress|#ffcc00)) ((tag|done|#28a745|#ffffff))
```

#### Arrowed Tags

```markdown
((<tag|planned)) ((<tag|custom test))
```

#### Customizing Colors

```markdown
((tag|background|#ff4500)) ((tag|foreground||#ff6347)) ((tag|both colors|#32cd32|#ffffff))
```

---

## Tags and Colors

Available supported tags: **todo**, **planned**, **in-progress**, **doing**, **done**, **tip**,
**on-hold**, **tbd**, **proposed**, **draft**, **wip**, **mvp**,
**blocked**, **canceled**, **error**, **warning**, **warn**

For each tag, the following colors are available: **grey**, **green**, **yellow**, **orange**, **blue**, **purple**, **red**.

See Examples Markdown Documents

### Tag Examples

#### TODO

- `((tag|todo|grey))`
- `((tag|todo|green))`
- `((tag|todo|yellow))`
- `((tag|todo|orange))`
- `((tag|todo|blue))`
- `((tag|todo|purple))`
- `((tag|todo|red))`

#### PLANNED

- `((tag|planned|grey))`
- `((tag|planned|green))`
- `((tag|planned|yellow))`
- `((tag|planned|orange))`
- `((tag|planned|blue))`
- `((tag|planned|purple))`
- `((tag|planned|red))`

#### IN-PROGRESS

- `((tag|in-progress|grey))`
- `((tag|in-progress|green))`
- `((tag|in-progress|yellow))`
- `((tag|in-progress|orange))`
- `((tag|in-progress|blue))`
- `((tag|in-progress|purple))`
- `((tag|in-progress|red))`

#### DOING

- `((tag|doing|grey))`
- `((tag|doing|green))`
- `((tag|doing|yellow))`
- `((tag|doing|orange))`
- `((tag|doing|blue))`
- `((tag|doing|purple))`
- `((tag|doing|red))`

#### DONE

- `((tag|done|grey))`
- `((tag|done|green))`
- `((tag|done|yellow))`
- `((tag|done|orange))`
- `((tag|done|blue))`
- `((tag|done|purple))`
- `((tag|done|red))`

#### TIP

- `((tag|tip|grey))`
- `((tag|tip|green))`
- `((tag|tip|yellow))`
- `((tag|tip|orange))`
- `((tag|tip|blue))`
- `((tag|tip|purple))`
- `((tag|tip|red))`

... _(repeat as necessary for remaining tags: on-hold, tbd, proposed, draft, mvp, etc.)_

---

### With Arrow (using `((<tag|label|bgcolor))`)

#### MVP

- `((<tag|mvp|grey))`
- `((<tag|mvp|green))`
- `((<tag|mvp|yellow))`
- `((<tag|mvp|orange))`
- `((<tag|mvp|blue))`
- `((<tag|mvp|purple))`
- `((<tag|mvp|red))`

... _(repeat as necessary for remaining tags: on-hold, tbd, proposed, draft, mvp, etc.)_

---

## Advanced Options

### CSS Integration

To change how tags look, add a [CSS snippet](https://help.obsidian.md/snippets) to your vault. Changes to the plugin's own `styles.css` are lost when the plugin updates. Each color is a CSS variable, `--bn-bg` for the background and `--bn-fg` for the text:

```css
.bn-tags.green {
	--bn-bg: #2e8555;
}
```

A label with its own color uses its name as the class, such as `.bn-tags.done`.

### Error Handling

An invalid color is ignored: the tag keeps its label's color, or `grey` if the label has none.

---

## How to install the plugin

- Download the [Latest release](https://github.com/binarynoir/obsidian-markdown-tags/releases/latest)
- Extract the `obsidian-markdown-tags` folder from the zip to your vault `<vault>/.obsidian/plugins/`

### Manually installing the plugin

Copy over main.js, styles.css, manifest.json to your vault VaultFolder/.obsidian/plugins/obsidian-markdown-tags/.

---

## Related projects

The same `((tag|label|color))` syntax is available in other tools. The
[VS Code extension](https://github.com/binarynoir/vscode-markdown-tags) is the
main project: start there for the syntax reference and to report issues
common to all of them.

| Project                                                                          | Where it works     |
| -------------------------------------------------------------------------------- | ------------------ |
| [vscode-markdown-tags](https://github.com/binarynoir/vscode-markdown-tags)       | Visual Studio Code |
| [obsidian-markdown-tags](https://github.com/binarynoir/obsidian-markdown-tags)   | Obsidian           |
| [vitepress-markdown-tags](https://github.com/binarynoir/vitepress-markdown-tags) | VitePress 2 sites  |

---

## Contributing

Issues, feature requests and pull requests are welcome. See [Feedback and support](#feedback-and-support).

### Development

```bash
npm install
npm run build
cp main.js manifest.json /path/to/your/vault/.obsidian/plugins/obsidian-markdown-tags
```

### Release

### Releasing new releases

- Update the changelog with new features and fixes
- Commit all changed files and create a pull request
- Update the `manifest.json` with the new version number, such as `1.0.1`, and the minimum Obsidian version required for your latest release.
- Update the `versions.json` file with `"new-plugin-version": "minimum-obsidian-version"` so older versions of Obsidian can download an older version of your plugin that's compatible.
- Create new GitHub release using the new version number as the "Tag version". Use the exact version number, don't include a prefix `v`. See here for an example: https://github.com/obsidianmd/obsidian-sample-plugin/releases
- Upload the files `manifest.json`, `main.js`, `styles.css` as binary attachments. Note: The manifest.json file must be in two places, first the root path of your repository and also in the release.
- Publish the release.

> You can simplify the version bump process by running `npm version patch`, `npm version minor` or `npm version major` after updating `minAppVersion` manually in `manifest.json`.
> The command will bump version in `manifest.json` and `package.json`, and add the entry for the new version to `versions.json`

```bash
git checkout main
git pull
git tag -a x.y.z -m "x.y.z"
git push --tags
```

The release will automatically be drafted.

## License

MIT License

---

## Feedback and support

Bug reports, feature requests and questions are all welcome. Please open them on this project's [GitHub issue tracker](https://github.com/binarynoir/obsidian-markdown-tags/issues):

- **Found a bug?** [Report it](https://github.com/binarynoir/obsidian-markdown-tags/issues/new?labels=bug&title=Bug%3A%20). Include your version and the steps to reproduce it.
- **Have an idea?** [Request a feature](https://github.com/binarynoir/obsidian-markdown-tags/issues/new?labels=enhancement&title=Feature%20request%3A%20). Tell us what you are trying to do.
- **Something else?** [Browse open issues](https://github.com/binarynoir/obsidian-markdown-tags/issues) to see if it has already been raised.

Pull requests are welcome too.

<!-- binarynoir:more:start (generated from binarynoir.github.io/products.json) -->

## More from BinaryNoir

<p align="center">
  <a href="https://binarynoir.com">
    <img alt="BinaryNoir" src="https://binarynoir.com/logo-horizontal.png" width="320">
  </a>
</p>

Tags for Markdown for Obsidian is one of a family of open-source tools from BinaryNoir.

**Pairs well with Tags for Markdown for Obsidian**

- [Tags for Markdown for VS Code](https://binarynoir.com/plugins/markdown-tags/vscode): status badges in the VS Code Markdown preview
- [Markdown Tags](https://binarynoir.com/plugins/markdown-tags/): inline status badges and tagged-pages lists

**New:** [Blog for Vite](https://binarynoir.com/plugins/vite-blog): a Markdown blog for a plain Vite site, with search, feeds and a strict CSP

**See them all:** VitePress plugins, Vite plugins, editor extensions and command-line tools, with documentation and live demos, at **[binarynoir.com](https://binarynoir.com)**.

<!-- binarynoir:more:end -->

## Author

John Smith III, [BinaryNoir](https://binarynoir.com). Thanks to all contributors and users for their support and feedback.
