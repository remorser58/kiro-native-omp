<!-- multilingual-discovery:start -->
**Kiro Native for OMP** — Kiro Native for OMP is an Oh My Pi provider extension for Kiro's streaming API, AWS Builder ID device login and dynamic model discovery.

[English](README.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [简体中文](docs/i18n/README.zh-CN.md)

日本語: KiroのストリーミングAPIとAWS Builder ID認証をOh My Piに接続する、TypeScript製プロバイダー拡張です。

Fork of [dbc-hbin/kiro-native-omp](https://github.com/dbc-hbin/kiro-native-omp). See the linked project documentation for upstream authorship, distribution and license terms.

**Start here:** [Install and sign in](README.md#install) · [Extension entry point](index.ts) · [Package requirements](package.json)

<details>
<summary>Quick answers</summary>

**Is this a standalone coding agent?**

No. It registers the kiro-native provider inside OMP; the extension entry point is index.ts.

**Are the token usage figures exact?**

No. Kiro reports credits, while output tokens are estimated locally; input and cache tokens remain zero in the documented integration.

</details>
<!-- multilingual-discovery:end -->

# Kiro Native for OMP

OMP provider extension for Kiro's runtime streaming API (`GenerateAssistantResponse`, AWS eventstream), with AWS Builder ID device login. Self-contained: `index.ts` registers the provider, no other checkout needed.

## Install

```sh
bun install
ln -s "$PWD" ~/.omp/agent/extensions/kiro-native
```

Or run directly: `omp -e "$PWD/index.ts"`.

## Sign in and use

```sh
omp login kiro-native
omp models refresh kiro-native
omp --model kiro-native/auto -p 'Reply with OK.'
```

Tokens live in OMP's OAuth store. An offline model roster ships in the provider; after login, `ListAvailableModels` is queried and cached for 24h. Effort is selectable (`low`..`max`) for models that accept it.

## Notes

- Builder ID sends the CLI-shaped request; enterprise credentials with a profile ARN send the IDE-shaped request.
- Kiro's 429 request-rate throttle is retried in-provider up to 3 sends; exhausted quota fails fast so OMP's own retry/fallback takes over.
- Thinking-only completions are reported as retryable `EmptyResponse` errors so OMP's configured retry/fallback can recover instead of treating them as unclassified failures. When no answer or tool call is delivered, explicit content-filter or guardrail stops report the server's normalized stop reason and remain non-retryable, including responses with no thinking content. These server stops are distinct from recoverable empty completions; retry classification does not remove them.
- Tool pairing matches OMP's built-in providers.
- Kiro reports credits but no token usage, so output tokens are estimated locally with the model's OMP tokenizer to drive the tokens/s readout. Input and cache tokens stay 0, so OMP's cache-hit figure for Kiro is not meaningful.

## Development

```sh
bun test
bun run check
```
