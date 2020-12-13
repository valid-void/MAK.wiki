## Quick Start:

1. Create a new site <br> `$ hugo new site <name>`
2. Create a new theme <br> `$ hugo new theme <themename>`
3. Default Hugo directory template
```
.
├── archetypes
│   └── default.md
├── config.toml
├── content
├── data
├── layouts
├── resources
│   └── _gen
│       ├── assets
│       └── images
├── static
└── themes
    └── exampleTheme
        ├── LICENSE
        ├── archetypes
        │   └── default.md
        ├── layouts
        │   ├── 404.html
        │   ├── _default
        │   │   ├── baseof.html
        │   │   ├── list.html
        │   │   └── single.html
        │   ├── index.html
        │   └── partials
        │       ├── footer.html
        │       ├── head.html
        │       └── header.html
        ├── static
        │   ├── css
        │   └── js
        └── theme.toml
```
4. Check by starting server <br> `$ hugo server`

## Basic Shell Commands
To create new text file <br> `$ touch <path/to/dir/myfile.txt>`

To edit text file <br> `$ echo 'insert text' >> filename.file`

## Basic Hugo Commands
Add Content <br> `$ hugo new <path/to/dir/my-first-post.md>`

## Links for more information
[Creating a Hugo Theme from scratch](https://retrolog.io/blog/creating-a-hugo-theme-from-scratch/) <br>
[Creating a Hugo Theme (alternative Link)](https://www.pakstech.com/blog/create-hugo-theme/) <br>
[Link to Basic Markdown Syntax](https://www.markdownguide.org/basic-syntax/) <br>
[Detailed Description of Hugo Content Organisation](https://gohugo.io/content-management/organization/)