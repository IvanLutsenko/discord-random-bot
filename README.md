# 🎲 Discord Random Picker

A bot that picks random people from a voice channel, fairly and without repeats. Good for prize draws, choosing the next speaker and any other random pick.

The bot itself speaks Russian: its messages, buttons and logs are quoted here as they appear.

> 🚀 **Ready to self-host:** run your own copy with your own token, [see the guide below](#run-your-own-bot).

---

## 👥 For users

### 🤖 Add the bot to your server

There is no shared bot: everyone runs their own copy with their own token.

1. **Run the bot** by following [the guide below](#run-your-own-bot)
2. **Invite it to your server** with the link you create in step 3 of the guide

> ⚠️ **Important:** you need the "Manage Server" permission to add a bot.

---

### 📋 Commands

**`/random`** — Pick a random person  
**`/help`** — Show help

#### 🎯 How to use it

1. **Join a voice channel** with other people
2. **Send** `/random` in any text channel
3. **The bot picks** one random person from your voice channel
4. **Press "➡️ Следующий"** (Next) to pick one more

#### ✨ Features

- ✅ **No repeats** — each person is picked only once
- ✅ **Auto reset** — once everyone has been picked, the history clears itself
- ✅ **Voice channel only** — picks from the people who are in your channel now
- ✅ **"Следующий" (Next) button** — no need to type the command every time

#### 🔄 How do I reset the history?

It resets **automatically** once everyone has been picked. You will see this message ("Everyone has been picked! History reset."):
```
🔄 Все участники были выбраны! История сброшена.
```

---

## 🛠️ For developers

### Run your own bot

#### Option A: Deploy to Fly.io (recommended)

**The easiest way: the bot runs 24/7.**

> 📝 **Why Fly.io and not Railway?**
>
> The bot used to run on Railway, but its free plan does not suit Discord bots:
>
> 1. **Hour limit** — Railway gives **$5 of credit a month** (~500 hours), while a Discord bot has to run **24/7** (~720 hours a month). After the first month the bot simply stops.
>
> 2. **Serverless model** — free Railway works like lambdas: the app falls asleep when idle and wakes up on a request. A Discord bot needs a **permanent WebSocket connection** to the Discord Gateway. When the bot sleeps, Discord drops the connection → the bot goes offline and stops receiving commands.
>
> **Fly.io** keeps the machine on 24/7: the bot does not fall asleep and is always online.
>
> **What it costs.** The Free plan with a linked card includes $5 of usage a month, and the smallest machine (256 MB) costs about $2–3 a month, so it fits. There is no spending cap: if you go over $5, Fly.io moves you to a paid plan and bills the whole month. [More about the Free plan](https://fly.io/docs/about/free-trial/).

1. **Fork this repository**
   - Press **Fork** at the top right on GitHub

2. **Create a Discord bot**
   - Open https://discord.com/developers/applications
   - **New Application** → name your bot
   - **Bot** → **Add Bot** → copy the **Token**
   - Turn on **Privileged Gateway Intents:**
     - ✅ Presence Intent
     - ✅ Server Members Intent
     - ✅ Message Content Intent

3. **Invite the bot to your server**
   - **OAuth2** → **URL Generator**
   - Scopes: `bot` + `applications.commands`
   - Bot Permissions:
     - Send Messages
     - Embed Links
     - Use Slash Commands
     - View Channels
   - Open the generated URL → choose your server

4. **Install the Fly CLI**
   ```bash
   # macOS / Linux
   curl -L https://fly.io/install.sh | sh

   # After installing
   fly auth login
   ```

5. **Deploy to Fly.io**
   ```bash
   git clone https://github.com/your-username/discord-random-bot.git
   cd discord-random-bot
   fly launch --no-deploy --copy-config --yes
   fly secrets set DISCORD_BOT_TOKEN=your_token_here
   fly deploy --ha=false
   ```

   The name `discord-random-bot` is taken, so Fly.io adds a suffix to it. `--ha=false` keeps a single machine: the default is two, and the pick history lives in a file on one of them.

6. **Done!** 🎉
   - The bot is online 24/7
   - Fits into the $5 of the Free plan (a linked card is required)
   - `fly logs` shows the logs
   - `fly status` shows the status

#### Option B: Run locally

**For development and testing:**

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/discord-random-bot.git
   cd discord-random-bot
   ```

2. **Install the dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create a `.env` file**
   ```bash
   cp .env.example .env
   nano .env
   ```
   
   Add your token:
   ```
   DISCORD_BOT_TOKEN=your_token_here
   ```

4. **Start the bot**
   ```bash
   python bot.py
   ```

5. **Check the logs** (started, connected to 1 server, 2 commands synced)
   ```
   🤖 Бот запущен: Your bot (ID: ...)
   📊 Подключен к 1 серверам
   ✅ Синхронизировано 2 команд
   ```

#### 📁 Project structure

```
discord-random-bot/
├── bot.py              # The bot itself
├── web.py              # FastAPI server for health checks
├── run.py              # Starts the bot and the web server
├── requirements.txt    # Python dependencies
├── Dockerfile          # Container for Fly.io
├── fly.toml            # Fly.io configuration
├── .dockerignore       # Files Docker skips
├── .env.example        # Example configuration
├── .gitignore          # Files Git skips
├── FLY_DEPLOY.md       # Detailed deploy guide
├── README.md           # This file
└── history.json        # Pick history (created automatically)
```

#### 🔧 Add new commands

**Example: a `/stats` command:**

```python
@bot.tree.command(name="stats", description="Show pick statistics")
async def stats_command(interaction: discord.Interaction):
    selections = history.get_recent_selections(
        str(interaction.guild_id), 
        str(interaction.channel_id), 
        limit=20
    )
    
    embed = discord.Embed(
        title="📊 Statistics",
        description=f"Total picks: {len(selections)}",
        color=discord.Color.blue()
    )
    
    await interaction.response.send_message(embed=embed)
```

#### 🎨 Change the embed style

In the `random_voice` function find:

```python
embed = discord.Embed(
    title=f"🎲 Случайный выбор из 🔊 {voice_channel.name}",
    color=discord.Color.purple(),  # Change the color
    timestamp=datetime.now()
)
```

Available colors: `blue()`, `green()`, `red()`, `gold()`, `orange()`, `purple()`

#### 🔄 Change the no-repeat logic

In the `NextButton` class find:

```python
# To turn off the auto reset, comment out these lines:
if not available:
    history.reset_used_members(self.guild_id, self.channel_id)
    available = members
```

#### 📝 Pick history

Stored in `history.json`:
```json
{
  "guild_id_channel_id": {
    "selections": [
      {
        "timestamp": "2025-11-19T10:30:00",
        "selected": "123456789"
      }
    ],
    "used_members": ["123456789", "987654321"]
  }
}
```

#### 🧪 Testing

```bash
# Start the bot locally
python bot.py

# In Discord:
/random  # Should work while you are in a voice channel
/help    # Check the help text
```

#### 🐛 Troubleshooting

**The bot does not answer commands:**
- Check that Privileged Gateway Intents are on
- Wait 5 minutes after adding the bot to the server
- Restart the Discord client

**"Missing Permissions":**
- Make sure the bot has the permissions it needs on the server
- Check that the bot can access the channel

**"Members intent is required":**
- Turn on Server Members Intent in the Developer Portal
- Restart the bot

**Commands do not sync:**
- Remove the bot from the server and add it again
- Check that the invite link includes the `applications.commands` scope

#### 🔒 Security

⚠️ **IMPORTANT:**
- **Never** commit the `.env` file to Git
- **Never** publish the bot token
- `.env` is already in `.gitignore`
- If the token leaks → press **Reset Token** in the Developer Portal right away

#### 📈 Deploy to other platforms

**Fly.io (recommended):**
```bash
fly auth login
fly launch --no-deploy --copy-config --yes
fly secrets set DISCORD_BOT_TOKEN=your_token
fly deploy --ha=false
```

**VPS (systemd service):**
```ini
[Unit]
Description=Discord Random Bot
After=network.target

[Service]
Type=simple
User=your-user
WorkingDirectory=/path/to/discord-random-bot
Environment="DISCORD_BOT_TOKEN=your_token"
ExecStart=/path/to/venv/bin/python bot.py
Restart=always

[Install]
WantedBy=multi-user.target
```

**Docker:**
```bash
docker build -t discord-random-bot .
docker run -e DISCORD_BOT_TOKEN=your_token discord-random-bot
```

#### 📄 License

MIT License — do whatever you want with the code!

---

## 🔗 Useful links

- [Discord Developer Portal](https://discord.com/developers/applications)
- [Fly.io Documentation](https://fly.io/docs/)
- [discord.py Documentation](https://discordpy.readthedocs.io/)

---

**A star ⭐ on GitHub is very motivating!**
