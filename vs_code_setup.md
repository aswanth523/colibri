Run these in **four separate Ubuntu terminals**. Stop any old Colibri processes occupying these ports first.

```bash
{
    "name": "Colibri",
    "vendor": "customendpoint",
    "apiKey": "${input:colibriApiKey}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "qwen3.8-flash-next-colibri",
        "name": "Qwen3.8-Flash-Next",
        "url": "http://10.218.131.37:8000/v1/chat/completions",
        "toolCalling": false,
        "vision": false,
        "maxInputTokens": 28672,
        "maxOutputTokens": 4096
      },
      {
        "id": "qwen3-coder-30b-a3b-colibri",
        "name": "Qwen3-Coder-30B-A3B",
        "url": "http://10.218.131.37:8002/v1/chat/completions",
        "toolCalling": false,
        "vision": false,
        "maxInputTokens": 28672,
        "maxOutputTokens": 4096
      }
    ]
  }
```

### Terminal 1 — Qwen backend: 8000

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli serve \
  --model /root/colibri-models/qwen38-flash-next-iq2xs \
  --host 0.0.0.0 \
  --allowed-host 10.218.131.37 \
  --port 8000 \
  --ram 36 \
  --ctx 32768 \
  --auto-tier
```

### Terminal 2 — Coder backend: 8002

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli serve \
  --model /root/colibri-models/qwen3-coder-30b \
  --host 0.0.0.0 \
  --allowed-host 10.218.131.37 \
  --port 8002 \
  --ram 24 \
  --ctx 32768 \
  --auto-tier
```

### Terminal 3 — Qwen UI: 8790

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli ui \
  --host 0.0.0.0 \
  --port 8790 \
  --backend http://127.0.0.1:8000 \
  --no-browser
```

### Terminal 4 — Coder UI: 8791

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli ui \
  --host 0.0.0.0 \
  --port 8791 \
  --backend http://127.0.0.1:8002 \
  --no-browser
```

| Model | Browser UI | VS Code API base |
|---|---|---|
| Qwen | http://10.218.131.37:8790/ | `http://10.218.131.37:8000/v1` |
| Coder | http://10.218.131.37:8791/ | `http://10.218.131.37:8002/v1` |

In each UI’s **Settings → Connection**, use its respective browser URL as **Engine address**, without `/v1`, and enter the saved API key.

**Keep all four terminals open.** The RAM values are planning budgets, not hard limits. Monitor `free -h` and `vmstat 2`; stop one model if sustained swapping occurs.

#---------------------------------------------------------------------
**Yes—Qwen3-Coder can run on port 8002 alongside Qwen on 8000**, but reduce the existing Qwen RAM budget first. Its current ~51 GB usage plus Coder’s ~18 GB exceeds your available RAM.

### 1. Install Coder without starting it

```bash
cd /root/colibri

./c/coli setup \
  --model qwen3-coder-30b \
  --no-gpu \
  --no-start
```

Use the model directory reported by setup if it differs below. Setup may also change its saved default model.

### 2. Check explicit memory plans

These are **starting budgets, not guaranteed fits or hard memory limits**:

```bash
./c/coli plan \
  --model /root/colibri-models/qwen38-flash-next-iq2xs \
  --ram 36 --ctx 32768
```

```bash
./c/coli plan \
  --model /root/colibri-models/qwen3-coder-30b \
  --ram 24 --ctx 32768
```

Review both plans before proceeding.

### 3. Restart existing Qwen — terminal A

Stop its current process with **Ctrl+C**, then:

```bash
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli serve \
  --model /root/colibri-models/qwen38-flash-next-iq2xs \
  --host 0.0.0.0 \
  --allowed-host 10.218.131.37 \
  --port 8000 \
  --ram 36 \
  --ctx 32768 \
  --auto-tier
```

### 4. Start Coder — terminal B

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli serve \
  --model /root/colibri-models/qwen3-coder-30b \
  --host 0.0.0.0 \
  --allowed-host 10.218.131.37 \
  --port 8002 \
  --ram 24 \
  --ctx 32768 \
  --auto-tier
```

**Coder’s API:** `http://10.218.131.37:8002/v1`

Monitor memory:

```bash
free -h
vmstat 2
```

If sustained swapping occurs, stop one model. Both share CPU and disk bandwidth, and reducing Qwen’s cache can slow it considerably. Keep Kimi/GLM stopped during this test.
