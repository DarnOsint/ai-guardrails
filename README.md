# AI Guardrails

## 💖 Support This Project — Donations Keep It Free!

If you find this project useful, please consider supporting its development:

**Bitcoin (BTC):**
`bc1pzwa89e05x3ym25729tdduc0t77ktpe2xf24mwlw6ryamx3dz6v9q478eul`

**Solana (SOL):**
`DScse4Skd1JpW3sc7RrdMeJdZVkUpXw6X98B28Uv9Gmp`

Your donations help keep this project free and actively maintained. Thank you!

---

Safety guardrails for AI agents — content filtering, output validation, PII detection, prompt injection defense, and rate limiting.

## Features

- **Content Filtering** — Detect toxicity, bias, and harmful content with configurable sensitivity levels
- **PII Detection** — Identify and redact emails, phone numbers, SSNs, and credit card numbers
- **Prompt Injection Defense** — Detect prompt injection attempts, jailbreak patterns, and score suspicion levels
- **Output Validation** — Validate format, length, schema conformance, and hallucination markers
- **Safety Policies** — Define rules, evaluate inputs/outputs, and export policies as YAML
- **Audit Logging** — Record violations, filter by severity, export logs, and view statistics

## Installation

```bash
pip install -r requirements.txt
```

## Quick Start

```python
from ai_guardrails import Guardrails

g = Guardrails()
g.add_rule("no_pii", action="block")

result = g.check_input("My email is user@example.com")
if not result["safe"]:
    print("Blocked:", result["violations"])
```

## Examples

- `examples/basic_guardrails.py` — Core guardrail usage
- `examples/pii_detection.py` — PII detection and redaction

## License

MIT License — see [LICENSE](LICENSE) for details.
