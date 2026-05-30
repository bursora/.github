## Bursora

Cost control for teams building on AI providers.

AI calls bill by token. A buggy loop or a runaway agent can burn hundreds of dollars in minutes. Most tools show you the bill after it lands. Bursora checks the budget **before** the call goes out and blocks it if it would blow a limit. Traffic light, not speed camera.

- [bursora.com](https://bursora.com) - what it is, pricing, docs.
- [@bursora/sdk](https://github.com/bursora/sdk) - one-line wrap for your AI client. OpenAI, Anthropic, DeepSeek, Gemini.
- [core](https://github.com/bursora/core) - the dashboard. Self-host it under Apache 2.0, or use Bursora Cloud.

No proxy, no gateway. Your app still talks straight to the provider; the SDK just asks "can I spend $X?" first, then reports what got spent.
