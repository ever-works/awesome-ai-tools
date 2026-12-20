## Overview

ai-panel is an MIT-licensed, self-hosted AI API gateway written in Go (Kratos) with a React console, shipped as a single Docker image. It exposes OpenAI- and Anthropic-compatible endpoints with conversion between the two protocols, pools upstream provider keys with health checks, cooldown and failover before the first byte, applies RPM and TPM limits, and meters usage per key.

It includes the tools to resell model access: per-customer keys, prepaid balances, price multipliers and recharge packages. Resellers must check that this is allowed by their upstream providers' terms.

## Pricing

Free to self-host under the MIT licence.

## Links

- Repository: <https://github.com/ai-dashboad/ai-panel>

Listed under LLM Gateways & Routers.
