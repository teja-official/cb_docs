# AI provider API keys

[[ app.name ]] uses **your own** AI provider key, so usage is billed to your provider account. Add it in [AI models](../setup/ai-models.md), pick a model and click **Test**. [[ app.name ]] sends the model the message "Hi" and shows its reply, so you know the key and the model both work.

=== "OpenAI"

    <div class="steps" markdown>

    1. Sign in at [platform.openai.com](https://platform.openai.com/).
    2. Go to **Dashboard → API keys → Create new secret key**.
    3. Copy the key immediately (it's only shown once) and paste it into **API Key**.
    4. Make sure billing is set up under **Settings → Billing** — keys on a $0-balance account will fail.

    </div>

    [OpenAI API keys](https://platform.openai.com/api-keys){ .md-button }

=== "Azure OpenAI"

    <div class="steps" markdown>

    1. In the [Azure portal](https://portal.azure.com), open your **Azure OpenAI** (or **Azure AI Foundry**) resource.
    2. Under **Resource Management → Keys and Endpoint**, copy **KEY 1** into **API Key** and the **Endpoint** (`https://<your-resource>.openai.azure.com`) into **Endpoint URL**.
    3. Deploy a model if you haven't yet (**Azure AI Foundry → Deployments → Deploy model**).
    4. Type the **deployment's name** (not the model's) into **Deployment name**, then click **Test**.

    </div>

    The resource must be reachable from the internet: resources that only accept traffic through a private endpoint can't be used.

    [Azure portal](https://portal.azure.com){ .md-button }

=== "Google Gemini"

    <div class="steps" markdown>

    1. Go to [aistudio.google.com](https://aistudio.google.com/) and sign in with a Google account.
    2. Click **Get API key → Create API key**, choosing (or creating) a Google Cloud project.
    3. Copy the generated key and paste it into **API Key**.

    </div>

    [Google AI Studio](https://aistudio.google.com/app/apikey){ .md-button }

=== "Anthropic Claude"

    <div class="steps" markdown>

    1. Sign in at [console.anthropic.com](https://console.anthropic.com/).
    2. Go to **Settings → API Keys → Create Key**.
    3. Copy the key and paste it into **API Key**.
    4. Add credit under **Settings → Billing** if this is a new account — keys with no credit will fail requests.

    </div>

    [Anthropic Console](https://console.anthropic.com/settings/keys){ .md-button }

=== "OpenRouter"

    <div class="steps" markdown>

    1. Sign in at [openrouter.ai](https://openrouter.ai/).
    2. Go to **Settings → Keys → Create Key**.
    3. Copy the key and paste it into **API Key**.
    4. Add credit under **Settings → Credits** — pay-as-you-go across every model OpenRouter offers.

    </div>

    One key gives access to models from OpenAI, Anthropic, Google, Meta and more through a single API — handy for comparing providers without juggling separate keys.

    [OpenRouter Keys](https://openrouter.ai/settings/keys){ .md-button }

=== "DeepSeek"

    <div class="steps" markdown>

    1. Sign in at [platform.deepseek.com](https://platform.deepseek.com/).
    2. Open **API keys → Create new API key**.
    3. Copy the key (it's only shown once) and paste it into **API Key**.
    4. **Top up** your balance. DeepSeek is pay-as-you-go, and keys on a $0 balance fail.

    </div>

    [DeepSeek API keys](https://platform.deepseek.com/api_keys){ .md-button }

=== "Grok (xAI)"

    <div class="steps" markdown>

    1. Sign in at [console.x.ai](https://console.x.ai).
    2. Open **API Keys → Create API key**.
    3. Copy the key and paste it into **API Key**.
    4. Add credits under **Billing**. Requests fail without them.

    </div>

    [xAI Console](https://console.x.ai){ .md-button }

=== "Groq"

    <div class="steps" markdown>

    1. Sign in at [console.groq.com](https://console.groq.com).
    2. Open **API Keys → Create API Key**.
    3. Copy the key (it's only shown once) and paste it into **API Key**.

    </div>

    Groq runs open models (Llama, Qwen, GPT-OSS…) very fast. The free tier has tight rate limits, so add billing before going live.

    [Groq API keys](https://console.groq.com/keys){ .md-button }

=== "Mistral AI"

    <div class="steps" markdown>

    1. Sign in at [console.mistral.ai](https://console.mistral.ai).
    2. Choose a plan under **Billing** if you haven't yet (a free *Experiment* plan is available).
    3. Open **API Keys → Create new key**.
    4. Copy the key and paste it into **API Key**. A new key can take a few minutes to start working.

    </div>

    [Mistral API keys](https://console.mistral.ai/api-keys){ .md-button }

=== "Cohere"

    <div class="steps" markdown>

    1. Sign in at [dashboard.cohere.com](https://dashboard.cohere.com).
    2. Open **API Keys**. Use a **Production** key for live campaigns. *Trial* keys are free but allow only a small number of calls per month.
    3. Copy the key and paste it into **API Key**.

    </div>

    [Cohere API keys](https://dashboard.cohere.com/api-keys){ .md-button }

=== "Perplexity"

    <div class="steps" markdown>

    1. Sign in at [perplexity.ai](https://www.perplexity.ai) and open **Settings → API**.
    2. Add a payment method and buy credits. The API is pay-as-you-go.
    3. Generate an API key, copy it and paste it into **API Key**.

    </div>

    Perplexity's *Sonar* models search the web while they answer, so replies can include information from outside your knowledge base.

    [Perplexity API](https://www.perplexity.ai/account/api){ .md-button }

=== "Together AI"

    <div class="steps" markdown>

    1. Sign in at [api.together.ai](https://api.together.ai) and add credit under **Settings → Billing**.
    2. Open **Settings → API Keys** and copy your key.
    3. Paste it into **API Key**. The model list shows Together's chat models.

    </div>

    Together hosts open models from many makers (Llama, Qwen, DeepSeek and more). Use **Test**: not every model answers in the format replies need.

    [Together API keys](https://api.together.ai/settings/api-keys){ .md-button }

=== "Fireworks AI"

    <div class="steps" markdown>

    1. Sign in at [fireworks.ai](https://fireworks.ai) and add a payment method or credit.
    2. Open **Settings → API Keys**, create a key (it starts with `fw_`) and copy it.
    3. Paste it into **API Key** and pick a model. Fireworks model names look like `accounts/fireworks/models/…`.

    </div>

    [Fireworks API keys](https://app.fireworks.ai/settings/users/api-keys){ .md-button }

=== "Cerebras"

    <div class="steps" markdown>

    1. Sign in at [cloud.cerebras.ai](https://cloud.cerebras.ai).
    2. Open **API Keys**, create a key (it starts with `csk-`) and copy it.
    3. Paste it into **API Key** and pick a model.

    </div>

    Cerebras is built for very fast answers. Free-tier keys have low per-minute limits, so busy campaigns may need a paid plan.

    [Cerebras Cloud](https://cloud.cerebras.ai){ .md-button }

=== "Moonshot AI (Kimi)"

    <div class="steps" markdown>

    1. Sign in to the [Moonshot AI (Kimi) platform](https://platform.moonshot.ai) and add credit.
    2. Open **API Keys**, create a key and copy it.
    3. Paste it into **API Key** and pick a Kimi model.

    </div>

    Use a key from the international platform. Keys from the China platform (`moonshot.cn`) work with **Other (OpenAI-compatible)** and the endpoint `https://api.moonshot.cn/v1`.

    [Moonshot API keys](https://platform.moonshot.ai/console/api-keys){ .md-button }

=== "Qwen (Alibaba Cloud)"

    <div class="steps" markdown>

    1. Sign in to **Alibaba Cloud Model Studio** and choose the **Singapore** (international) region at the top right.
    2. Open **API Key**, create a key and copy it.
    3. Paste it into **API Key** and pick a Qwen model.

    </div>

    Keys only work in the region they were made in. For a key from another region, use **Other (OpenAI-compatible)** with that region's address, for example `https://dashscope-us.aliyuncs.com/compatible-mode/v1` (US).

    [Get a Model Studio API key](https://www.alibabacloud.com/help/en/model-studio/get-api-key){ .md-button }

=== "Other (OpenAI-compatible)"

    <div class="steps" markdown>

    1. Find the provider's **OpenAI-compatible base URL** in its docs. It usually ends in `/v1`, for example `https://api.example.com/v1`.
    2. Paste it into **Endpoint URL**. It must be a public `https://` address.
    3. Create an API key in the provider's console and paste it into **API Key**. Leave it empty only if your server doesn't use a key.
    4. Pick a model from the list, or choose **Custom...** and type its name if the server doesn't list models. Then click **Test**.

    </div>

    This works for most providers that aren't listed (and for your own server behind a public HTTPS address). See [Your own endpoint](../setup/ai-models.md#your-own-endpoint) for which addresses are allowed.

!!! tip "A provider that isn't listed?"
    If it offers an OpenAI-compatible API, add it as **Other (OpenAI-compatible)**. Many other models are also available through **OpenRouter** with a single key.

## Choosing a model

- **Start with a fast, inexpensive model** from a major provider — conversations are short, and speed matters on chat apps.
- Use **Test Chat** in the [Knowledge step](../nurture-campaigns/knowledge-base.md#test-chat) to compare answers before going live.
- Watch **Tokens (I/O)** on the AI model card and your provider's usage page.

## Protect your key

- Set a **monthly spend limit** in your provider's console.
- Create a **separate key** just for [[ app.name ]], so you can revoke it without affecting other tools.
- If a key leaks, revoke it at the provider, create a new one, and paste it in **AI Models → Edit**.
