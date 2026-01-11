# LockMaster Card

A custom Lovelace card for the [LockMaster](https://github.com/jtubb/LockMaster) Home Assistant integration.

## Features

- User selection dropdown
- Editable fields for name, email, and PIN
- Show/Hide PIN toggle
- Update and Delete buttons
- Real-time status display
- Form state persistence while editing

## Installation

### HACS (Recommended)

1. Add this repository as a custom repository in HACS (Frontend)
2. Search for "LockMaster Card" and install
3. Add the resource to your Lovelace configuration

### Manual Installation

1. Copy `lockmaster-card.js` to your `config/www/` directory
2. Add the resource in **Settings → Dashboards → Resources**:
   - URL: `/local/lockmaster-card.js`
   - Type: JavaScript Module

## Usage

Add the card to your dashboard:

```yaml
type: custom:lockmaster-card
entity: sensor.lockmaster_user_list
```

### Options

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `entity` | string | Yes | The LockMaster user list sensor entity |
| `title` | string | No | Custom card title |

## Requirements

- [LockMaster Integration](https://github.com/jtubb/LockMaster)
- Home Assistant 2023.1+

## Credits

Icon by [Icons8](https://icons8.com)

## License

MIT License
