# Meal Graph for Claude

Look up nutrients in food, compare portions and review meals against your own goals. The Meal Graph nutrition skill selects matching foods, checks how they were prepared and keeps missing values distinct from zero.

## Get started

Open the plugin in Claude and add Meal Graph under Connectors. Try asking "How much protein and iron are in 100 g of cooked lentils?" The public NEVO and CIQUAL databases work without sign-in. Results include their source, units and reuse terms.

To use your own data, choose OAuth and Claude's published identity (CIMD) when adding the connector, even if Claude detects no sign-in. Connect your Meal Graph account. You can ask "What did I log yesterday?" or "Compare my recent meals with my saved goals." Approve each optional permission separately for meal changes, personal foods or goals. Review the exact change before confirming it. You can change permissions or disconnect in Meal Graph Settings > Connections.

## Data and permissions

The plugin sends tool arguments to https://mcp.mealgraph.ai/mcp. These can include search terms, food identifiers, dates and the changes you confirm. Its 16 tools return public nutrition data or, with permission, your profile, logged meals, trends, targets, dietary context and private foods. Meal Graph stores confirmed changes in your account. The plugin runs no local commands. Results are available to Claude in your conversation.

[Privacy](https://mealgraph.ai/privacy-policy/) | [Support](https://mealgraph.ai/support/) | [Terms](https://mealgraph.ai/tos/)

The plugin code and skill are MIT licensed. Meal Graph names, logos and other branding are reserved. The app, hosted service and nutrition datasets are outside this license.
