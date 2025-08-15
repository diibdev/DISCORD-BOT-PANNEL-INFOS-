# Discord Info Panel Bot

A Discord bot that posts a highlighted, interactive server information panel.

## Quick Start

1. **Create a bot** at https://discord.com/developers/applications → add a Bot → copy the token.
2. **Enable intents** for the bot (Bot tab):
   - SERVER MEMBERS (aka *Guild Members*)
   - PRESENCE INTENT
3. **Invite the bot** with the `applications.commands` and `bot` scopes. Recommended permissions:
   - Send Messages, Embed Links, Use External Emojis, Manage Messages (optional for delete), Read Message History.
4. **Set up project**
   ```bash
   npm i
   cp .env.example .env
   # fill DISCORD_TOKEN, APPLICATION_ID, and GUILD_ID in .env