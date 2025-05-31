# Bot Commands

This document lists all available commands for the TSA Bot.

## General Commands

### `/leaderboard`
Shows the current VC hours leaderboard for all users.
- Displays top 10 users by total VC hours
- Shows total time spent in VC and points earned
- Includes team information if available
- Points are calculated based on the current multiplier

### `/eventleaderboard`
View the event VC hours leaderboard.
- Shows team rankings by total event VC hours
- Can filter to view a specific team's leaderboard
- Displays:
  - Team rankings with medals (🥇, 🥈, 🥉)
  - Total hours per team
  - Gap behind leading team
  - Top members in each team
  - Event end date

## Admin Commands

### `/assignroles`
Set up a message for team role assignment (Admin only).
- Requires Admin role
- Parameters:
  - `channel`: The channel containing the message
  - `message`: The ID of the message to track
- Users can react with ✅ to get assigned a team role
- Roles are assigned in a round-robin fashion to maintain balance

### `/setmultiplier`
Set the points multiplier for VC time (Admin only).
- Requires Administrator permissions
- Parameters:
  - `multiplier`: Points multiplier per hour (0.1 to 10)
- Example: Setting multiplier to 2 means 2 points per hour in VC

### `/clearleaderboard`
Clear all event VC points from the leaderboard (Admin only).
- Requires Administrator permissions
- Only clears event VC points, total VC hours remain unchanged
- Use with caution as this action cannot be undone

## Points System

- Points are earned based on time spent in VC
- The multiplier determines how many points are earned per hour
- Points are tracked separately for:
  - Total VC time (all-time)
  - Event VC time (during events)

## Team System

- Users can be assigned to teams through reaction roles
- Team roles are managed through the `/assignroles` command
- Team statistics are tracked in the event leaderboard
- Teams can compete for the highest total VC hours during events

## Permissions

- Most commands are available to all users
- Admin commands require either:
  - Admin role
  - Administrator permissions
- The bot requires the following permissions:
  - Manage Roles
  - Add Reactions
  - Send Messages
  - Embed Links
  - Read Message History