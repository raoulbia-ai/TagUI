# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TagUI is an open-source RPA (Robotic Process Automation) tool that enables users to write automation workflows in a simple, human-readable language. Flows can be written in 22+ languages and automate tasks on websites, desktop applications, or the command line.

**Important Context**: This project is in maintenance mode as of Q4 2023. The AISG team has discontinued active development. Users are encouraged to migrate to the Python RPA package.

## Core Architecture

TagUI follows a parse-compile-execute model:

1. **Parser Phase** (`src/tagui_parse.php`): Converts .tag flow files into JavaScript
   - Reads .tag files written in TagUI DSL
   - Processes language-specific vocabulary from `src/languages/*.csv`
   - Supports object/keyword repositories via CSV files (datatable, tagui_local.csv, tagui_global.csv)
   - Outputs .tag.js files ready for execution

2. **Execution Phase** (`src/tagui_header.js`): Executes generated JavaScript using CasperJS/PhantomJS
   - CasperJS provides the browser automation runtime
   - PhantomJS/SlimerJS serve as the JavaScript execution engines
   - Chrome/Edge support via direct browser integration using Chrome DevTools Protocol

3. **Visual Automation** (`src/tagui.sikuli/`): SikuliX integration for image-based automation
   - Enables computer vision and OCR capabilities
   - Allows automation using screen coordinates and image snapshots

## Key Components

### Main Entry Points
- `src/tagui` - Main execution script (bash/Linux/macOS)
- `src/tagui.cmd` - Main execution script (Windows batch)

### Core Processing Files
- `src/tagui_parse.php` - Parser that converts .tag to .js
- `src/tagui_header.js` - JavaScript runtime initialization and helper functions
- `src/tagui_footer.js` - Runtime cleanup and finalization
- `src/tagui_config.txt` - Default configuration for browser automation

### Integration Modules
- `src/tagui_chrome.php` - Chrome/Edge browser integration
- `src/tagui_py/` - Python integration support
- `src/tagui_r/` - R integration support
- `src/telegram/` - Telegram bot notification support

### Language Support
- `src/languages/*.csv` - Vocabulary translations for 22+ languages
- `src/languages/build.tag` - Automated language file generator using Google Translate
- `src/translate.php` - Translation engine

## Running TagUI

### Basic Execution
```bash
# Linux/macOS
./src/tagui flow_file.tag

# Windows
src\tagui.cmd flow_file.tag
```

### Common Options
- `-headless` or `-h` - Run in headless Chrome (invisible browser)
- `-nobrowser` or `-n` - Run without browser (for visual/desktop automation only)
- `-report` or `-r` - Generate execution report in tagui_report.csv with HTML log
- `-turbo` or `-t` - Run at 10X speed (faster than human)
- `-quiet` or `-q` - Suppress output except explicit echo/show/check steps
- `-edge` or `-e` - Use Microsoft Edge instead of Chrome

### Interactive Development
```bash
./src/tagui live
```
This launches live mode for interactive flow development with visual automation.

### Batch Processing
```bash
./src/tagui flow_file.tag data.csv
```
Process multiple records from a CSV datatable.

## Testing

### Running Tests
The primary test is `src/test/positive_test.tag` which validates language conversion and core functionality:

```bash
# Run test flow (requires -n flag since it doesn't need browser)
./src/tagui src/test/positive_test.tag -n
```

The test generates `positive_test.tag.js` which is compared against the signature file `positive_test.signature` to ensure correct parsing.

### CI/CD
GitHub Actions workflow (`.github/workflows/code_check.yml`) runs tests on Windows, macOS, and Linux:
- Installs dependencies (Java, PhantomJS, CasperJS, SlimerJS, SikuliX)
- Runs `positive_test.tag` twice (first run installs Jython, second validates output)
- Compares generated .js file against signature file

## Documentation

Documentation is built using Sphinx and hosted at tagui.readthedocs.io:

```bash
cd docs
make html     # Build HTML documentation
make clean    # Clean build artifacts
```

Source files are in `docs/*.rst` (reStructuredText format).

## TagUI Language Syntax

TagUI flows (.tag files) use a simple, readable syntax:

```tagui
// Navigate to URL
https://www.example.com

// Type into elements (identified by XPath, CSS, or attributes)
type //input[@name="username"] as myuser
type password_field as mypassword

// Click elements
click login_button

// Wait for page load
wait 3 seconds

// Read and store data
read //h1 to page_title
echo `page_title`

// Take screenshots
snap page to screenshot.png

// Extract tables
table 1 to data.csv

// Conditional logic
if page_title contains "Welcome"
    echo Login successful
```

### Object Repositories
TagUI supports CSV-based object repositories for reusable element definitions:
- **tagui_global.csv** - Global objects available to all flows
- **tagui_local.csv** - Local objects in the same directory as the flow
- **data.csv** - Datatable for batch processing

### Integration with Python/R
```tagui
py begin
    import pandas as pd
    result = pd.DataFrame(...)
py finish

r begin
    library(dplyr)
    result <- data %>% filter(...)
r finish
```

## Project Structure

```
TagUI/
├── src/                    # Main source code
│   ├── tagui              # Linux/macOS launcher
│   ├── tagui.cmd          # Windows launcher
│   ├── tagui_parse.php    # Parser (converts .tag to .js)
│   ├── tagui_header.js    # Runtime initialization
│   ├── tagui_footer.js    # Runtime finalization
│   ├── tagui_config.txt   # Default configuration
│   ├── chrome/            # Chrome integration files
│   ├── languages/         # Multi-language support
│   ├── tagui.sikuli/      # Visual automation (SikuliX)
│   ├── tagui_py/          # Python integration
│   ├── tagui_r/           # R integration
│   ├── telegram/          # Telegram notifications
│   ├── office/            # MS Office add-ins
│   └── test/              # Test files
├── flows/                 # Example flows
│   └── samples/           # Sample .tag automation flows
├── docs/                  # Sphinx documentation
└── README.md
```

## Development Notes

### File Format Quirks
The PHP and JavaScript core files have unconventional formatting (acknowledged in source comments). This was intentional to enable rapid development "on the road". For easier viewing:
- PHP: Use https://loilo.github.io/prettier-php-playground
- JavaScript: Use https://prettier.io/playground

### Dependencies
TagUI requires these external dependencies (not in repo):
- **PHP** - For parsing .tag files
- **Java 8** - For SikuliX visual automation
- **CasperJS** - Browser automation framework
- **PhantomJS** - JavaScript execution engine (or Chrome/Edge for modern browsers)
- **SlimerJS** - Firefox automation (legacy)
- **SikuliX** - Computer vision and OCR

These are downloaded during installation or CI/CD setup.

### Adding New Language Support
To add a new language:

1. Create `src/languages/newlang.csv` with translations of the vocabulary
2. Or use the automated builder:
   ```bash
   ./src/tagui src/languages/build.tag <ISO-639-1-code>
   ```
   This uses Google Translate to auto-generate the vocabulary file.

### Extending TagUI
TagUI can be extended through:
- Custom helper functions in flows (JavaScript code blocks)
- Integration with external APIs using `api` step
- Shell command execution using `run` step
- Python/R code blocks for data processing
- MS Office add-ins for Word/Excel automation

## Migration Path

Users are encouraged to migrate to the Python RPA package:
- Migration guide: https://github.com/tebelorg/RPA-Python/issues/484
- Python package: `pip install rpa`
- TagUI .tag scripts can be converted to Python .py scripts

## Important Constraints

- Project is in maintenance mode (no active development)
- Response times from maintainers may be delayed
- No new features are being added
- Bug fixes and security updates are not guaranteed
