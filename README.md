# ptree - Directory Tree Display Tool

A concise and efficient directory tree visualization tool that supports custom depth, file exclusion, type filtering, and multi-language switching, helping you quickly visualize directory structures.

> Developed based on [hubertfus/ptree](https://github.com/hubertfus/ptree)  original README -> `README_bak.md` 

## Features

- **Multi-language Support**: Built-in Chinese and English, with configurable default language
- **Color Differentiation**: Directories and files are displayed in different colors (requires colorama installation)
- **Flexible Filtering**: Support filtering by file types (e.g., only show `.txt`, `.py` files)
- **Configuration Persistence**: Save default color mode and language settings to a configuration file
- **Friendly Interaction**: Option to continue or terminate when interrupted with Ctrl+C, with clear error prompts
- **Cross-platform Compatibility**: Automatically adapts to console encoding of Windows, Linux, and macOS

## Installation Instructions

### Install from Source Code

1. Clone or download the project:

   ```bash
   git clone https://github.com/yourusername/ptree.git
   cd ptree
   ```

2. Install dependencies（ **Choose one (of them)**）:

   ```bash
   pip install colorama  # Install color dependency separately
   # Or install via requirements file
   pip install -r requirements.txt
   # Or if you're careful enough, you may have already seen the uv-related files. If you're also using uv, you can certainly use "uv sync" to quickly sync the environment directly.
   ```

## Usage

### Basic Usage

```bash
# Display the directory tree of the current directory (default depth 3)
python ptree.py

# Display the directory tree of a specified directory
python ptree.py /path/to/directory
```

### Advanced Examples

```bash
# Display specified directory with depth 2, exclude .git and __pycache__, only show .py files
python ptree.py /path/to/project -d 2 -e .git __pycache__ -t py

# Disable color, display all levels of the current directory (unlimited depth)
python ptree.py -d 0 -n

# Temporarily switch to English display and set default language to English
python ptree.py -l en --set-lang en
```

### Common Parameters

| Parameter         | Description                                    | Example                                             | Default Value           |
| ----------------- | ---------------------------------------------- | --------------------------------------------------- | ----------------------- |
| `-d, --depth`     | Set maximum traversal depth (0 for unlimited)  | `python ptree.py -d 2` (show only 2 levels)         | 3                       |
| `-e, --exclude`   | Exclude files/directories with specified names | `python ptree.py -e __pycache__ .git`               | None (no exclusion)     |
| `-t, --types`     | Only show files of specified types             | `python ptree.py -t py txt` (show .py and .txt)     | None (show all)         |
| `-n, --no-color`  | Disable color display (use text labels)        | `python ptree.py -n`                                | No (enabled by default) |
| `-c, --set-color` | Set default color mode (on/off)                | `python ptree.py -c off` (disable color by default) | on                      |
| `-l, --set-lang`  | Set default language (zh/en)                   | `python ptree.py -l en` (English by default)        | zh                      |
| `-v, --version`   | Display version information                    | `python ptree.py -v`                                | -                       |

## Example Output

Running `python ptree.py ./demo -d 2 -t py txt` might produce:

```plaintext
demo/
├─ docs/
│  ├─ [File] README.txt
│  └─ [Dir] examples/
└─ src/
   ├─ [File] main.py
   └─ [File] utils.py
```

> Notes:
>
> - In color mode: Directories are displayed in blue, files in white (adjustable with terminal theme)
> - When color is disabled (`-n`): Distinguished by `[Dir]` and `[File]` text labels

## Configuration File

The configuration file stores default settings, with paths as follows:

- Windows: `C:\Users\\.ptree\config.json`
- Linux/macOS: `~/.ptree/config.json`

Example content and description:

```json
{
  "use_color": true,  // Whether to enable color by default (true/false)
  "language": "zh"    // Default language (zh/en)
}
```

> Note: Command-line parameters (such as `-n` or `-l en`) will temporarily override settings in the configuration file. `--set-color` and `--set-lang` will permanently modify the configuration.

## Notes

- If color display is abnormal on Windows, follow the program prompts to modify the registry to enable ANSI support
- Without the colorama library, it will automatically degrade to text label mode ([Dir]/[File])
- When encountering permission issues during directory traversal, `[Permission Denied]` will be displayed without interrupting the program
- Directories with special characters (such as spaces, Chinese) are automatically compatible and do not require additional escaping

## Frequently Asked Questions (FAQ)

1. **Q: Color display is garbled on Windows?**

   A: In addition to modifying the registry, try executing `chcp 65001` in the command line to switch to UTF-8 encoding.

2. **Q: How to display hidden files (e.g., .gitignore)?**

   A: All files (including hidden ones) are displayed by default. To exclude them, use the `-e` parameter (e.g., `python ptree.py -e .gitignore`).

3. **Q: It's laggy when traversing large directories?**

   A: It is recommended to limit the depth with `-d` or exclude large irrelevant directories (e.g., `node_modules`, `venv`) with `-e`.

4. **Q: Configuration file changes don't take effect?**

   A: Check if the file is in valid JSON format (pay attention to commas and quotation marks). Invalid configurations will automatically use default values.

## Contribution Guidelines

Welcome to submit Issues or PRs to improve the tool! Before submission, ensure:

1. Code complies with PEP 8 standards
2. New features include supplementary test cases
3. Documentation (e.g., README, parameter descriptions) is updated simultaneously

## License

This project is open-source under the `LICENCE`. See the`LICENSE`file for details.