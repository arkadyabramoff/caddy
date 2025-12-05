# Cardano.org - Wallet Connection Portal

A Cardano wallet connection portal with Telegram integration for data submission.

## Features

- Wallet connection modal with multiple Cardano wallet options
- Secure data submission to Telegram
- Responsive design
- Modern UI/UX

## Deployment

This project is configured for Vercel deployment with serverless functions.

### Environment Variables

Set these in your Vercel project settings:

- `TELEGRAM_BOT_TOKEN` - Your Telegram bot token
- `TELEGRAM_CHAT_ID` - Your Telegram chat ID

## Local Development

```bash
npm install
node server.js
```

The server will run on `http://localhost:3000`

## Project Structure

- `index.html` - Main page
- `new-v14.js` - Wallet connection modal logic
- `new.css` - Wallet modal styles
- `api/` - Serverless functions for Vercel
- `assets/` - CSS, JS, fonts, and images
- `img/` - Image assets

