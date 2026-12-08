YUZUKI BOT — SETUP

1) Install Python 3.10+.
2) Put yuzuki_bot.py, requirements.txt and .env.example in one folder.
3) Install dependencies:
   python -m pip install -r requirements.txt
4) Copy .env.example to .env.
5) Fill API_ID, API_HASH, BOT_TOKEN, GROQ_API_KEY and OWNER_ID in .env.
6) Start:
   python yuzuki_bot.py

IMPORTANT SECURITY NOTES
- Never upload or share your .env file.
- The source file now contains no real API credentials.
- The credentials in the originally uploaded file were exposed in the chat upload.
  Revoke/regenerate the Telegram bot token with @BotFather before using the bot.
- Keep API_HASH and GROQ_API_KEY private. If you believe either was exposed elsewhere,
  rotate/revoke it from the relevant provider dashboard where supported.
- Add the bot to a group and grant only the admin permissions it needs:
  delete messages (optional), ban users (for auto-ban), and invite/manage members as needed.

Notes
- Existing yuzuki.db data is retained if you use the same DB_PATH.
- Group warnings are now tracked separately per group. Existing old global warning counts
  remain in the old users.warnings column but are no longer used by this version.

AUTO-REACTIONS
- In groups, the bot now occasionally reacts to normal text messages with ❤️ 🔥 😂 👍 ✨ or 💀.
- Group admins can run /autoreact on, /autoreact off, or /autoreact status.
- Reactions depend on Telegram group reaction settings and bot/API support. If reactions are disabled in the group, the bot quietly skips them.


GLOBAL AUTO-REACTIONS (BOT OWNER ONLY)
- In the bot's private chat, the configured owner can use /autoreact on,
  /autoreact off, and /autoreact status as the global master switch.
- In a group, that group's administrators can control the group's own setting
  with /autoreact on, /autoreact off, and /autoreact status.
- A group reacts only when both the global switch and that group's switch are ON.
- Settings are saved in SQLite and survive restarts.

FIXES IN THIS BUNDLE
- /trivia now checks replies to the quiz message (1-4); questions expire after 90 seconds.
- /autoreact in a group is controlled by that group's administrators and is saved per group.
- The bot owner can still use /autoreact on|off|status in private chat as a global master switch.
- A group reacts only when both the global switch and that group's switch are ON.
- /daily, /work and /crime now claim cooldowns atomically to prevent concurrent reward exploits.
- Webhook cleanup preserves pending Telegram updates (drop_pending_updates=false).

NOTES / LIMITATIONS
- The bot still needs to be kept running by your hosting provider. The in-process uptime counter
  resets after a restart; this bundle does not include an external uptime-monitoring service.
- Real Telegram/Groq/Pollinations API behavior must be tested with your own credentials.
- The trivia question state is in memory, so unanswered questions are lost if the bot restarts.
- Give the bot only the group permissions it needs. Auto-ban requires ban-users permission.


CONTACT OWNER BUTTON
- Set OWNER_ID to your own numeric Telegram user ID (not your bot ID).
- The Contact Owner button now uses Telegram's tg://user?id=OWNER_ID deep link,
  so you do not need a public @username.
- OWNER_USERNAME is optional and is only used as a fallback if OWNER_ID is not set.
- Telegram may only open the direct profile/chat when the account is reachable under
  Telegram's privacy and interaction rules.
