# Zerm

Zerm is a minimalist, dark theme for [Zola](https://www.getzola.org/), a static site generator. It is based on Radek Kozieł's [Terminal Theme for Hugo](https://github.com/panr/hugo-theme-terminal) and also draws on Paweł Romanowski's [Terminimal theme for Zola](https://github.com/pawroman/zola-theme-terminimal).

[View the live demo](https://zerm.ejmg.now.sh/) **[demo link may no longer work]**

![Zerm theme preview](zerm-preview.png)

## Features

Zerm includes:

- Theme colors
- Article tables of contents
- KaTeX mathematical typesetting
- Tags and categories
- A configurable navigation menu
- Disqus comments
- Layout options
- Custom styling

## Requirements

- Zola 0.8.0 or later **[not tested with the latest Zola version]**.
- Git, if you want to install or update the theme by cloning its repository.

## Installation

1. Open a terminal in the root directory of your Zola site.
2. If your site does not already have a `themes` directory, create one in the site root:

    ```sh
    mkdir themes
    ```

3. Change to the `themes` directory:

    ```sh
    cd themes
    ```

4. Clone the Zerm repository:

    ```sh
    git clone https://github.com/ejmg/zerm.git
    ```

5. Return to your site's root directory:

    ```sh
    cd ..
    ```

6. Open your site's `config.toml` file and add `theme = "zerm"` at the top level, not inside the `[extra]` section:

    ```toml
    theme = "zerm"
    ```

7. Save the file. Start Zola's local preview server from your site's root directory:

    ```sh
    zola serve
    ```

8. Open the local address shown in your terminal. By default, it is [http://127.0.0.1:1111](http://127.0.0.1:1111). You should see your site using the Zerm theme.

## Configuration

Add Zerm-specific settings to the `[extra]` section of your site's `config.toml`. These settings and defaults come from Zerm's [`config.toml`](https://github.com/ejmg/zerm/blob/master/config.toml). Add only the values you want to change.

| Setting | Default | Description |
| --- | --- | --- |
| `author` | `"you!"` | Author name shown when `show_author` is enabled. |
| `show_author` | `false` | Shows the author's name in post metadata. |
| `show_categories` | `true` | Shows post categories in metadata. |
| `show_tags` | `true` | Shows post tags in metadata. |
| `theme_color` | `"orange"` | Theme color: `orange`, `blue`, `red`, `green`, or `pink`. |
| `custom_css` | Not set | Custom `.sass` or `.scss` stylesheet in `sass/`. Sass extends CSS with features such as variables and nesting. |
| `show_menu_items` | `2` | Number of desktop menu items; `0` shows only the submenu button. |
| `full_width` | `false` | Makes the theme use the full screen width. |
| `center` | `false` | Centers the theme at its default width. |
| `favicon` | Not set | Custom favicon in the root of `static/`. |
| `og_preview_img` | Not set | Link-preview image in the root of `static/`. |
| `logo_text` | `"zerm"` | Sets the text displayed in the top-left corner of the website. |
| `logo_home_link` | `"/"` | Sets the destination of the logo link. |
| `main_menu` | About, Contact, and Google examples | Menu links with a URL and name. Include `$BASE_URL/` in internal URLs. |
| `menu_more` | `"show more"` | Drop-down label when menu items exceed `show_menu_items`. |
| `read_more` | `"read more"` | Sets the text displayed after a post's teaser. |
| `enable_katex` | `true` | Enables KaTeX, a library that displays mathematical notation on web pages. |
| `disqus` | `{ enabled=false, short_name="" }` | Disqus settings. Set `enabled = true` and provide your Disqus short name. |

For the full setting descriptions, see the comments in Zerm's [`config.toml`](https://github.com/ejmg/zerm/blob/master/config.toml).

## Enable mathematical typesetting

Zerm uses KaTeX to display mathematical notation. KaTeX is enabled by default, but a page must opt in before Zerm loads the math assets for it. Add `math = true` to the `[extra]` section in that page's TOML front matter. Front matter is the settings block at the top of a content file, between the `+++` lines.

For example, add the following to an article such as `content/my-article.md`:

```toml
+++
title = "My article"

[extra]
math = true
+++
```

Pages without `math = true` do not load the math assets.

## Enable a table of contents

You can enable a table of contents (ToC) for one article or for all articles.

To enable it for one article, add `ToC = true` to the `[extra]` section in that article's front matter:

```toml
+++
title = "My article"

[extra]
ToC = true
+++
```

To enable a table of contents for all articles, add `ToC = true` to the `[extra]` section of your site's `config.toml` file:

```toml
[extra]
ToC = true
```

## Troubleshooting and support

- **Zola version:** Zerm's `theme.toml` specifies Zola 0.8.0 as the minimum version. Compatibility with the latest Zola version has not been tested.
- **Theme directory:** Check that the repository is in your site's `themes/zerm` directory.
- **Theme setting:** Check that `theme = "zerm"` appears at the top level of your site's configuration file, not inside `[extra]`.
- **Supported settings:** Check the comments in Zerm's [`config.toml`](https://github.com/ejmg/zerm/blob/master/config.toml) for the supported settings and their defaults.
- **Still having trouble?** If something is unclear or does not work as expected, [open an issue on GitHub](https://github.com/ejmg/zerm/issues).

## Contributing

Pull requests are welcome. You can submit a [pull request on GitHub](https://github.com/ejmg/zerm/pulls).

## License

Zerm is released under the MIT License. See [`LICENSE.md`](LICENSE.md) for details.
