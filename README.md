# Foní Voices extension for Gemini CLI

Connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to the public [Foní Voices](https://fonivoices.com) MCP server. Foní supplies licensed human voice data so teams can train their own text-to-speech models.

- MCP endpoint: `https://mcp.fonivoices.com/mcp` (Streamable HTTP, no sign-in, no API key)
- Docs: <https://fonivoices.com/mcp>
- Privacy: <https://fonivoices.com/privacy> · Terms: <https://fonivoices.com/terms>
- Support: hello@fonivoices.com

## Install

```sh
gemini extensions install https://github.com/Salonica-AI/fonivoices-gemini-extension
```

Prefer a plain MCP entry without the extension?

```sh
gemini mcp add --scope user --transport http foni-voices https://mcp.fonivoices.com/mcp
```

Then run `/mcp` inside Gemini CLI to confirm the server and its tools loaded.

## What it can do

| Tool | Purpose |
| --- | --- |
| `list_languages` | The catalog of 29 languages, with demo availability and verified voice counts. |
| `list_accents` | 53 regional accents, filterable by language. |
| `get_sample` | A playable URL for one of the 125 public demo recordings. |
| `get_quote` | Published list prices from fonivoices.com. |
| `request_free_samples` | Request free 2-minute samples. Work email required. |
| `request_slack_channel` | Request a shared Slack Connect channel. Work email required. |
| `request_custom_voice` | Ask Foní to source a language or accent that is not in the catalog. Any email works. |
| `create_checkout` | Create a hosted Stripe Checkout link for self-serve items. Payment happens on Stripe's page in your browser. Work email required. |
| `order_status` | Check the status of a Stripe Checkout Session. |

Request and checkout tools only run after the assistant shows you the contact details and you approve them. Personal inboxes such as Gmail are not accepted for sample, Slack, or checkout requests.

## Files

- `gemini-extension.json`: the extension manifest (remote MCP server over HTTP).
- `GEMINI.md`: short usage context loaded into Gemini CLI.
- `icon.png`: 512×512 Foní mark.

## License

MIT. See [LICENSE](LICENSE).


































