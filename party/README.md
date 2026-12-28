# Party Cog

A Discord bot cog for creating and managing party signups with role-based compositions.

## Features

- **Create Parties**: Set up parties with predefined or freeform roles
- **Interactive Signups**: Users sign up via Discord buttons and modals
- **Role Management**: Support for both predefined and custom roles
- **Scheduled Times**: Set dates/times for parties (displayed with Discord's native timestamps)
- **Multiple Role Signups**: Users can sign up for multiple distinct roles when enabled
- **Leave Party**: Users can leave parties with a single button click
- **Configuration**: Guild-wide settings for multiple signups per role
- **Permissions**: Only party creators or server admins can manage parties
- **Party Management**: List, delete, and add descriptions to parties
- **Hide Empty Roles**: Optionally hide predefined roles that have no signups

## Commands

### User Commands

#### `[p]party create [name] [roles...]`
Create a new party with predefined roles.

You can use this command in two ways:

1. **Interactive Modal** (Recommended): Call without arguments to open a form
   ```
   [p]party create
   ```
   This opens an interactive form where you can specify:
   - Party title
   - Description (optional)
   - Roles (one per line, max 25)
   - Whether to allow multiple signups per role
   - The maximum number of roles each user can sign up for

2. **Traditional Command**: Provide title and roles as arguments
   ```
   [p]party create "Raid Night" Tank Healer DPS
   [p]party create "Game Night" Player1 Player2 Player3 Player4
   [p]party create "PvP Team" Warrior Mage Archer
   ```

When using the command format:
- Users can only select from the specified roles
- At least one role must be specified
- Roles can be separated by spaces or commas
- Multi-word roles should use comma separation: `[p]party create "Siege" "Siege Crossbow, Energy Shaper, GA"`

#### `[p]party list`
List all active parties in the server.

Shows party name, ID, number of roles, total signups, and author.

### Management Commands

#### `[p]party delete <party_id_or_title>`
Delete a party by ID or title (requires author or admin permissions).

You can delete a party by its ID or by its title. If multiple parties have the same title, you'll be asked to use the party ID instead.

**Examples:**
```
[p]party delete abc123
[p]party delete Raid Night
```

#### `[p]party description <party_id> <description>`
Set the description for a party (requires author or admin permissions).

**Example:**
```
[p]party description abc123 Join us for a fun raid tonight!
```

#### `[p]party settime <party_id> <datetime>`
Set or clear the scheduled date and time for a party in UTC (requires author or admin permissions).

Use "clear" or "none" to remove an existing scheduled time.

**Supported formats:**
- `YYYY-MM-DD HH:MM` (e.g., 2024-01-15 20:00)
- `YYYY-MM-DD HH:MM:SS` (e.g., 2024-01-15 20:00:00)
- `YYYY-MM-DD` (time defaults to 00:00:00)

**Examples:**
```
[p]party settime abc123 2024-01-15 20:00
[p]party settime abc123 clear
```

The scheduled time will be displayed in party embeds and the party list using Discord's native timestamp formatting (showing both full time and relative time).

#### `[p]party rename-option <party_id> <old_option> <new_option>`
Rename an option/role in a party (requires author or admin permissions).

This command updates the role name in the party's role list and migrates all signups from the old role name to the new role name.

**Examples:**
```
[p]party rename-option abc123 Tank "Main Tank"
[p]party rename-option abc123 "Off Tank" "Secondary Tank"
```

### Admin Commands

#### `[p]party config <setting> <value>`
Configure party settings for the server (requires admin or manage_guild permissions).

**Settings:**
- `allow_multiple_per_role`: yes/no - Allow multiple users to signup for the same role

**Example:**
```
[p]party config allow_multiple_per_role yes
```

## Usage Flow

1. **Create a Party**: Use `[p]party create` to create a new party
   - Without arguments: Opens an interactive form (recommended)
     - Includes optional scheduled date/time field (UTC)
   - With arguments: Traditional command-based creation
     - Use `[p]party settime` to add a scheduled time afterward
2. **Users Sign Up**: Click the "Sign Up" button on the party message
3. **Select Role**: Choose from a dropdown menu of predefined roles
4. **Update Role**: Click "Sign Up" again to change your role
5. **Leave Party**: Click the "Leave" button to remove yourself
6. **Edit Party**: Click the "Edit" button (creator/admin only) to modify:
   - Party title
   - Description
   - Available roles
   - Multiple signup settings
   - Scheduled date/time

## Discord UI Components

The cog uses modern Discord UI components:

- **Buttons**: Sign Up, Leave, Edit, and Delete buttons on party messages
- **Select Menus**: Dropdown for choosing from predefined roles
- **Modals**: Interactive forms for:
  - Creating new parties (with all settings)
  - Editing existing parties (title, description, roles, configuration)
  - Role selection (for freeform entry)
- **Embeds**: Rich party information display with signups

## Configuration

### Guild Settings

- **allow_multiple_per_role**: Controls whether multiple users can sign up for the same role
  - Default: `True` (multiple signups allowed)
  - Can be changed per server by admins

### Party Settings

- **allow_freeform**: Always `True` - users can enter custom roles
- **roles**: List of predefined roles for the party
- **signups**: Dictionary mapping roles to list of user IDs
- **max_signups_per_user**: Maximum distinct roles a user may select (default: `1`)
- **scheduled_time**: Optional Unix timestamp (float) for party start time in UTC

Set `max_signups_per_user` in the create or edit modal's Settings field to any
positive whole number, for example `max_signups_per_user=2`.

Set `show_empty=no` in the create or edit modal's Settings field to hide
predefined roles that have no signups. The default is `show_empty=yes`.

## Data Storage

The cog uses Red-bot's Config system to store:

- Party data (name, description, roles, signups, author, etc.)
- Guild-wide settings
- Message IDs for party embeds

## Permissions

The cog requires these Discord permissions:
- `send_messages`: To send party messages
- `embed_links`: To display rich embeds
- `manage_messages`: To delete party messages when parties are deleted

## Persistent Views

The cog implements persistent views that survive bot restarts:
- Views are re-registered on bot startup
- Buttons continue to work on old messages after restarts
- Party IDs are used to maintain state

## Implementation Details

### User Caching
The cog implements smart user caching to optimize performance:
1. Check instance cache first
2. Try `bot.get_user()` (from bot cache)
3. Fallback to `bot.fetch_user()` (API call)
4. Store result in instance cache

### Smart Truncation
If party signups exceed Discord's embed field limit (1024 characters):
- Content is truncated at line boundaries (not mid-line)
- Shows how many additional roles are hidden
- Prevents cutting off text mid-word

### Async Architecture
All Discord operations are async:
- User lookups
- Embed generation
- Message updates
- Config operations

## Dependencies

This cog has no external dependencies beyond Red-bot core and discord.py.

## Author

Created by psykzz for the Red-bot Discord bot framework.
