# Discord Moderation Bot

A Discord moderation bot developed in **Python** using `discord.py`, featuring automated message filtering, moderation commands, and persistent logging. The bot helps server administrators manage their communities by detecting prohibited content, enforcing server rules, and recording moderation activity through Discord slash commands.

## Features

### AutoMod
- **Word Filtering:** Automatically detects and removes messages containing prohibited words, including attempts to bypass the filter using character substitutions and leetspeak.
- **Link Filtering:** Detects and removes messages containing links.
- **Spam Detection:** Identifies repeated messages and excessive message activity within a short time window.
- **Filter Controls:** Allows administrators to enable or disable word and link filtering, including temporary deactivation.
- **Exemptions:** Supports user, role, and channel exemptions for individual filters or all filters.

### Logging System
- **Persistent Logs:** Uses SQLite to store moderation activity.
- **Action Tracking:** Records moderation actions, affected users, moderators, reasons, and timestamps.
- **Moderation History:** Allows moderators to retrieve a user's recent moderation history through the `/get_logs` command.
- **Server-Based Records:** Associates moderation activity with individual Discord servers.
- **Asynchronous Database Operations:** Uses `aiosqlite` to handle database queries without blocking the bot's event loop.

### Moderation Commands
- **Kick & Ban:** Remove users from a server, with optional reasons.
- **Unban:** Remove an existing server ban.
- **Timeout:** Temporarily restrict a member from communicating.
- **Warn:** Issue warnings to members with recorded reasons.
- **Purge:** Bulk-delete messages from a channel.
- **Permission Checks:** Restricts moderation commands to authorized moderators and administrators.
- **User Notifications:** Attempts to notify affected users through direct messages for supported moderation actions.

## Technologies Used

- **Python** — Core programming language
- **discord.py** — Discord API integration, slash commands, and event handling
- **SQLite** — Persistent storage of moderation logs and AutoMod exemptions
- **aiosqlite** — Asynchronous database operations
- **AsyncIO** — Asynchronous event handling
- **python-dotenv** — Environment variable management for bot configuration

## Project Structure

```text
discord-mod-bot/
├── bot/
│   ├── main.py
│   ├── cogs/
│   │   ├── automod.py
│   │   ├── exemptions.py
│   │   └── moderation.py
│   ├── database/
│   │   ├── db.py
│   │   ├── logging_db.py
│   │   └── whitelist_db.py
│   └── utils/
│       ├── blocked_words.txt
│       ├── leet_dictionary.json
│       ├── permissions.py
│       ├── spam_filter.py
│       └── word_filter.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Technical Highlights

- **Modular Architecture:** Separates moderation commands, AutoMod functionality, and database operations into dedicated Python modules and Discord Cogs.
- **Event-Driven Programming:** Uses asynchronous event listeners to detect and respond to messages in real time.
- **Pattern Matching:** Uses regular expressions, Unicode normalization, and a configurable leetspeak dictionary to identify prohibited words.
- **Spam Detection:** Tracks recent messages using deques and monotonic timestamps to detect repeated messages and excessive activity.
- **Database Integration:** Uses SQL queries to persist moderation history and filter exemptions.
- **Permission-Based Access:** Implements permission checks for moderation and administrative commands.
- **Configurable Exemptions:** Maintains separate SQLite records for exempt users, roles, and channels.

## Project Status

Development is currently paused while I focus on improving my GUI programming skills. The project may receive additional features and improvements in the future.
