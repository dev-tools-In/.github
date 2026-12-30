# Dev Tools India

Check a Dockerfile before it breaks, turn a bank statement into structured data or compare screenshots in a bug report. All our tools are open source.

### Docker and CI

| Project | What it checks | Try it |
| --- | --- | --- |
| [buildrot](https://github.com/dev-tools-In/buildrot) | Deleted image tags and broken apt repositories | `npx buildrot` |
| [dockerignore-lint](https://github.com/dev-tools-In/dockerignore-lint) | Secrets, dependencies and build artifacts that slip past `.dockerignore` | `npx dockerignore-lint` |
| [docker-workspace-lint](https://github.com/dev-tools-In/docker-workspace-lint) | Workspace manifests your Dockerfile skips before install | `npx docker-workspace-lint` |

### Indian banking and payments

| Python package | What you can do | Install |
| --- | --- | --- |
| [upi-qr](https://github.com/dev-tools-In/upi-qr) | Create and validate UPI payment links and render them as QR codes | `pip install upi-qr` |
| [bank-narration](https://github.com/dev-tools-In/bank-narration) | Extract payees, UPI IDs, IFSCs and references from bank statements | `pip install bank-narration` |
| [india-bank-holidays](https://github.com/dev-tools-In/india-bank-holidays-python) | Look up holidays by RBI regional office and calculate bank working days | `pip install india-bank-holidays` |

### Developer utilities and libraries

| Project | What you can do | Get started |
| --- | --- | --- |
| [mcp-toolscore](https://github.com/dev-tools-In/mcp-toolscore) | Measure the token cost of MCP tool definitions and enforce a budget in CI | [CLI examples](https://github.com/dev-tools-In/mcp-toolscore#usage) |
| [FlashShot](https://github.com/dev-tools-In/FlashShot) | Capture, redact and compare screenshots on Windows 11 | [Latest release](https://github.com/dev-tools-In/FlashShot/releases/latest) |
| [chainrot](https://github.com/dev-tools-In/chainrot) | Find dead RPC endpoints, closed testnets and retired Etherscan API calls | `npx chainrot` |
| [omnibus-price](https://github.com/dev-tools-In/omnibus-price) | Calculate the lowest price before a discount for EU storefronts | `npm install omnibus-price` |

### Contributing

Open an issue in the relevant repository with a minimal example, what you expected and what happened. Use fictional account details and remove secrets from logs and screenshots.
