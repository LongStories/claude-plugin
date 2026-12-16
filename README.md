# LongStories for Claude

Make and edit long AI videos in your [LongStories](https://longstories.ai) account from Claude. Ask in your own words: make a video from an idea, a script, a narration or a song, continue a series with the same characters, change a Card or a Shot, and export the finished video.

The plugin has two parts:

- The LongStories connection (an MCP server at `https://longstories.ai/api/mcp`): the tools that read and change your projects.
- The skill `longstories-video`: the guide that tells Claude how to use the tools, when to ask you first, and how to recover from an error.

## Install in Claude Code

```
/plugin marketplace add LongStories/claude-plugin
/plugin install longstories@longstories
```

Then type `/mcp`, select the LongStories server and select **Authenticate**. Sign in to LongStories in the browser, set the two spending limits and connect.

## What you need

A LongStories account. Eligible never-paid accounts can create one free 15s or 30s Pro 480p Video Story (watermarked, public, share-only); ongoing video creation and file downloads need a paid plan. The plugin uses your account, your projects and your credits, with the same rules and prices as the website.

## Spending

You set two limits when you connect: credits for one action and credits for one day. Paid work inside both limits runs with no question. Over a limit, Claude tells you the exact action and its credits and asks for a yes or a no in the chat. Nothing starts before your answer.

## Disconnect

Open [your connected apps](https://longstories.ai/oauth/longstories-agent/connections) to see each connected AI app, to change its spending limits and to disconnect it. To remove the plugin, run `/plugin uninstall longstories@longstories`.

## Help

- Guide: [LongStories for agents](https://longstories.ai/resources/guides/longstories-for-agents)
- Support: support@longstories.ai
- [Privacy policy](https://longstories.ai/legal/privacy.html) and [terms of service](https://longstories.ai/legal/terms)
