# Spiral for Claude Code

Connect Claude Code to [Spiral](https://spiral.ad)'s hosted MCP server and work with ad intelligence through conversation. The plugin adds three skills that guide competitor research, connected-account performance analysis, and onboarding, so you can ask for what you want in plain language instead of selecting tools by hand.

Spiral indexes Meta, TikTok, Snapchat, and Google ads, brands, and advertiser pages, and connects to your own Meta ad accounts for private performance data. This plugin layers workflow guidance on top: which tool answers which question, how to compare metrics without mixing attribution windows, and when a creative action costs credits.

## Install

```
/plugin marketplace add spiral-ad/claude-plugin
/plugin install spiral@spiral
```

On first use, Claude Code prompts you to sign in and authorize access to your Spiral account. The endpoint and connection flow follow the [Spiral MCP documentation](https://docs.spiral.ad/docs/public/api-reference/mcp).

## Skills

| Skill | Use it for |
| --- | --- |
| `spiral-onboarding` | Understanding what Spiral offers and how to ask for it. Start here if you are new. |
| `creative-research` | Competitor ads, category research, emerging creative patterns, and references worth testing. Also saving ads to collections and tracking Meta pages. |
| `creative-analytics` | Diagnosing winners and weak ads in your connected Meta accounts, and choosing the next test. |

Claude selects the right skill from your request; you do not need to name it.

## Example requests

- "What is Spiral and how do I get started?"
- "Find competitor ads for a fitness tracking app."
- "What are some of the creative trends happening recently in the Photo & Video category?"
- "What creative patterns do the top meditation apps rely on, and which are worth testing for my app?"

## Costs

Most lookups are free. A few on-demand research tools, such as creative analysis, transcripts, review insights, and creative patterns, use Spiral credits; each tool's description states its price. Saving ads to collections and editing your app profile are free.

## Privacy

Your requests are sent to Spiral's hosted MCP server. Connected ad-account data is private to your organization. See the [Spiral privacy policy](https://www.spiral.ad/privacy-policy).

## License

Proprietary. Copyright (c) 2026 Spiral. See [LICENSE](LICENSE).
