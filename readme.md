# Postiz + n8n Quick Start

Welcome to the Postiz + n8n Quick Start Guide!

Postiz gives you the flexibility to either self-host or use their cloud service.

This guide applies to both options, but our focus here will be on the self-hosted setup integrated with n8n automation.

Follow the steps below to get everything up and running in no time!

## Prerequisites

- Docker and Docker Compose installed

## 1. X.com Developer App Settings

Before you are able to post on X, you will need to create an X app so that you can connect to the X API.

### Step 1: Create X Developer Account

1. Go to [developer.x.com](https://developer.x.com)
2. Sign up for a developer account
3. Create a new app

### Step 2: Configure App Settings

**User authentication settings:**

- **App permissions**: Read and write
- **Type of App**: Web App, Automated App or Bot (Confidential client)

**App info:**

- **Callback URL**: `http://localhost:5000/integrations/social/x`
- **Website URL**: `https://example.com`

### Step 3: Get API Credentials

1. Go to "Keys and tokens" tab
2. Copy your **API Key** and **API Secret**
3. Generate **Access Token** and **Access Token Secret**
4. Copy your **Bearer Token**

## 2. Postiz Setup

### Step 1: Start Postiz

```bash
docker-compose up -d
```

### Step 2: Access Postiz and Sign Up

1. Go to `http://localhost:5000`
2. **Sign up** for a new account (email/password)
3. **Log in** to your new account

### Step 3: Connect X Integration

1. On the Postiz dashboard, you should see an option to **"Add X Integration"** or **"Connect X"**
2. Click on it and enter your X API credentials from Step 1:
   - **API Key**: Your X API Key
   - **API Secret**: Your X API Secret
   - **Access Token**: Your X Access Token
   - **Access Token Secret**: Your X Access Token Secret
   - **Bearer Token**: Your X Bearer Token
3. **Test the connection** - it should show "Connected" or similar
4. You should now see your X account in the integrations list

### Step 4: Get Public API Key

1. In Postiz, go to **Settings** → **API**
2. Copy your **Public API Key** (you'll need this for n8n)

## 3. n8n Setup

### Step 1: Access n8n

1. Go to `http://localhost:5678`
2. Login with: `admin` / `admin123`

### Step 2: Install Postiz Node

1. Go to **Settings** → **Community Nodes**
2. Click **"Install"**
3. Enter: `n8n-nodes-postiz`
4. Click **"Install"**
5. Wait for installation to complete

### Step 3: Import Workflow

1. Click "New workflow"
2. Click "Import from file"
3. Select `n8n-import_postiz.json` from this repository
4. Click "Import"

### Step 4: Configure Postiz Credentials

1. Click on the Postiz node in the workflow
2. Click "Create New" for credentials
3. **API Key**: Paste your Postiz Public API Key (from Step 4 in Postiz Setup)
4. **Host**: `http://postiz:5000/api`
5. **Test connection** and save

### Step 5: Test the Workflow

1. Click "Execute Workflow"
2. Check the output for success
3. Verify your post appears on X

## 4. Workflow Overview

The imported workflow includes:

- **Manual Trigger**: Start the workflow
- **HTTP Request**: Get connected channels
- **Code**: Generate current timestamp and extract channel ID
- **Postiz Schedule**: Create and post content to X

## 5. Customization

### Adding More Content

Edit the "Content" field in the Postiz Schedule node to change your post text.

### Scheduling Posts

Change the "Type" from "Now" to "Specific Date" and set a future date/time.

### Adding More Social Platforms

Connect additional platforms in Postiz and update the channel ID in the workflow.

## Troubleshooting

### Common Issues

- **"Could not connect to platform"**: Check X Developer Portal settings
- **"Invalid website url"**: Use `https://example.com` instead of localhost
- **Cookie issues**: Use localhost instead of ngrok for development

### Getting Help

- Check Postiz logs: `docker-compose logs postiz`
- Check n8n logs: `docker-compose logs n8n`
- Verify X API credentials are correct
