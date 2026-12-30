# VotkaOS Website

Source code for the official **VotkaOS** "under construction" page, written in the **Fati** language (Panel-F).

VotkaOS is a small, standalone x86 operating system built from scratch in C. This repository contains only the website. The operating system itself lives in the main project repository:

**https://github.com/VotkaOS/Open-Source**

## Powered by

This website runs on the **Fati** engine and is built with the following projects:

- **FATILanguage**: the Fati language engine, https://github.com/FATILanguage
- **Panel-F**: https://github.com/BenyVK/Panel-F

## What this page shows

- A retro blue "setup screen" style landing page
- Build progress bars for each part of the OS
- A list of the features we are working toward
- The creators of the project, with links to their profiles
- The current version with a download link, and a link to the main GitHub repository

## Project structure

The whole site is a single template file. The Fati code at the top holds all the data, and the HTML below renders it.

```
.
├── src/
│   └── index.fati # The page (data + HTML template)
└── README.md
```

## Fati syntax used

The template uses Fati tags, which look like PHP tags but start with `<?fati`:

| Syntax | Meaning |
| --- | --- |
| `<?fati ... ?>` | Opens and closes a block of Fati code |
| `<?fati echo $var; ?>` | Prints a variable into the page |
| `<?fati foreach (...) { ?> ... <?fati } ?>` | Repeats a piece of HTML for each item in a list |
| `date("Y")` | Returns the current year (used in the footer) |

## Editing the content

All editable data is in the variables at the very top of the file.

### Update the progress bars

Change the percentage next to each part of the OS (0 to 100):

```
$progress = array(
    "Kernel and boot" => 70,
    "Shell and commands" => 60,
    "File system and saving data" => 45,
    "First-run setup" => 40,
    "Games (Snake and Chess)" => 55,
    "Networking (IP, TCP, DNS, HTTP, HTTPS)" => 50,
    "Scripts (.sh, .bat and .vk)" => 60,
    "Video and mouse" => 45,
    "Web browser" => 35
);
```

### Edit the feature list

```
$features = array(
    "A standalone system that needs no other OS",
    "Linux-style commands with history and Tab completion",
    "First-run setup for your name and time zone",
    "Built-in games, including Snake and Chess",
    "Library manager (vk) with installable plugins",
    "Graphical web browser with pictures, tabs and Persian text"
);
```

### Add a creator

Add a new line in the format `"Name" => "profile link"`:

```
$creators = array(
    "BenyVotka" => "https://github.com/BenyVK",
    "AbolTB" => "https://github.com/AbolTB",
    "NewPerson" => "https://github.com/NewPerson"
);
```

### After a new VotkaOS release

Change the version. The download link always opens the newest release:

```
$version = "0.8.0";
$download = "https://github.com/VotkaOS/Open-Source/releases/latest";
```

### Change the names and links

```
$os = "VotkaOS";
$system = "VotkaOS | Fati-Language | Panel-F";
$github = "https://github.com/VotkaOS/Open-Source";
```

## Running the site

1. Clone this repository:
   ```
   git clone https://github.com/VotkaOS/WebSite-Src.git
   cd WebSite-Src
   ```
2. Serve the folder with the Fati engine ([FATILanguage](https://github.com/FATILanguage)) through [Panel-F](https://github.com/BenyVK/Panel-F). See their repositories for setup instructions.
3. Open the page in your browser.

## Design notes

- Fully responsive, with fluid heading size using `clamp()`
- Monospace "setup screen" look with a blinking cursor
- Respects `prefers-reduced-motion`, so the cursor animation stops for users who ask for less motion
- Keyboard-friendly focus styles on links and buttons
- No JavaScript and no external dependencies

## Contributing

Suggestions and fixes are welcome. Open an issue or a pull request, and for anything related to the operating system itself, please use the [main repository](https://github.com/VotkaOS/Open-Source).

## Creators

- [BenyVotka](https://github.com/BenyVK)
- [AbolTB](https://github.com/AbolTB)

Powered by [FATILanguage](https://github.com/FATILanguage) and [Panel-F](https://github.com/BenyVK/Panel-F).

&copy; VotkaOS | Fati-Language | Panel-F
