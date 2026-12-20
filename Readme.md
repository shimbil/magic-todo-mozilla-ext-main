# Magic Todo

Magic Todo is a lightweight Firefox extension for managing personal tasks directly from the Firefox toolbar.

## Features

- Create, edit, complete, and delete tasks
- Add task notes or descriptions and checklists/subtasks
- Set low, medium, or high priority and pin important tasks
- Organize tasks by Personal, Work, Shopping, Health, Study, and Other
- Set due dates and reminder times
- Receive Firefox notifications for scheduled tasks (with optional persistent reminders)
- View Today, Upcoming, Past, Completed, and All tasks
- Search tasks
- Export and import JSON task backups
- Display pending task count on the extension icon
- Customize notification behavior, light/dark theme, and language (English / Bengali)
- Store tasks and preferences locally with `browser.storage.local`

## Requirements

- Mozilla Firefox 140.0 or later (Manifest V3 WebExtension)

## Permissions

| Permission | Purpose |
| --- | --- |
| `storage` | Save tasks and user preferences locally |
| `alarms` | Schedule task reminders |
| `notifications` | Display task reminder notifications |

## Data and privacy

Magic Todo stores task information and preferences in Firefox's local extension storage (`browser.storage.local`). It declares `"data_collection_permissions": { "required": ["none"] }`, does not transmit task content to a developer-controlled server, and does not include analytics or advertising integrations.

## Support

- Website: https://webspl.com
- Developer: Al Shimbil Khan
- Email: shimbilmax@gmail.com
- Phone: +88 01516711976

## Version

Current extension version: `1.0.0`
