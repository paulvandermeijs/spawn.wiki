# Welcome to the Spawn Project Wiki

## Overview

Spawn is a command-line tool for generating projects from templates. Beyond its
core capabilities — such as alias management, template spawning, and repository
cloning — Spawn stands out for its dynamic and extensible plugin system.
Plugins, powered by Steel, let you customize variable processing, context
generation, and output formatting, adapting Spawn to your project's unique
workflows.

## Installation

Ensure you have Rust installed, then install Spawn with:

```bash
cargo install spwn
```

Alternatively, clone the repository and build locally:

```bash
git clone https://github.com/paulvandermeijs/spawn.git
cd spawn
cargo build --release
```

## Usage

Run Spawn by providing a template URI or alias:

```bash
spwn [template URI or alias]
```

[Follow this link to learn more about using the command.](Usage)

> [!TIP]  
> The `spwn` command was chosen for this tool because it should be easy to type
> on most keyboards by alternating between left and right hand.

[Follow this link to learn how to create a template.](Creating-A-Template)

## Contributing

Contributions are welcome! Open an issue or submit a pull request.

## License

This project is licensed under the MIT License.
