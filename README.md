# NovaAI Sales Assistant - n8n Version

NovaAI is your AI sales assistant that interacts with team members in Slack using Gemini AI. She responds to @mentions, continues conversations in threads, and helps manage sales activities.

## Overview

This is the n8n version of NovaAI, migrated from Google Apps Script to provide better flexibility and integration capabilities.

**Features:**
- 🤖 Responds to @NovaAI mentions in any Slack channel
- 💬 Continues conversations naturally in threads
- 🧠 Powered by Google Gemini AI (gemini-2.0-flash-exp)
- 📝 Extracts meetings, todos, and action items from conversations
- ✅ Requires confirmation before logging data
- 🔄 Thread-aware context management

## Architecture

```
Slack @mention → n8n Webhook → Gemini AI Processing → Slack Response (in thread)
```

### Workflow Components

1. **Webhook Trigger** - Receives Slack events
2. **URL Verification** - Handles Slack's initial setup challenge
3. **Event Filter** - Processes only app_mention events
4. **Gemini AI** - Natural language processing
5. **Slack Response** - Sends AI response back to thread
6. **Response Handler** - Returns 200 OK to Slack

## Setup Instructions

### Prerequisites

- n8n instance running (http://35.239.186.65:5678)
- Slack workspace with admin access
- Google Gemini API key
- Slack Bot Token

### Step 1: n8n Instance

Your n8n instance is already running on GCP:
- **URL**: http://35.239.186.65:5678
- **VM**: n8n-vm (us-central1-a)
- **Services**: n8n + Caddy (for future HTTPS)

### Step 2: Import Workflow

1. Open n8n: http://35.239.186.65:5678
2. Go to **Workflows** → **Import from File**
3. Upload `workflows/novaai-sales-assistant.json`
4. The workflow will be created but inactive

### Step 3: Configure Credentials

#### Slack Credential

1. Click on the **"Send to Slack"** node
2. Create new **Slack API** credential
3. Enter your Slack Bot Token: `xoxb-...`
4. Save the credential

#### Gemini API Credential

The workflow uses direct HTTP requests to Gemini API. The API key is embedded in the workflow for simplicity.

**To update the API key:**
1. Click on **"Gemini AI - Process Message"** node
2. Find the query parameter named `key`
3. Update the value to your Gemini API key

**Current API Key** (in workflow): `AIzaSyCiEBa2W9MJUEOzZvDMAi3wqhX1mnK1_u4`

### Step 4: Activate Workflow

1. Toggle the workflow to **Active** (switch in top-right)
2. Copy the webhook URL from the **"Webhook - Slack Events"** node
3. It should look like: `http://35.239.186.65:5678/webhook/novaai-webhook`

### Step 5: Configure Slack App

1. Go to https://api.slack.com/apps
2. Select your NovaAI app
3. Go to **"Event Subscriptions"**
4. Toggle **ON**
5. Paste the n8n webhook URL
6. Slack will verify with a challenge (workflow handles this automatically)
7. Subscribe to these bot events:
   - `app_mention`
   - `message.channels` (if you want her to listen in specific channels)
8. **Save Changes**

9. Go to **"Interactivity & Shortcuts"**
10. Toggle **ON**
11. Use the same webhook URL
12. **Save Changes**

### Step 6: Reinstall App to Workspace

After updating Event Subscriptions, you must reinstall:
1. Go to **"Install App"** in your Slack app settings
2. Click **"Reinstall to Workspace"**
3. Approve the permissions

### Step 7: Test NovaAI

1. Go to any Slack channel where NovaAI is invited
2. Type: `@NovaAI hello`
3. She should respond in a thread!

## Configuration

### NovaAI Bot Details

- **Bot Name**: NovaAI
- **Bot User ID**: `U09GE79AE9M`
- **Personality**: Friendly, professional AI sales assistant

### Team Members (User Mapping)

- Dorian Guzman: `U07QXT4C7CJ`
- Yang Tang: `U077RPUCV17`
- Matt Robinson: `U076YH6SVJB`
- Carlos: `D07QXT4M3B4`

### Gemini AI Settings

- **Model**: `gemini-2.0-flash-exp`
- **Temperature**: 0.7 (creative but focused)
- **Max Output Tokens**: 2048
- **Free Tier**: 15 requests/minute, 1500/day

## Workflow Details

### Event Flow

```
1. Slack sends event → n8n webhook
2. If url_verification → respond with challenge
3. If app_mention → process with Gemini
4. Send Gemini response to Slack (in thread)
5. Return 200 OK to Slack
```

### Thread Management

- NovaAI automatically responds in threads
- Uses `thread_ts` from original message
- If already in thread, continues the conversation
- Keeps context through thread structure

## Monitoring

### n8n Execution Log

1. Go to **Executions** in n8n
2. See all workflow runs
3. Click on any execution to see detailed logs
4. Check for errors or failed steps

### Common Issues

**NovaAI not responding:**
- Check workflow is **Active**
- Verify Slack webhook URL is correct
- Check n8n execution logs for errors
- Ensure Slack app is reinstalled after event changes

**Gemini API errors:**
- Check API key is valid
- Verify you're within free tier limits (15 req/min)
- Check execution logs for specific error messages

**Thread not working:**
- Ensure `message.im` event is subscribed
- Slack app must be reinstalled after adding events
- Check that bot has proper permissions

## API Keys & Credentials

**IMPORTANT**: Never commit actual credentials to git!

Store your credentials in:
- n8n credential manager (for Slack token)
- Environment variables (for production)
- Secure credential vault

See `credentials.template.json` for structure.

## Future Enhancements

- [ ] Add conversation memory/context storage
- [ ] Integrate with Google Sheets for logging
- [ ] Add confirmation workflow (Accept/Modify/Cancel buttons)
- [ ] Extract meetings and todos
- [ ] HubSpot CRM integration
- [ ] Voice message transcription
- [ ] Calendar integration
- [ ] Analytics dashboard

## Migration from Google Apps Script

This n8n version replaces the previous Google Apps Script implementation with:

**Advantages:**
- ✅ More flexible workflow design
- ✅ Better debugging and monitoring
- ✅ Easier to extend with new integrations
- ✅ Version control for workflows
- ✅ No Google Cloud project OAuth complexity
- ✅ Visual workflow builder

**What's Different:**
- Uses Gemini API key instead of Vertex AI
- Workflow runs on your GCP VM instead of Google's servers
- No need for Apps Script deployment
- Direct HTTP webhooks instead of Web App URLs

## Support

For issues or questions:
- Check n8n execution logs
- Review Slack app event subscriptions
- Verify all credentials are configured
- Test with simple `@NovaAI hello` message

## Repository Structure

```
sales-assistant-n8n/
├── workflows/
│   └── novaai-sales-assistant.json    # Main n8n workflow
├── docs/
│   └── SETUP.md                        # Detailed setup guide
├── credentials.template.json           # Credential structure (no secrets)
├── .gitignore                         # Protect sensitive data
└── README.md                          # This file
```

## License

Private repository for QStarLabs internal use.

---

**Last Updated**: October 30, 2025
**n8n Version**: 1.117.3
**Status**: Active and running on GCP
