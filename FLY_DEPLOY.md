# Deploy to Fly.io

How to deploy Discord Random Bot to Fly.io.

## Before you start

### 1. Create a Discord bot

1. Open https://discord.com/developers/applications
2. Press **New Application** and name your bot
3. Go to **Bot** → **Add Bot**
4. Copy the **Token** (you will need it for the setup)
5. Turn on **Privileged Gateway Intents:**
   - ✅ Presence Intent
   - ✅ Server Members Intent
   - ✅ Message Content Intent

### 2. Invite the bot to your server

1. Go to **OAuth2** → **URL Generator**
2. Scopes: `bot` + `applications.commands`
3. Bot Permissions:
   - Send Messages
   - Embed Links
   - Use Slash Commands
   - View Channels
4. Open the generated URL and choose your server

---

## Install the Fly.io CLI

### macOS/Linux:
```bash
curl -L https://fly.io/install.sh | sh
```

### After installing:
```bash
fly auth login
```

---

## Deploy

### Step 1: Clone the repository and enter it
```bash
git clone https://github.com/IvanLutsenko/discord-random-bot.git
cd discord-random-bot
```

### Step 2: Create the Fly.io app
```bash
fly launch --no-deploy --copy-config --yes
```

The name `discord-random-bot` is taken, so Fly.io adds a suffix to it. The region comes from `fly.toml` (`ams`), and you can change it there.

### Step 3: Set the secrets
```bash
fly secrets set DISCORD_BOT_TOKEN=your_token_here
```

### Step 4: Deploy
```bash
fly deploy --ha=false
```

`--ha=false` keeps a single machine: the default is two, and the pick history lives in a file on one of them.

### Step 5: Check the status
```bash
fly status
```

---

## Useful commands

### View the logs
```bash
fly logs
```

### Check the health
```bash
fly checks
```

### Open a console
```bash
fly console
```

### Restart
```bash
fly apps restart
```

### Scale
```bash
fly scale count 1
fly scale memory 256
```

---

## Monitoring

### Live metrics
```bash
fly dashboard
```

### Resource usage
```bash
fly status --all
```

---

## Update

After you change the code:
```bash
git add .
git commit -m "describe your changes"
git push

fly deploy
```

---

## Troubleshooting

### The bot does not answer commands:
1. Check the logs: `fly logs`
2. Make sure the token is set: `fly secrets list`
3. Check that Gateway Intents are on in the Discord Developer Portal

### "Missing Access" error:
- Make sure the bot has the permissions it needs on the server
- Check that the bot can access the channel

### The app crashes:
```bash
fly logs --tail  # Live logs
fly restart      # Restart
```

### Health check failing:
- Check that the `/health` endpoint answers
- `curl https://your-app.fly.dev/health`

---

## Configuration

Main settings in `fly.toml`:

```toml
app = "discord-random-bot"  # App name
primary_region = "ams"      # Region (you can change it)

[http_service]
  internal_port = 8000      # Health check port
  min_machines_running = 1  # Minimum machines

[[vm]]
  memory_mb = 256           # Memory
  cpus = 1                  # CPU
```

---

## Cost

- **Free plan:** $5 of usage a month, a linked card is required
- **The bot uses:** ~256MB RAM
- **Approximate cost:** $2–3 a month, fits into the $5 of the Free plan
- **No spending cap:** if you go over $5, Fly.io moves you to a paid plan and bills the whole month

---

## Links

- [Fly.io Documentation](https://fly.io/docs/)
- [Discord.py Documentation](https://discordpy.readthedocs.io/)
- [Discord Developer Portal](https://discord.com/developers/applications)
