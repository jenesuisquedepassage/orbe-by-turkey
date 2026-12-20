# Orbe by Turkey

A simple desktop GUI to complete Discord Orb quests without installing the games.
Clean rewrite of [strykey/orbshacker](https://github.com/strykey/orbshacker).

## Features

- One-click launch of every quest game, with a timer for each one
- Bookmark button that accepts all your quests and copies the game list for you
- Steam mode for games that stay at 0 or won't start
- Available in 6 languages: English, Français, Español, Deutsch, Italiano, Português (picked automatically from your browser, can be changed top right)
- Built-in update check: a red **UPDATE** badge shows up when a new version is out

## Usage

1. Download `Orbe_by_Turkey.bat` from the latest [release](../../releases).
2. Double-click it. Python 3 is required: if it's missing, the script gives you the command to paste into the command prompt.
3. The interface opens in your browser. Follow the steps shown on screen.
4. Keep the black console window open while you use the app.

## Security

- No access to your Discord token, no data sent anywhere.
- The local server only listens on `127.0.0.1`.
- The only outgoing connections: Discord API (game list), Steam search, GitHub API (update check).

> ⚠️ Spoofing quests may violate Discord's Terms of Service. Use at your own risk.

## Screenshot

<img width="2559" height="1439" alt="Orbe by Turkey interface" src="https://github.com/user-attachments/assets/4869374d-97d2-4dda-9435-78f57bfbacf0" />
