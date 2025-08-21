# SymbioticSec CLI

SymbioticSec CLI is a command-line tool designed to detect infrastructure and code vulnerabilities. 
Integrate Symbiotic Security’s detection directly into your CI pipeline for fast, automated security checks.

## Features

- **Infrastructure Vulnerability Detection:** Scan infrastructure configurations for security issues.
- **Code Vulnerability Detection:** Analyze source code to identify potential vulnerabilities.

> [!WARNING]
> To use the CLI you must have a Symbiotic Security' organization token.

## Usage

Run the CLI with the following commands:


### Scan Infrastructure

```bash
symbiotic-cli ci infra ./
```

Scans the current directory (`./`) for infrastructure vulnerabilities.

### Scan Code

```bash
symbiotic-cli ci code ./
```

Scans the current directory (`./`) for code vulnerabilities.

## CI Integration

First download our CLI : 

```bash
|
      curl -sSL https://github.com/SymbioticSec/cli/releases/latest/download/install.sh | bash
      echo 'export PATH="$HOME/.local/bin:$PATH"' 
```

Then you can launch in you pipeline scan commands as documented above.

> [!TIP]
> If you're are on Github, we advise you to use our dedicated Github Action
