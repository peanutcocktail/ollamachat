# Ollama Chat (Serverless)

Ollama Chat is a single-file, serverless web app that connects directly to your local Ollama instance and provides a modern, ChatGPT-like chat experience. No backend servers are required — just open the app and start chatting with any locally available model.

## Features
- ChatGPT-style interface with message bubbles, thumbnails, and code blocks
- Image inputs: attach one or more images (upload or drag+drop)
- Advanced settings (temperature, top_p, top_k, max tokens, context, seed, system prompt)
- Auto-detect local models and let you pick one to chat with
- Optional model pull flow if you don’t have any models yet
- Streaming responses with Stop and Regenerate controls and copy buttons
- Multiple chats saved locally (rename, delete, switch)

## Requirements
- [Ollama](https://ollama.com/) installed and running locally (`ollama serve`), usually at `http://localhost:11434`.
  - For secure contexts (https), the app uses `https://11434.localhost` via Pinokio’s HTTPS proxy.

## How to Use
1. Open this app in Pinokio. Since it’s serverless, Pinokio will just serve `index.html`.
2. Ensure your local Ollama instance is running.
3. Pick a model from the dropdown. If none are available, enter a model name (e.g., `llama3.1:latest`) and click Pull.
4. Click “Settings” to configure temperature, top_p, etc., and optionally a system prompt.
5. Type your prompt and press Enter to send (Shift+Enter inserts a newline). Use 📎 Attach to include images or drag and drop them into the composer.
6. Use “New chat” to start a fresh conversation. Chats are saved locally in your browser storage.

## Troubleshooting
- “Ollama unreachable” banner: Make sure `ollama serve` is running. If you’re using https, the app calls `https://11434.localhost/*` which proxies to your local Ollama.
- No models listed: Click Pull and enter a valid model name (e.g., `llama3.1:latest`).

## API Reference (Examples)
Below are examples that mirror what the app does under the hood using Ollama’s HTTP API.

### List Installed Models

JavaScript (Browser):

```js
const base = location.protocol === 'https:' ? 'https://11434.localhost' : 'http://localhost:11434';
const tags = await fetch(base + '/api/tags').then(r => r.json());
console.log(tags.models.map(m => m.name));
```

Python:

```python
import os, requests
base = 'https://11434.localhost' if os.getenv('SCHEME','https') == 'https' else 'http://localhost:11434'
resp = requests.get(f'{base}/api/tags', timeout=30)
resp.raise_for_status()
print([m['name'] for m in resp.json().get('models', [])])
```

curl:

```bash
curl -s https://11434.localhost/api/tags | jq '.models[].name'
```

### Chat Completion (Streaming)

JavaScript (Browser):

```js
const base = location.protocol === 'https:' ? 'https://11434.localhost' : 'http://localhost:11434';
const res = await fetch(base + '/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    model: 'llama3.1:latest',
    stream: true,
    messages: [
      { role: 'system', content: 'You are a helpful assistant.' },
      { role: 'user', content: 'Hello! Summarize what you can do.' }
    ],
    options: { temperature: 0.7, top_p: 0.9, top_k: 40, num_predict: 1024, num_ctx: 2048 }
  })
});
const reader = res.body.getReader();
const decoder = new TextDecoder();
let buf = '';
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  buf += decoder.decode(value, { stream: true });
  const lines = buf.split('\n');
  buf = lines.pop();
  for (const line of lines) {
    if (!line.trim()) continue;
    const obj = JSON.parse(line);
    if (obj.message && obj.message.content) {
      // append streamed tokens here
      console.log(obj.message.content);
    }
    if (obj.done) console.log('done');
  }
}
```

### Vision (Images)

Attach images by placing base64 strings in `images` on a user message. If you have a Data URL, use the part after the comma.

JavaScript (Browser):

```js
const b64 = myDataUrl.split(',')[1];
await fetch(base + '/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    model: 'llava:latest',
    stream: true,
    messages: [{ role: 'user', content: 'Describe this image', images: [b64] }]
  })
});
```

Python:

```python
import requests, json

resp = requests.post('https://11434.localhost/api/chat', json={
    'model': 'llama3.1:latest',
    'stream': True,
    'messages': [
        { 'role': 'user', 'content': 'Hello! Summarize what you can do.' }
    ]
}, stream=True)

for line in resp.iter_lines():
    if not line: continue
    obj = json.loads(line)
    if 'message' in obj and obj['message'].get('content'):
        print(obj['message']['content'], end='', flush=True)
    if obj.get('done'): print('\n[done]')
```

curl (non-streaming example):

```bash
curl -s https://11434.localhost/api/chat \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "llama3.1:latest",
    "stream": false,
    "messages": [{"role":"user","content":"Hello!"}]
  }' | jq -r '.message.content'
```

## Project Structure
This app uses the serverless pattern: no launcher scripts are needed.

```
OllamaChat/
├── index.html     # The entire client app
├── README.md      # You are here
└── pinokio.json   # Metadata for Pinokio
```

## Notes
- The app intentionally minimizes options; it relies on Ollama defaults. If you need custom generation options (e.g., temperature), you can extend the `fetch(/api/chat)` payload in `index.html`.
- Chats are stored in localStorage (`ollamachat.*` keys) and never leave your machine.
