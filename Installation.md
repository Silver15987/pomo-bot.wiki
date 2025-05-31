# Installation Guide 🛠️

## Quick Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/pomo-bot.git
cd pomo-bot
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment
1. Copy `.env.example` to `.env`
2. Fill in your configuration:
```env
DISCORD_TOKEN=your_bot_token
MONGODB_URI=your_mongodb_uri
PREFIX=!
```

### 4. Start the Bot
```bash
npm start
```

## Detailed Installation

### Prerequisites Check
1. Verify Node.js version:
```bash
node --version  # Should be v16 or higher
```

2. Verify MongoDB:
```bash
mongod --version  # Should be v4.4 or higher
```

### Database Setup

1. Start MongoDB:
```bash
mongod --dbpath /path/to/data/db
```

2. Create database and user:
```javascript
use pomo-bot
db.createUser({
  user: "pomobot",
  pwd: "your_password",
  roles: ["readWrite"]
})
```

### Bot Configuration

1. Create `config.json`:
```json
{
  "prefix": "!",
  "defaultCooldown": 3,
  "ownerID": "your_discord_id",
  "activity": "Studying"
}
```

2. Set up permissions:
- Create necessary roles
- Configure role hierarchy
- Set up channel permissions

### Development Setup

1. Install development dependencies:
```bash
npm install --save-dev nodemon
```

2. Add to `package.json`:
```json
{
  "scripts": {
    "dev": "nodemon index.js",
    "start": "node index.js"
  }
}
```

### Production Setup

1. Install PM2:
```bash
npm install -g pm2
```

2. Start with PM2:
```bash
pm2 start index.js --name "pomo-bot"
```

3. Set up auto-restart:
```bash
pm2 startup
pm2 save
```

## Verification

### Bot Check
1. Check bot status:
```bash
pm2 status
```

2. View logs:
```bash
pm2 logs pomo-bot
```

### Functionality Test
1. Test basic commands
2. Verify voice channel tracking
3. Check role assignment
4. Test event system

## Troubleshooting

### Common Issues
1. Bot not starting
   - Check environment variables
   - Verify MongoDB connection
   - Check Discord token

2. Permission errors
   - Verify bot permissions
   - Check role hierarchy
   - Review channel permissions

3. Database issues
   - Check MongoDB connection
   - Verify database user
   - Check database permissions

## Maintenance

### Regular Updates
1. Pull latest changes:
```bash
git pull origin main
```

2. Update dependencies:
```bash
npm update
```

3. Restart bot:
```bash
pm2 restart pomo-bot
```

### Backup
1. Database backup:
```bash
mongodump --db pomo-bot
```

2. Configuration backup:
```bash
cp .env .env.backup
cp config.json config.json.backup
```

## Support

Need help? Check:
- [Troubleshooting](Troubleshooting) guide
- [Common Issues](Common-Issues)
- Discord server
- GitHub issues

---

<p align="center">
  Ready to configure? Check out the [Configuration](Configuration) guide!<br>
  🍅 © 2025 Pratiman Joshi. Contributions welcome ✨
</p> 