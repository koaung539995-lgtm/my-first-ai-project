{
  "name": "AI Auto Blog Publisher",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "days",
              "daysInterval": 1,
              "triggerAtHour": 8
            }
          ]
        }
      },
      "id": "1a111111-1111-1111-1111-111111111111",
      "name": "Schedule Trigger (Daily 8AM)",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [240, 300]
    },
    {
      "parameters": {
        "url": "https://trends.google.com/trending/rss?geo=US",
        "options": {}
      },
      "id": "2b222222-2222-2222-2222-222222222222",
      "name": "Fetch Trending Topics",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [460, 300]
    },
    {
      "parameters": {
        "jsCode": "// XML/RSS ကနေ topic list ကို parse လုပ်ပြီး random 1 ခုရွေး\nconst items = $input.first().json;\n// NOTE: RSS node (n8n-nodes-base.rssFeedRead) ကို Fetch Trending Topics အစား သုံးရင် ပိုလွယ်ပါတယ်\nconst titles = items.rss?.channel?.item?.map(i => i.title) || ['AI automation tips', 'Passive income ideas 2026', 'Best productivity apps'];\nconst randomTopic = titles[Math.floor(Math.random() * titles.length)];\n\nreturn [{ json: { topic: randomTopic } }];"
      },
      "id": "3c333333-3333-3333-3333-333333333333",
      "name": "Pick Random Topic",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [680, 300]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.anthropic.com/v1/messages",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "x-api-key",
              "value": "={{ $credentials.anthropicApi.apiKey }}"
            },
            {
              "name": "anthropic-version",
              "value": "2023-06-01"
            },
            {
              "name": "content-type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={\n  \"model\": \"claude-sonnet-4-6\",\n  \"max_tokens\": 2000,\n  \"messages\": [\n    {\n      \"role\": \"user\",\n      \"content\": \"Write a complete, SEO-friendly blog article (800-1000 words) about: {{ $json.topic }}. Format response as JSON only, no markdown fences, with keys: title, body_html\"\n    }\n  ]\n}"
      },
      "id": "4d444444-4444-4444-4444-444444444444",
      "name": "Generate Article (Claude API)",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [900, 300]
    },
    {
      "parameters": {
        "jsCode": "// AI response ထဲက JSON ကို parse လုပ်ခြင်း\nconst raw = $input.first().json.content[0].text;\nlet parsed;\ntry {\n  parsed = JSON.parse(raw);\n} catch (e) {\n  // Fallback: markdown fence ပါလာရင် ဖယ်ရှား\n  const cleaned = raw.replace(/```json|```/g, '').trim();\n  parsed = JSON.parse(cleaned);\n}\n\nreturn [{ json: { title: parsed.title, body_html: parsed.body_html } }];"
      },
      "id": "5e555555-5555-5555-5555-555555555555",
      "name": "Parse AI Output",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1120, 300]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://YOUR-SITE.com/wp-json/wp/v2/posts",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBasicAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={\n  \"title\": \"{{ $json.title }}\",\n  \"content\": \"{{ $json.body_html }}\",\n  \"status\": \"publish\"\n}"
      },
      "id": "6f666666-6666-6666-6666-666666666666",
      "name": "Publish to WordPress",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [1340, 300]
    },
    {
      "parameters": {
        "chatId": "YOUR_TELEGRAM_CHAT_ID",
        "text": "=✅ Article published: {{ $('Parse AI Output').item.json.title }}\\nLink: {{ $json.link }}",
        "additionalFields": {}
      },
      "id": "7g777777-7777-7777-7777-777777777777",
      "name": "Notify via Telegram",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [1560, 300]
    }
  ],
  "connections": {
    "Schedule Trigger (Daily 8AM)": {
      "main": [[{ "node": "Fetch Trending Topics", "type": "main", "index": 0 }]]
    },
    "Fetch Trending Topics": {
      "main": [[{ "node": "Pick Random Topic", "type": "main", "index": 0 }]]
    },
    "Pick Random Topic": {
      "main": [[{ "node": "Generate Article (Claude API)", "type": "main", "index": 0 }]]
    },
    "Generate Article (Claude API)": {
      "main": [[{ "node": "Parse AI Output", "type": "main", "index": 0 }]]
    },
    "Parse AI Output": {
      "main": [[{ "node": "Publish to WordPress", "type": "main", "index": 0 }]]
    },
    "Publish to WordPress": {
      "main": [[{ "node": "Notify via Telegram", "type": "main", "index": 0 }]]
    }
  }
}