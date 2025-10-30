# NovaAI Setup Guide - Detailed Instructions

This guide walks you through setting up NovaAI in n8n from scratch.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Import Workflow](#import-workflow)
3. [Configure Credentials](#configure-credentials)
4. [Setup Slack App](#setup-slack-app)
5. [Activate & Test](#activate--test)
6. [Troubleshooting](#troubleshooting)

## Prerequisites

Before starting, ensure you have:

- ✅ n8n instance running (http://35.239.186.65:5678)
- ✅ Slack workspace admin access
- ✅ Slack Bot Token (`xoxb-...`)
- ✅ Google Gemini API key (`AIza...`)
- ✅ NovaAI Slack app already created

### Required Slack Permissions

Your Slack app needs these OAuth scopes:
- `app_mentions:read` - To see @NovaAI mentions
- `chat:write` - To send messages
- `channels:history` - To read channel messages
- `channels:read` - To get channel info
- `users:read` - To get user names

## Step 1: Import Workflow

### Option A: Via n8n UI

1. Open n8n: http://35.239.186.65:5678
2. Click **"Workflows"** in left sidebar
3. Click **"Import from File"** button (top-right)
4. Select `workflows/novaai-sales-assistant.json`
5. Click **"Import"**

### Option B: Via API

```bash
curl -X POST "http://35.239.186.65:5678/api/v1/workflows" \
  -H "X-N8N-API-KEY: YOUR-N8N-API-KEY" \
  -H "Content-Type: application/json" \
  -d @workflows/novaai-sales-assistant.json
```

## Step 2: Configure Credentials

### Slack Credential

1. Open the imported workflow
2. Click on the **"Send to Slack"** node (bottom right)
3. In the **Credential** dropdown, click **"+ Create New Credential"**
4. Select **"Slack API"**
5. Fill in:
   - **Name**: `Slack - NovaAI`
   - **Access Token**: `xoxb-YOUR-SLACK-BOT-TOKEN` (get from Slack app OAuth & Permissions)
6. Click **"Save"**
7. The node should now show the credential selected

### Gemini API Configuration

The Gemini API key is embedded in the HTTP Request node for simplicity.

**Current setup:**
- Node: **"Gemini AI - Process Message"**
- Uses direct HTTP requests to Gemini API
- API key passed as query parameter

**To update the API key:**

1. Click on **"Gemini AI - Process Message"** node
2. Scroll to **"Query Parameters"**
3. Find the parameter named `key`
4. Update value to: `YOUR-GEMINI-API-KEY` (get from https://aistudio.google.com/apikey)

**Note**: For production, consider using n8n environment variables instead of hardcoding.

## Step 3: Setup Slack App

### Get Webhook URL

1. In the workflow, click on **"Webhook - Slack Events"** node
2. Copy the **Production URL** (shows when workflow is activated)
3. URL format: `http://35.239.186.65:5678/webhook/novaai-webhook`

**Important**: The webhook only appears after activating the workflow!

### Configure Event Subscriptions

1. Go to https://api.slack.com/apps
2. Select your NovaAI app (App ID: `A09GXU22EGL`)
3. Click **"Event Subscriptions"** in left sidebar
4. Toggle **Enable Events** to **ON**
5. **Request URL**: Paste your n8n webhook URL
   - Slack will send a verification challenge
   - n8n workflow automatically responds
   - You should see ✅ **Verified**
6. **Subscribe to bot events**:
   - Click **"Add Bot User Event"**
   - Add: `app_mention`
   - Add: `message.channels` (optional - if you want NovaAI to see all messages in specific channels)
   - Add: `message.im` (for threads to work properly)
   - Add: `message.groups` (for private channels)
7. Click **"Save Changes"** at bottom

### Configure Interactivity (For Future Features)

1. In your Slack app, click **"Interactivity & Shortcuts"**
2. Toggle **Interactivity** to **ON**
3. **Request URL**: Same webhook URL as above
4. Click **"Save Changes"**

### Reinstall App

**CRITICAL**: After changing event subscriptions, you MUST reinstall the app!

1. Click **"Install App"** in left sidebar
2. Click **"Reinstall to Workspace"**
3. Review permissions
4. Click **"Allow"**

## Step 4: Activate Workflow

1. In n8n, open the NovaAI workflow
2. Toggle the switch in top-right to **Active**
3. The switch should turn green
4. Verify the webhook URL appears in the Webhook node

## Step 5: Test NovaAI

### Basic Test

1. Go to any Slack channel where NovaAI is a member
2. Type: `@NovaAI hello`
3. Wait 1-2 seconds
4. NovaAI should respond in a thread! 🎉

### Expected Response

```
👋 Hi! I'm NovaAI, your sales assistant. How can I help you today?
```

### Check n8n Execution

1. Go to **"Executions"** in n8n
2. You should see a new execution
3. Click on it to see the flow
4. Each node shows the data it processed

### Conversation Test

Try a back-and-forth conversation:

```
You: @NovaAI hello
NovaAI: 👋 Hi! I'm NovaAI...

You: What can you do?
NovaAI: I can help you with...

You: Thanks!
NovaAI: You're welcome! 😊
```

## Workflow Details

### Nodes Explained

1. **Webhook - Slack Events**
   - Receives all events from Slack
   - Triggers on POST requests

2. **Is URL Verification?**
   - Checks if Slack is verifying the webhook
   - Happens during initial setup

3. **Respond to Verification**
   - Returns challenge to Slack
   - Required for webhook verification

4. **Is App Mention or Message?**
   - Filters for `app_mention` events
   - Ignores other event types

5. **Gemini AI - Process Message**
   - Sends message text to Gemini API
   - Gets AI-generated response
   - Temperature: 0.7, Max tokens: 2048

6. **Send to Slack**
   - Posts Gemini's response back to Slack
   - Automatically responds in thread
   - Uses `thread_ts` for threading

7. **Respond OK**
   - Returns 200 OK to Slack
   - Prevents Slack from retrying

### Data Flow

```json
// Slack sends this:
{
  "type": "event_callback",
  "event": {
    "type": "app_mention",
    "user": "U07QXT4C7CJ",
    "text": "@NovaAI hello",
    "channel": "C09GSM4B0SE",
    "ts": "1730280000.123456"
  }
}

// Gemini responds with this:
{
  "candidates": [{
    "content": {
      "parts": [{
        "text": "👋 Hi! I'm NovaAI, your sales assistant..."
      }]
    }
  }]
}

// n8n sends to Slack:
{
  "channel": "C09GSM4B0SE",
  "text": "👋 Hi! I'm NovaAI...",
  "thread_ts": "1730280000.123456"
}
```

## Troubleshooting

### NovaAI Not Responding

**Check 1: Workflow Active?**
- Ensure toggle is green in n8n
- Workflow must be active to receive webhooks

**Check 2: Webhook URL Correct?**
- Copy URL from n8n Webhook node
- Paste exactly in Slack Event Subscriptions
- Look for ✅ Verified

**Check 3: App Reinstalled?**
- After changing events, must reinstall
- Slack → Install App → Reinstall to Workspace

**Check 4: Check Executions**
- n8n → Executions
- Look for errors (red)
- Click to see which node failed

### Slack Says "Webhook Failed"

**Cause**: Workflow not active or URL changed

**Fix**:
1. Activate workflow in n8n
2. Copy new webhook URL
3. Update in Slack Event Subscriptions
4. Wait for ✅ Verified

### Gemini API Error

**Error**: `401 Unauthorized`
- API key is invalid or expired
- Get new key from https://aistudio.google.com/apikey

**Error**: `429 Too Many Requests`
- Exceeded free tier: 15 requests/minute
- Wait 1 minute and try again
- Consider upgrading to paid tier

**Error**: `400 Bad Request`
- Check the request format in "Gemini AI" node
- Verify `contents` structure is correct

### Thread Not Working

**Symptom**: NovaAI responds to mentions but not follow-ups

**Cause**: Missing Slack events

**Fix**:
1. Add these events: `message.im`, `message.groups`
2. Reinstall app to workspace
3. Test by replying in thread

### Response Loop (NovaAI Replying to Herself)

**Cause**: Workflow not filtering bot messages

**Fix**: Add filter node to check `event.bot_id` is empty

## Advanced Configuration

### Add NovaAI Personality

Edit the Gemini AI node to include system prompt:

```json
{
  "contents": [{
    "parts": [{
      "text": "You are NovaAI, a friendly and professional AI sales assistant for QStarLabs. You help the team track meetings, todos, and sales activities. Be concise, helpful, and maintain a warm personality. Always respond in threads to keep conversations organized.\n\nUser message: " + event.text
    }]
  }]
}
```

### Store Conversation Context

Add a **Code** node before Gemini to:
- Store recent messages in n8n static data
- Include previous messages in Gemini request
- Maintain conversation memory

### Add Confirmation Workflow

Extend with:
- **Extract structured data** (meetings, todos)
- **Send Slack blocks** with Accept/Modify/Cancel buttons
- **Handle button clicks** via Interactivity webhook
- **Log to Google Sheets** after confirmation

## Environment Variables (Production)

For production, use n8n environment variables instead of hardcoding:

1. Go to n8n Settings → Environment Variables
2. Add:
   - `GEMINI_API_KEY`
   - `SLACK_BOT_TOKEN`
3. Reference in nodes: `{{ $env.GEMINI_API_KEY }}`

## Monitoring

### n8n Execution Log

- Shows every workflow run
- Click for detailed node output
- Filter by success/error
- Export logs for analysis

### Slack App Metrics

- api.slack.com/apps → Your App → Event Subscriptions
- Shows event delivery stats
- Failed vs successful webhooks

## Next Steps

After basic setup works:

1. ✅ Test @mentions and threads
2. ✅ Verify n8n executions
3. [ ] Add conversation memory
4. [ ] Implement data extraction (meetings/todos)
5. [ ] Add confirmation workflow with buttons
6. [ ] Integrate Google Sheets logging
7. [ ] Add HubSpot CRM sync
8. [ ] Setup SSL with domain (HTTPS webhook)

## References

- [n8n Documentation](https://docs.n8n.io/)
- [Slack API Events](https://api.slack.com/events)
- [Gemini API Docs](https://ai.google.dev/docs)
- [n8n Slack Node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.slack/)

---

**Need Help?**

Check n8n execution logs first - they show exactly what's happening at each step!
