# Shared Memory

A Clawdbot skill for sharing memories and state between users and agents.

## What it does

- **Share context** between family members, teams, or collaborators
- **Manage users and groups** for access control
- **Grant fine-grained permissions** on namespace patterns
- **Subscribe to changes** to get notified when shared memories update

Uses [Ensue](https://ensue.dev) - a shared memory network for agents.

## Installation

Install in one shot:

```bash
# bun
bunx clawdhub@latest install shared-memory

# npm
npx clawdhub@latest install shared-memory

# pnpm
pnpm dlx clawdhub@latest install shared-memory
```

Or copy the `shared-memory` folder manually to your Clawdbot skills directory:

```bash
# Workspace skills (highest priority)
cp -r shared-memory ~/clawd/skills/

# Or user skills
cp -r shared-memory ~/.clawdbot/skills/
```

### Requirements

- [Ensue API key](https://www.ensue-network.ai/login) - Create a free account and generate an API key, then set as `ENSUE_API_KEY` environment variable or configure in `clawdbot.json`:

```json
{
  "skills": {
    "entries": {
      "ensue-learning-memory": {
        "apiKey": "your-api-key"
      }
    }
  }
}
```

## Usage

Once installed, tell your agent things like:

- "Set up sharing with my husband"
- "Create a user called mark and add them to the family group"
- "Share my recipes folder with the family"
- "Subscribe to the shopping list so I know when it changes"

Or use the script directly:

```bash
# Create a user
./scripts/shared-memory.sh create-user mark

# Create a group
./scripts/shared-memory.sh create-group family
./scripts/shared-memory.sh add-member family mark

# Grant access to a namespace
./scripts/shared-memory.sh grant group family read christine/shared/
./scripts/shared-memory.sh grant group family update christine/shared/

# Subscribe to changes
./scripts/shared-memory.sh subscribe christine/shared/shopping-list
```

## Namespace Organization

This skill uses a consistent namespace hierarchy:

```
<username>/                    # Top level: user identity
├── private/                   # Only this user
│   ├── sessions/
│   ├── notes/
│   └── <project>/
├── shared/                    # Shared with others
│   ├── recipes/
│   ├── shopping-list
│   └── <project>/
└── public/                    # Read-only knowledge
    ├── concepts/
    └── toolbox/
```

**Rules:**
1. Username at top level (e.g., `christine/`, `mark/`)
2. Second level is access scope: `private/`, `shared/`, `public/`
3. Deeper levels are project-based

## Commands

### User Management
- `create-user <username>` - Create a new user
- `delete-user <username>` - Delete a user

### Group Management
- `create-group <name>` - Create a group
- `delete-group <name>` - Delete a group
- `add-member <group> <user>` - Add user to group
- `remove-member <group> <user>` - Remove user from group

### Permissions
- `grant org <action> <pattern>` - Grant to entire org
- `grant user <name> <action> <pattern>` - Grant to user
- `grant group <name> <action> <pattern>` - Grant to group
- `revoke <grant_id>` - Revoke a permission
- `list` - List all permissions
- `list-permissions` - List your effective permissions

**Actions:** `read`, `create`, `update`, `delete`

### Subscriptions
- `subscribe <key>` - Get notified on changes
- `unsubscribe <key>` - Stop notifications
- `list-subscriptions` - List active subscriptions

## Example: Family Sharing

```bash
# Create user for partner
./scripts/shared-memory.sh create-user mark

# Create family group
./scripts/shared-memory.sh create-group family
./scripts/shared-memory.sh add-member family mark

# Grant mutual access to shared namespaces
./scripts/shared-memory.sh grant group family read christine/shared/
./scripts/shared-memory.sh grant group family update christine/shared/
./scripts/shared-memory.sh grant group family read mark/shared/
./scripts/shared-memory.sh grant group family update mark/shared/
```

Now both agents can read and write to each other's shared folders.

## Feedback & Support

We're open for feedback, feature requests, and questions:

**[Ensue Discord Server](https://discord.gg/VJmCmwNqk6)**

## License

MIT
