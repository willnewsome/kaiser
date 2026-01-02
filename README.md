# 🐈‍⬛ Kaiser's Big Day

A cozy text-based adventure game where you play as Kaiser, a sleek black cat with 8 hours of unsupervised freedom.

## Play the Game

Explore the house, cause mischief, and maximize your cat satisfaction before your human returns!

**Features:**
- Multiple rooms to explore (Living Room, Kitchen, Basement, Bedroom)
- Track your Satisfaction, Energy, and Time
- Various activities with different outcomes
- Multiple endings based on your choices
- Charming, responsive design

## Local Development

```bash
# Install dependencies
npm install

# Start the server
npm start

# Visit http://localhost:3000
```

## Deploy to Render

### Option 1: Deploy via GitHub

1. Push this repository to GitHub
2. Go to [render.com](https://render.com) and sign in
3. Click **New +** → **Web Service**
4. Connect your GitHub account and select this repository
5. Render will auto-detect the settings from `render.yaml`
6. Click **Create Web Service**

### Option 2: Manual Deploy

1. Push to GitHub
2. On Render, create a new **Web Service**
3. Connect to your repo
4. Use these settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Environment:** Node

Your game will be live at `https://your-app-name.onrender.com`!

## Project Structure

```
kaisers-big-day/
├── index.html        # Complete game (HTML + CSS + JS)
├── server.js         # Express server
├── package.json      # Dependencies
├── render.yaml       # Render config
└── README.md
```

## License

MIT - Feel free to fork and create your own cat adventures!
