# AI models

An **AI model** config pairs an AI provider (OpenAI, Anthropic, etc.) with a model and your API key. It's the "brain" that reads your knowledge base and writes every message to your leads. You bring your own key, so AI usage is billed by your provider, not by [[ app.name ]].

<span class="tj-path">Setup › **AI Models**</span>

## Supported providers

| Service | Where to get a key | Good to know |
|---|---|---|
| **OpenAI** | [platform.openai.com](https://platform.openai.com/api-keys) | GPT and o-series models |
| **Azure OpenAI** | [Azure portal](https://portal.azure.com) | OpenAI models in your own Azure resource. Needs your endpoint and a deployment name |
| **Anthropic Claude** | [console.anthropic.com](https://console.anthropic.com/settings/keys) | Claude models |
| **Google Gemini** | [Google AI Studio](https://aistudio.google.com/app/apikey) | Gemini models |
| **OpenRouter** | [openrouter.ai](https://openrouter.ai/settings/keys) | One key for hundreds of models from many providers |
| **DeepSeek** | [platform.deepseek.com](https://platform.deepseek.com/api_keys) | Low-cost chat and reasoning models |
| **Grok (xAI)** | [console.x.ai](https://console.x.ai) | Grok models |
| **Groq** | [console.groq.com](https://console.groq.com/keys) | Very fast open models (Llama, Qwen…) |
| **Mistral AI** | [console.mistral.ai](https://console.mistral.ai/api-keys) | Mistral models |
| **Cohere** | [dashboard.cohere.com](https://dashboard.cohere.com/api-keys) | Command models |
| **Perplexity** | [perplexity.ai](https://www.perplexity.ai/account/api) | Sonar models that also search the web |
| **Together AI** | [api.together.ai](https://api.together.ai/settings/api-keys) | Open models from many makers (Llama, Qwen, DeepSeek…) |
| **Fireworks AI** | [fireworks.ai](https://app.fireworks.ai/settings/users/api-keys) | Fast open models |
| **Cerebras** | [cloud.cerebras.ai](https://cloud.cerebras.ai) | Very fast answers |
| **Moonshot AI (Kimi)** | [platform.moonshot.ai](https://platform.moonshot.ai/console/api-keys) | Kimi models |
| **Qwen (Alibaba Cloud)** | [Model Studio](https://www.alibabacloud.com/help/en/model-studio/get-api-key) | Qwen models. Use a key from the Singapore (international) region |
| **Other (OpenAI-compatible)** | Your provider | Any provider or server with an OpenAI-compatible API, at its own address |

Step-by-step instructions for each provider are in [AI provider API keys](../third-party/ai-provider-keys.md). Want a provider that isn't listed? If it offers an OpenAI-compatible API, add it as **Other (OpenAI-compatible)** — see [Your own endpoint](#your-own-endpoint). Many models are also on **OpenRouter**.

## Add an AI model

<div class="steps" markdown>

1. Go to **AI Models** and click **Add AI model**.
2. **Name**: something you'll recognise, e.g. *GPT-4o Production*.
3. **Service**: choose the provider.
4. **Endpoint URL** (Azure OpenAI and Other only): the address to send requests to. See [Your own endpoint](#your-own-endpoint).
5. **API Key**: paste your key. Click **Where do I find this?** for the provider's steps. For **Other (OpenAI-compatible)** the key is optional, for servers that don't use one.
6. **Model**: once the key is in, the list shows the models **your key can use**, with the names the provider expects. (OpenRouter and Perplexity show their full model list straight away.) Models that are being retired show a warning and an end date; ones that have already ended can't be selected. Choose **Custom...** to type a model name that isn't listed. For **Azure OpenAI** this field is **Deployment name**: type the name you gave the deployment in Azure (Azure doesn't let us list deployments with a key).
7. Click **Test**. [[ app.name ]] sends the message "Hi" to that model with your key and waits for its answer. A green :lucide-shield-check: message, with the model's reply underneath, means the key, the model and the reply format all work. A red message says which one is wrong. The test uses a few tokens on your provider account.
8. Turn on **Set as Active** if this should be the model your campaigns use.
9. Click **Add**. Saving runs the same check if you didn't just press **Test**, so a wrong key, model name or endpoint is never saved.

</div>

!!! note "Your key is safe"
    API keys are encrypted before they're stored and are never shown again. When you edit a config, leave **API Key** blank to keep the existing key.

## Your own endpoint

**Azure OpenAI** and **Other (OpenAI-compatible)** send requests to an address you enter in **Endpoint URL**.

- **Azure OpenAI**: paste your resource's endpoint from **Keys and Endpoint** in the Azure portal, e.g. `https://my-resource.openai.azure.com`. Any URL from the same resource works; [[ app.name ]] uses its `/openai/v1` API. Azure AI Foundry endpoints (`…services.ai.azure.com`) work too.
- **Other (OpenAI-compatible)**: paste the provider's base URL, usually ending in `/v1`, e.g. `https://api.example.com/v1`. If you paste a full `…/chat/completions` address, the end is trimmed for you. The model list comes from the server's `/models` page; if it has none, choose **Custom...** and type the model name.

For your security, [[ app.name ]] only calls **public `https://` addresses**:

- `http://`, `localhost` and private or internal networks (`10.x`, `192.168.x`, `172.16–31.x`, cloud metadata addresses, names like `server.local`) are refused, also if a public name later points to one of them.
- A user name or password inside the URL is refused. Put the key in **API Key**.
- A server on your own network can't be reached, so it needs a public HTTPS address (for example through a gateway or tunnel you control).

## Active models

- A campaign uses the AI model chosen in its [AI & handoff step](../nurture-campaigns/ai-and-handoff.md#ai-model). Only **active** models can be chosen.
- If a campaign's model is deactivated, the campaign falls back to another active model — or **stops responding** if there's none.
- Click **Set Active** or **Deactivate** on a card to change it. If your plan allows one active model, activating another switches over to it.

## Token usage

Each card shows **Tokens (I/O)** — input and output tokens used by this config. The admin dashboard shows the workspace total under **AI usage (tokens)**. Your provider's console has the exact bill.

!!! tip "Keep costs down"
    A longer knowledge base means more tokens per reply. Keep it specific and factual — see [Knowledge base](../nurture-campaigns/knowledge-base.md#writing-tips).

## Edit or delete

- :lucide-pencil: **Edit**: change the name, model, key or endpoint, or toggle **Set as Active**. Changing the service, model, key or endpoint checks the connection again; renaming doesn't.
- :lucide-trash-2: **Delete**: removes the config permanently. Campaigns using it fall back to another active model.

## Troubleshooting

??? question "Test says the provider rejected the API key"
    The key is wrong, revoked, or belongs to a different provider than the **Service** you chose. Create a fresh key and paste it again.

??? question "Test says the model isn't recognised"
    The model name is misspelled, has been retired, or your account can't use it yet (some providers unlock newer models only after your first payment). Pick a model from the list instead of typing one, or check the exact name in your provider's docs.

??? question "Test says the model didn't answer in the right format"
    Replies to leads need a short structured (JSON) answer, and a few models, mostly very small or specialised ones, can't produce it. Pick a general chat model from the same provider.

??? question "Test fails with a billing, credit or rate-limit error"
    Most providers reject requests from accounts with no credit. Add billing or credit in your provider's console (OpenAI: *Settings → Billing*; Anthropic: *Settings → Billing*; OpenRouter: *Settings → Credits*). You can still save the model, and it starts working once the account has credit.

??? question "Test says the endpoint can't be used"
    The **Endpoint URL** must be a public `https://` address. Addresses that start with `http://`, point to `localhost` or a private network, or include a user name and password are refused. See [Your own endpoint](#your-own-endpoint).

??? question "Test says nothing answered as an OpenAI-compatible API"
    The server answered, but not at the expected path. Most providers need `/v1` at the end of the base URL (`https://api.example.com/v1`). Check the provider's docs for its "OpenAI-compatible base URL".

??? question "Test says it couldn't connect to the endpoint"
    The server didn't accept the connection. Check the address and port, that the server is running and reachable from the internet, and that its HTTPS certificate is valid (self-signed certificates are refused).

??? question "Azure says the deployment doesn't exist"
    **Deployment name** must be the name of a deployment in that resource, not the model's name (unless you named the deployment after the model). New deployments can take a few minutes to start answering.

??? question "The model list doesn't load"
    Check the API key first: the list comes from your provider using that key. If the provider is having problems, [[ app.name ]] shows the models it already knows about. You can also choose **Custom...** and type the model name.

??? question "The AI stopped replying to leads"
    Check that at least one AI model is **Active**, that your provider account still has credit, and look for an error alert email (turn these on in [Account settings](../account/account-settings.md#emails)).
