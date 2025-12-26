# AI Templates

Generate templates and libraries using AI. Describe what you need in natural language, and ProjectHub creates it for you.

## Getting started

1. Click **Generate with AI** on the Templates or Libraries page
2. If this is your first time, the setup wizard guides you through provider configuration
3. Describe what you want to create in the chat
4. Refine through conversation until you're happy with the result
5. Save as a template or create a project directly

## Supported providers

| Provider | Description | API Key Required |
|----------|-------------|------------------|
| **Anthropic** | Claude models (recommended for code) | Yes |
| **OpenAI** | GPT-4 and GPT-4o models | Yes |
| **Ollama** | Local models (free, private) | No (local endpoint) |

## First-time setup

When you click **Generate with AI** without a configured provider:

1. **Choose provider** – Select Anthropic, OpenAI, or Ollama
2. **Enter credentials** – API key (Anthropic/OpenAI) or endpoint URL (Ollama)
3. **Test connection** – Validates your configuration before saving
4. **Start chatting** – Opens the AI chat panel on success

Get API keys from:
- Anthropic: [console.anthropic.com](https://console.anthropic.com)
- OpenAI: [platform.openai.com](https://platform.openai.com)

For Ollama, install from [ollama.ai](https://ollama.ai) and run `ollama serve`.

## Using the chat

The AI chat panel slides in from the right side of the screen:

- **Provider selector** – Switch between configured providers mid-conversation
- **Message input** – Type your request and press Enter or click Send
- **Streaming responses** – See the AI's response as it generates
- **Action buttons** – Appear when the AI generates a valid template structure

### Example prompts

- "Create a React component library with TypeScript"
- "Generate a Next.js starter with authentication"
- "Add Tailwind CSS and dark mode support"
- "Create a Python FastAPI template with SQLAlchemy"

### Iterative refinement

The AI remembers your conversation, so you can refine incrementally:

1. "Create a basic Express.js API"
2. "Add TypeScript support"
3. "Include authentication middleware"
4. "Add a Docker configuration"

## Managing providers

Go to **Settings → AI** to:

- Change the active provider
- Update API keys
- Test connections
- Configure Ollama endpoint and model

## Security

- **API keys encrypted** – Stored using Electron's safeStorage API
- **Main process only** – All AI API calls happen in the main process
- **Keys never exposed** – Renderer process never sees decrypted keys
- **Local option** – Use Ollama for fully local, private AI

## Troubleshooting

### "API key is invalid"
- Double-check your key at the provider's console
- Ensure no extra spaces or characters
- Try generating a new key

### "Couldn't connect"
- Check your internet connection
- Verify the provider's API is not experiencing outages

### "Ollama isn't running"
- Start Ollama with `ollama serve`
- Verify it's running at `http://localhost:11434`

### "Model not installed" (Ollama)
- Run `ollama pull <model-name>` to download the model
- Check available models with `ollama list`

## Tips

- **Be specific** – "React dashboard with charts" works better than "make me something"
- **Iterate** – Start simple, then add features through follow-up messages
- **Use context** – Mention technologies, styling preferences, or patterns you want
- **Check output** – Review generated templates before saving
