<div class="filament-hidden">

![Screentest CLI](https://raw.githubusercontent.com/jeffersongoncalves/screentest-cli/main/art/jeffersongoncalves-screentest-cli.png)

</div>

# Screentest CLI

> [!WARNING]
> **Abandoned.** screentest-cli is replaced by **[screentest-rust](https://github.com/jeffersongoncalves/screentest-rust)**: the same `screentest` command, `screentest.json` and `SCREENTEST_*` settings as one native `screentest.exe`, no PHP needed to run the CLI. Install it with `scoop bucket add screentest-rust https://github.com/jeffersongoncalves/screentest-rust` then `scoop install screentest-rust`, or download it from its [releases](https://github.com/jeffersongoncalves/screentest-rust/releases). Run `composer global remove jeffersongoncalves/screentest-cli` first so the two `screentest` commands don't clash. This repository is archived and gets no more updates.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/jeffersongoncalves)

CLI tool for automated screenshot generation of Filament plugins. Generates documentation screenshots in light and dark themes with zero manual effort.

<p align="center">
  <a href="https://github.com/jeffersongoncalves/screentest-cli/actions"><img src="https://github.com/jeffersongoncalves/screentest-cli/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a>
  <a href="https://packagist.org/packages/jeffersongoncalves/screentest-cli"><img src="https://img.shields.io/packagist/dt/jeffersongoncalves/screentest-cli" alt="Total Downloads" /></a>
  <a href="https://github.com/jeffersongoncalves/screentest-cli/blob/main/LICENSE"><img src="https://img.shields.io/github/license/jeffersongoncalves/screentest-cli" alt="License" /></a>
  <img src="https://img.shields.io/badge/php-%3E%3D8.3-8892BF" alt="PHP 8.3+" />
</p>

## Features

- Reads a `screentest.json` config from your plugin
- Creates a temporary Filament project via filakit
- Installs the plugin via path repository (symlink)
- Auto-generates seeds by analyzing Resources (static analysis)
- Captures screenshots with Puppeteer (light + dark themes)
- Saves to `{plugin}/screenshots/{theme}/{name}.png`
- Optionally updates README.md with screenshot references

## Installation

```bash
composer global require jeffersongoncalves/screentest-cli
```

## Quick Start

```bash
# Navigate to your Filament plugin directory
cd my-filament-plugin

# Initialize config (interactive)
screentest init

# Run the complete pipeline
screentest run
```

## Commands

| Command | Description |
|---------|-------------|
| `screentest init` | Analyze plugin and generate `screentest.json` |
| `screentest run` | Run the complete pipeline (setup → seed → capture → readme → cleanup) |
| `screentest setup` | Create temporary Filament project and install plugin |
| `screentest seed` | Generate and run seeds for the temporary project |
| `screentest capture` | Capture screenshots using Puppeteer |
| `screentest readme` | Update README.md with screenshot references |
| `screentest cleanup` | Remove temporary project |

## Configuration

The `screentest.json` file controls the entire process:

```json
{
  "plugin": {
    "name": "My Filament Plugin",
    "package": "vendor/my-plugin"
  },
  "filakit": {
    "kit": "filakitphp/basev5"
  },
  "install": {
    "extra_packages": [],
    "plugins": [
      {
        "class": "Vendor\\MyPlugin\\MyPluginPlugin",
        "panel": "admin"
      }
    ],
    "publish": [],
    "post_install_commands": ["migrate"]
  },
  "seed": {
    "auto_detect": true,
    "user": {
      "email": "admin@example.com",
      "password": "password",
      "name": "Admin User"
    },
    "models": []
  },
  "screenshots": [
    {
      "name": "resource-list",
      "url": "admin/resources",
      "selector": "body",
      "viewport": { "width": 1920, "height": 1080 },
      "fullPage": false,
      "before": [
        { "action": "wait", "delay": 500 }
      ]
    }
  ],
  "output": {
    "directory": "screenshots",
    "themes": ["light", "dark"],
    "format": "png"
  },
  "readme": {
    "update": true,
    "section_marker": "<!-- SCREENSHOTS -->",
    "template": "table"
  }
}
```

Optional keys:

| Key | Default | Purpose |
|---|---|---|
| `filakit.version` | latest tag | Version constraint for `create-project`, e.g. `"dev-main"` to use unreleased kit changes |
| `seed.user.model` | `App\Models\User` | Model the login user is created with — set it when the admin panel uses another guard (e.g. `App\Models\Admin`) |
| `screenshots[].guest` | `false` | Capture in a fresh, logged-out browser context (login/register pages) |
| `output.scale` | `3` | Device scale factor; `1` gives 1920px-wide images instead of 5760px. A screenshot's `viewport.deviceScaleFactor` overrides it |

A single `<!-- SCREENSHOTS -->` marker is enough — the section is inserted after it and the closing marker is added.

## Requirements

- PHP 8.3+
- Node.js (for Puppeteer)
- pnpm
- Composer
- Composer

## How It Works

1. **Init** - Analyzes your plugin's `composer.json` and Resources to generate a config
2. **Setup** - Creates a temporary Filament project using filakit, installs your plugin via symlink
3. **Seed** - Auto-detects Filament Resources, maps fields to Faker methods, generates factories and seeders
4. **Capture** - Launches Puppeteer, logs into Filament, navigates to each URL, captures screenshots in light and dark themes
5. **Readme** - Updates your README.md between `<!-- SCREENSHOTS -->` markers with a table or gallery

## Auto-Seed Field Mapping

| Filament Component | Faker Method |
|---|---|
| `TextInput('name')` | `$faker->name()` |
| `TextInput('email')` | `$faker->safeEmail()` |
| `TextInput('title')` | `$faker->sentence(4)` |
| `TextInput()->numeric()` | `$faker->numberBetween(0, 100)` |
| `Textarea` | `$faker->paragraph()` |
| `RichEditor` | `$faker->paragraph()` (wrapped in HTML) |
| `Toggle` / `Checkbox` | `$faker->boolean()` |
| `Select('..._id')` | FK to related model |
| `Select->options([...])` | Random from options |
| `DatePicker` | `$faker->date()` |
| `DateTimePicker` | `$faker->dateTime()` |
| `ColorPicker` | `$faker->hexColor()` |
| `FileUpload` | Skipped (null) |

## License

Screentest CLI is open-source software licensed under the [MIT license](LICENSE).
