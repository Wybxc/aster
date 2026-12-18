# Aster

A Typst-native static site generator, inspired by [Astro](https://astro.build/).

Aster brings [Typst](https://typst.app/) to the web. Write your pages, articles, layouts, and components in Typst, and let Aster turn them into a complete static website, with routing, content collections, asset processing, and file generation built in.

Typst is more than a markup language: it is also a programmable typesetting system. Aster builds on both aspects, allowing you to use the same language for writing content, composing HTML, defining templates, and generating pages from structured data.

[Documentation](https://wybxc.github.io/aster/) · [Examples](https://github.com/Wybxc/aster/tree/main/examples) · [Crates.io](https://crates.io/crates/aster-ssg)

## Features

- **Typst-native authoring.** Write prose, mathematics, code blocks, HTML elements, and reusable components in Typst.
- **File-based routing.** Define static and dynamic routes through your directory structure, with named and catch-all parameters.
- **Content collections.** Organize Typst documents into collections and access their metadata and rendered content lazily.
- **Component composition.** Build reusable layouts and UI components using ordinary Typst functions, with colocated styles and scripts.
- **Asset processing.** Bundle CSS, optimize images, highlight code, and publish resources with content-addressed filenames.
- **CSS and JavaScript integration.** Use plain CSS and JavaScript, or integrate Tailwind CSS and ES modules through external tools.
- **Custom file generation.** Generate Atom feeds, sitemaps, search indexes, and other files from your rendered pages using Typst.
- **Incremental builds.** Reuse compilation results across builds through Typst's dependency tracking and memoization.
- **Live development.** Preview your site locally with automatic rebuilding and browser reload.
- **Relocatable output.** Deploy the same generated site at a domain root or under a subdirectory without rebuilding.

## Installation

Install Aster using Cargo:

```sh
cargo install aster-ssg --locked
```

Alternatively, install a prebuilt binary with [cargo-binstall](https://github.com/cargo-bins/cargo-binstall):

```sh
cargo binstall aster-ssg
```

Prebuilt binaries are also available on the [Releases](https://github.com/Wybxc/aster/releases) page.

Aster embeds the Typst compiler and does not require a separate Typst installation or a Node.js runtime. Tailwind CSS and ES module bundling require the external `tailwindcss` and `esbuild` executables, respectively.

## Getting started

Create a new project and start the development server:

```sh
aster init my-site
cd my-site
aster dev
```

Open http://localhost:4321/ in your browser.

Edit `pages/index.typ` to start building your site. Aster automatically rebuilds the affected pages and refreshes the browser after a successful build.

When you are ready to publish:

```sh
aster build
```

The generated website is available in `dist/`, ready to deploy to any static hosting service.

## A page in Typst

Every `.typ` file under `pages/` defines an HTML page template. A minimal page might look like this:

```typst
#html.html(lang: "en")[
  #html.head[
    #html.meta(charset: "utf-8")
    #html.title[Hello, Aster!]
  ]
  #html.body[
    = Hello, Aster!

    This website is written in *Typst*.

    Here is a little mathematics:

    $ integral_0^1 x^2 dif x = 1/3 $
  ]
]
```

Save this as `pages/index.typ`, and Aster will compile it to `dist/index.html`.

You can extract common layouts into Typst functions, import reusable components, and use Typst's scripting facilities to construct pages programmatically. Ordinary Typst markup and explicit HTML elements can coexist in the same document.

## Project structure

A typical Aster project looks like this:

```text
my-site/
├── aster.toml
├── assets/
├── components/
├── content/
├── generate/
├── pages/
├── public/
├── styles/
├── templates/
└── dist/
```

Only `aster.toml` and `pages/` are required.

| Directory | Purpose |
| --- | --- |
| `pages/` | Static and dynamic HTML page templates |
| `content/` | Typst documents organized into content collections |
| `generate/` | Typst generators for non-page output files |
| `assets/` | Images, fonts, and other project resources |
| `styles/` | CSS stylesheets |
| `components/` | Reusable Typst components |
| `templates/` | Shared page layouts |
| `public/` | Files copied unchanged to the output directory |
| `dist/` | Generated static website |

Components and templates are ordinary Typst modules. Their directory structure is a convention rather than a framework requirement.

### Routing

Routes are derived from the files under `pages/`:

| Template | Output |
| --- | --- |
| `pages/index.typ` | `/index.html` |
| `pages/about.typ` | `/about.html` |
| `pages/about/index.typ` | `/about/index.html` |
| `pages/posts/[slug]/index.typ` | `/posts/:slug/index.html` |
| `pages/docs/[...path]/index.typ` | `/docs/:path/index.html` |

Dynamic templates declare their route parameters through Typst metadata. This makes it possible to generate pages from content collections, pagination rules, or arbitrary data computed in Typst.

### Content collections

Content collections separate the documents you write from the pages that present them.

For example, a blog can keep its articles under `content/posts/` and use a single dynamic page template to render every article. Each entry can provide structured frontmatter alongside its Typst content:

```typst
#metadata((
  title: "My first post",
  date: datetime(year: 2026, month: 1, day: 1),
  tags: ("typst", "web"),
)) <aster-frontmatter>

This is my first post, written in Typst.
```

Aster exposes collection entries to page templates through lazy metadata and rendering functions. The same collection can be used to build individual article pages, archives, tag indexes, and feeds.

### Generators

Not every file on a website is an HTML page. Typst programs under `generate/` produce files at exact output paths:

```text
generate/
├── atom.xml.typ
├── sitemap.xml.typ
└── robots.txt.typ
```

Generators run after page rendering and can inspect the final HTML and extracted content of the generated pages. They can emit either text or binary data.

For tasks that require external tools, Aster also supports configurable postprocessing commands that operate on the staged website before publication.

## Design philosophy

Aster takes inspiration from Astro's content-oriented approach to building websites, but uses Typst as its primary authoring and composition language.

Rather than introducing a separate template language, frontmatter format, or component syntax, Aster relies on Typst's existing facilities: markup for content, functions for composition, scripting for computation, and metadata for communicating with the build system.

Features such as pagination, taxonomies, navigation, and feeds can therefore be implemented as reusable Typst functions and templates instead of requiring dedicated framework abstractions.

Aster handles the parts that belong to a static site generator: discovering routes, managing dependencies, processing resources, and publishing the output. The structure and presentation of the website remain under your control.

The result is a static website with no required client-side framework. JavaScript can be added wherever interactivity is needed.

## Examples

The repository includes several example projects, ranging from minimal demonstrations to complete websites.

| Example | Description |
| --- | --- |
| [Minimal](examples/minimal/) | The smallest Aster project |
| [Basics](examples/basics/) | Layouts, components, styles, and assets |
| [Blog](examples/blog/) | Articles, dynamic routes, Atom feeds, and sitemaps |
| [Documentation](examples/docs/) | Hierarchical navigation and tables of contents |
| [Journal](examples/journal/) | Pagination, tags, archives, and feeds |
| [Portfolio](examples/portfolio/) | Nested content collections and project pages |
| [Release log](examples/release-log/) | A changelog with individual release pages |
| [Tailwind CSS](examples/with-tailwindcss/) | Tailwind CSS integration |
| [Showcase](examples/site/) | A comprehensive demonstration of Aster's features |

To run an example directly from the repository:

```sh
cargo run -- dev -p examples/blog
```

See the [examples overview](examples/) for more details.

## Command-line interface

| Command | Description |
| --- | --- |
| `aster init [path]` | Create a new project |
| `aster build` | Build the website |
| `aster watch` | Rebuild when dependencies change |
| `aster dev` | Start a development server with live reload |

Build commands automatically discover the project by locating the nearest `aster.toml`. Use `-p` to specify a project explicitly.

Run `aster --help` for the full command-line reference.

## Building from source

```sh
git clone https://github.com/Wybxc/aster.git
cd aster
cargo build --release
```

Run the test suite:

```sh
cargo test
```

Aster can also be embedded in Rust applications as a library. See the [Rust API documentation](https://docs.rs/aster-ssg) for details.

## License

Aster is licensed under the [Apache License, Version 2.0](LICENSE).
