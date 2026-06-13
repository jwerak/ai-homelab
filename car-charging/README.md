# EV Charging Invoice Extraction

This project provides an n8n workflow for extracting charging data from EV invoice PDFs and storing it in Google Sheets.

## Features

- Webhook and form-based PDF upload
- AI-powered data extraction using Google Gemini
- Automatic storage in Google Sheets
- Extracts: Date, Location, Country, kWh, Cost per kWh, Currency, Total cost

## Running n8n as Quadlet Service

Quadlet is a systemd service generator for Podman containers. Use the following setup to run n8n as a systemd service.

### Prerequisites

- Podman installed
- systemd user services enabled

### Quadlet Configuration

Copy the quadlet files from the `quadlet/` directory to `~/.config/containers/systemd/`:

```bash
mkdir -p ~/.config/containers/systemd/
cp quadlet/*.container ~/.config/containers/systemd/
cp quadlet/*.volume ~/.config/containers/systemd/  # optional
```

The provided quadlet files include:

#### n8n.container

```ini
[Unit]
Description=n8n Workflow Automation
After=network.target

[Container]
Image=docker.io/n8nio/n8n:latest
ContainerName=n8n
PublishPort=5678:5678
Volume=n8n-data:/home/node/.n8n:Z
Environment=N8N_BASIC_AUTH_ACTIVE=true
Environment=N8N_BASIC_AUTH_USER=admin
Environment=N8N_BASIC_AUTH_PASSWORD=changeme
Environment=N8N_HOST=0.0.0.0
Environment=N8N_PORT=5678
Environment=NODE_ENV=production

[Install]
WantedBy=default.target
```

#### n8n.volume (optional, for persistent data)

```ini
[Volume]
VolumeName=n8n-data
```

### Service Management

Enable and start the service:

```bash
# Enable the service (creates systemd unit)
systemctl --user enable --now n8n.service

# Check status
systemctl --user status n8n.service

# View logs
journalctl --user -u n8n.service -f

# Stop service
systemctl --user stop n8n.service

# Restart service
systemctl --user restart n8n.service
```

### Accessing n8n

Once running, access n8n at: <http://localhost:5678>

Default credentials:

- Username: admin
- Password: changeme (change this!)

### Workflow Setup

1. Import the workflow from `n8n/car-charging-extract.json`
2. Configure Google Gemini API credentials
3. Configure Google Sheets credentials
4. Set up your Google Sheet ID and sheet name
5. Test the workflow

### Security Notes

- Change the default password
- Configure proper authentication for production use
- Use HTTPS in production environments
- Secure API keys and credentials

### Updating n8n

To update to the latest n8n version:

```bash
# Pull latest image
podman pull docker.io/n8nio/n8n:latest

# Restart service
systemctl --user restart n8n.service
```

## Posting PDFs via Webhook

```bash
curl -X POST \
  http://localhost:5678/webhook/charging-invoice \
  -F "Invoice_PDF=@/path/to/invoice.pdf" \
  -H "Content-Type: multipart/form-data"
```
