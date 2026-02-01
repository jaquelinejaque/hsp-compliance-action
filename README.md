# HSP Protocol - AI Compliance GitHub Action

🛡️ Scan your AI codebase for EU AI Act compliance.

## Usage

```yaml
name: AI Compliance Check
on: [push, pull_request]

jobs:
  compliance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: jaquelinejaque/hsp-compliance-action@v1
        with:
          scan-path: "./src"
          risk-threshold: 70
```

## Features

- ✅ Risk Assessment per EU AI Act Article 14
- ✅ Automatic compliance scanning
- ✅ CI/CD integration
- ✅ Compliance reports

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `api-key` | HSP Protocol API Key | - |
| `scan-path` | Path to scan | `.` |
| `risk-threshold` | Fail threshold (0-100) | `70` |
| `fail-on-high-risk` | Fail on high risk | `true` |

## Links

- [Website](https://hsp-protocol.com)
- [Documentation](https://docs.hsp-protocol.com)
- [Hugging Face Demo](https://huggingface.co/spaces/jaquetc7/hsp)

**Patent:** PCT/US26/11908

© 2026 HSP Protocol
