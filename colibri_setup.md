# Colibri on Ubuntu: local models, network access, and VS Code

## Scope and prerequisites

This guide configures [aswanth523/colibri](https://github.com/aswanth523/colibri)
on Ubuntu 24.04. It covers an initial Qwen installation and adding Kimi K3
UD-IQ1_S without deleting the Qwen model.

Commands run on the Ubuntu server unless explicitly marked as client commands.
The examples assume a root shell, a checkout at `/root/colibri`, models under
`/root/colibri-models`, and server IP `10.218.131.37`. Replace these paths and
the IP for another environment. No actual passwords or API keys belong in Git.

The example machine has approximately 67 GB RAM, 16 CPU cores, no GPU, and an
HDD. Kimi's quantized download is approximately 594 GB and needs substantial
free disk space beyond the download for the operating system and other models.
Colibri streams experts from disk when they do not fit in RAM.

**Performance warning:** Colibri documents CPU decode of approximately
0.18-0.22 tokens/second for Kimi K3 UD-IQ1_S on its benchmark machine. An HDD
can be slower. This is not a performance guarantee for the example server.
The original Kimi checkpoint is approximately 1.56 TB and is not the download
used here.

## 1. Prepare the checkout

Install the basic tools needed for the CPU build and isolated Python tooling:

```bash
apt update
apt install -y git build-essential python3 python3-venv curl openssl
```

For a new installation only:

```bash
git clone https://github.com/aswanth523/colibri.git /root/colibri
```

If the checkout already exists, do not clone over it. Inspect its revision:

```bash
cd /root/colibri
git status --short
git rev-parse HEAD
./c/coli --help
```

`coli` is a repository launcher, not an Ubuntu apt package. Use `./c/coli`
from the checkout; `apt install coli` will not install this project.

If an older checkout lacks Kimi GGUF support, review its local changes first.
Only update a clean checkout on the intended branch:

```bash
git pull --ff-only
```

Record the revision when troubleshooting. UI behavior and supported options
can change between revisions.

## 2. Install the initial Qwen model (optional)

Skip this section if Qwen is already downloaded and working.

```bash
cd /root/colibri
./start-here.sh
```

Choose a displayed model number. The setup detects hardware, builds the engine,
downloads weights, and starts the server. Run command-line options before the
interactive prompt, not as an answer to the numbered menu:

```bash
./c/coli setup --list
./start-here.sh --all
```

This guide's Qwen start command assumes the setup created
`/root/colibri-models/qwen38-flash-next-iq2xs`. Use the actual directory reported
by your setup if it differs.

Press **Ctrl+C** to stop the setup's foreground server before starting the
network-accessible server below. Do not run two servers on the same port.

## 3. Generate and persist an API key

Colibri requires an API key before binding beyond localhost. Generate it once,
outside the checkout, with root-only permissions:

```bash
mkdir -p /root/.config/colibri
chmod 700 /root/.config/colibri

(
  set -e
  umask 077
  key_file=/root/.config/colibri/api-key
  if [ ! -e "$key_file" ]; then
    openssl rand -hex 32 > "$key_file"
  fi
  test -s "$key_file"
  chmod 600 "$key_file"
)
```

Rerunning this block preserves the existing key. Stop if it reports an error;
do not continue with an empty key file.

Load the key in each shell that starts Colibri:

```bash
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"
test -n "$COLI_API_KEY"
```

The key file survives reboots; the exported environment variable does not.
For browser and VS Code configuration, privately copy the saved value into a
password manager and the client's key field. Do not put it in Git, screenshots,
shared logs, or chat messages. It is not the Ubuntu login password.

## 4. Start the API on the private network

This guide uses separate API and UI processes to keep their ports explicit.
Some revisions of `coli web` serve a dashboard on the API port; others use a
separate UI on 8790. Do not assume every revision behaves identically.

In **server terminal A**, load the saved key and start Qwen:

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli serve \
  --model /root/colibri-models/qwen38-flash-next-iq2xs \
  --host 0.0.0.0 \
  --allowed-host 10.218.131.37 \
  --port 8000 \
  --auto-tier
```

`--host 0.0.0.0` listens on all IPv4 interfaces. `--allowed-host` permits the
machine IP through Colibri's Host-header guard. Neither setting opens a firewall
nor provides encryption. Keep this terminal open and wait for engine readiness.

In **server terminal B**, start the browser UI against the local API:

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli ui \
  --host 0.0.0.0 \
  --port 8790 \
  --backend http://127.0.0.1:8000 \
  --no-browser
```

Check the listeners in another terminal:

```bash
ss -lntp | grep -E ':8000|:8790'
```

Both must listen on the server IP or `0.0.0.0` for direct network access.
`127.0.0.1` alone is accessible only on the Ubuntu machine.

### Firewall and network boundaries

`10.218.131.37` is a private IP. Clients need a route through the same network
or a VPN; it is not an address reachable from anywhere on the internet.

Inspect the firewall before changing it:

```bash
ufw status
```

If UFW is active, allow only the intended client's IP. Substitute its real IP:

```bash
CLIENT_IP=REPLACE_WITH_CLIENT_IP
ufw allow from "$CLIENT_IP" to any port 8000 proto tcp
ufw allow from "$CLIENT_IP" to any port 8790 proto tcp
```

Do not enable UFW blindly on a remote machine; preserve SSH access first.
Upstream network firewalls may also need administrator-approved rules.
Do not expose either service directly to the public internet or use
`COLI_ALLOW_INSECURE_BIND=1` to bypass authentication.

HTTP does not encrypt API keys or prompts. Prefer an SSH tunnel or an
appropriately secured VPN/TLS setup. For an SSH tunnel, run on the **client**:

```bash
ssh -N \
  -L 18790:127.0.0.1:8790 \
  -L 18000:127.0.0.1:8000 \
  root@10.218.131.37
```

Use a valid SSH login; do not embed its password in the command. Keep the tunnel
open. Client URLs then become `http://127.0.0.1:18790` for the UI and
`http://127.0.0.1:18000/v1` for the API. For tunnel-only access, the server
processes can bind to `127.0.0.1` instead and need no public firewall rules.

## 5. Connect the browser and verify models

For direct private-network access, open:

- UI: `http://10.218.131.37:8790/`
- Settings: `http://10.218.131.37:8790/#settings`

In Settings, scroll below **Model** to **Connection**:

| Field | Value |
| --- | --- |
| Engine address | `http://10.218.131.37:8790` (no `/v1`) |
| API key | The existing saved server key |

The UI proxies API requests to the backend configured in terminal B. Click
**Probe the server**, then check the model selector. In Italian the labels are
**Connessione**, **Indirizzo del motore**, **Chiave API**, and **Sonda il server**.
For the SSH tunnel, use `http://127.0.0.1:18790` as Engine address instead.

To verify the authenticated API from a **Bash client terminal**, enter the key
at a hidden prompt. The command avoids putting the key into curl's arguments:

```bash
read -rsp "Colibri API key: " COLI_CLIENT_KEY
printf '\n'
printf 'Authorization: Bearer %s\n' "$COLI_CLIENT_KEY" | \
  curl --fail-with-body --silent --show-error \
    --header @- http://10.218.131.37:8000/v1/models
unset COLI_CLIENT_KEY
```

Use `http://127.0.0.1:18000/v1/models` for the tunnel. Expect a JSON `data`
array containing the running model. Save its exact `id` for VS Code; do not
guess the model ID from its display name.

## 6. Configure VS Code

Use an extension that supports an OpenAI-compatible endpoint, such as Continue
or Cline. Their configuration screens and schemas may vary by extension version.
An arbitrary endpoint does not automatically appear in GitHub Copilot's model
picker.

| Setting | Direct network | SSH tunnel |
| --- | --- | --- |
| Provider | OpenAI-compatible | OpenAI-compatible |
| Base URL | `http://10.218.131.37:8000/v1` | `http://127.0.0.1:18000/v1` |
| API key | Saved Colibri key | Saved Colibri key |
| Model ID | Exact `/v1/models` ID | Exact `/v1/models` ID |

In Cline, choose its OpenAI-compatible provider and enter these fields. In
Continue, add an OpenAI provider with a custom API base and model ID using the
installed version's configuration UI. Keep credentials in private user settings
or the extension's supported secret storage, never committed workspace settings.

First test a short chat message. Coding-agent workflows also require working
tool-call support from both the model engine and the gateway. Colibri's Kimi
documentation currently lists tool declarations/calls as unsupported through
the shared gateway; plain chat support does not imply agent-tool support.

## 7. Download Kimi K3 UD-IQ1_S

Do not download the original 1.56 TB checkpoint or all quantizations. This guide
uses only [Unsloth's UD-IQ1_S files](https://huggingface.co/unsloth/Kimi-K3-GGUF/tree/main/UD-IQ1_S).

Check available disk space:

```bash
mkdir -p /root/colibri-models
df -h /root/colibri-models
```

If `hf --help` works, use the existing tool. Otherwise install it in an isolated
environment (not Ubuntu's system Python):

```bash
python3 -m venv /root/.venvs/hf-download
/root/.venvs/hf-download/bin/pip install huggingface_hub
```

Download all 14 parts of the selected quantization:

```bash
/root/.venvs/hf-download/bin/hf download unsloth/Kimi-K3-GGUF \
  --include "UD-IQ1_S/*.gguf" \
  --local-dir /root/colibri-models/kimi-k3-gguf
```

If using an existing installation, replace the executable above with `hf`.
Activating a virtual environment does not download the model. Wait for a
successful download completion before importing. Rerun the same download
command after interruption to resume.

Inspect the downloaded files:

```bash
find /root/colibri-models/kimi-k3-gguf/UD-IQ1_S \
  -maxdepth 1 -type f -name '*.gguf' -printf '%f\n' | sort
```

Expect parts `00001` through `00014`, each ending in `of-00014.gguf`. A file
count alone does not prove a completed download; the download tool must finish
successfully. Keep all parts together.

## 8. Import, build, and plan Kimi

The import writes a model directory containing configuration, tokenizer data,
and links to the GGUF weights. Link mode avoids another 594 GB copy.

```bash
cd /root/colibri

./c/coli import \
  /root/colibri-models/kimi-k3-gguf/UD-IQ1_S/Kimi-K3-UD-IQ1_S-00001-of-00014.gguf \
  --out /root/colibri-models/kimi-k3-iq1s \
  --mode link
```

**Stop if import fails.** Do not manually copy the original safetensors config
or index into a GGUF model directory. The importer creates the appropriate
metadata. Do not move or delete the linked GGUF files after import.

After successful import:

```bash
test -s /root/colibri-models/kimi-k3-iq1s/config.json
make -C c kimi_k3 ARCH=native
./c/coli plan --model /root/colibri-models/kimi-k3-iq1s
```

Proceed only after the build and resource plan succeed. Check the plan against
the RAM available on your machine. A supported download format does not
guarantee that every memory/context configuration fits.

## 9. Switch the API from Qwen to Kimi

Stop terminal A's Qwen process with **Ctrl+C**. Keep terminal B's UI running;
its backend address remains unchanged. Start Kimi in terminal A:

```bash
cd /root/colibri
export COLI_API_KEY="$(cat /root/.config/colibri/api-key)"

./c/coli serve \
  --model /root/colibri-models/kimi-k3-iq1s \
  --host 0.0.0.0 \
  --allowed-host 10.218.131.37 \
  --port 8000 \
  --ctx 4096 \
  --auto-tier
```

The 4096-token context is an initial conservative setting, not a promise of
available memory. Allow time for loading and watch the terminal for errors.
Once ready, repeat the authenticated `/v1/models` check and browser probe.
Update VS Code to the new model ID and send a short test message.

These foreground commands do not configure automatic restart after logout or
reboot. Load the saved key and rerun them when restarting the service.

To return to Qwen, stop Kimi and repeat section 4's Qwen start command. Neither
switch deletes downloaded models. Avoid running both engines simultaneously
on a memory-constrained machine.

## 10. Rotate the API key intentionally

Stop both server processes. Replace the saved key atomically:

```bash
(
  set -e
  umask 077
  key_file=/root/.config/colibri/api-key
  temporary=$(mktemp /root/.config/colibri/api-key.XXXXXX)
  trap 'rm -f "$temporary"' EXIT
  openssl rand -hex 32 > "$temporary"
  chmod 600 "$temporary"
  mv "$temporary" "$key_file"
)
```

Restart both processes after loading the new key. Update the browser and all
VS Code clients. The old key no longer authenticates to the restarted API.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `apt` cannot locate `coli`, or `coli: command not found` | Run `./c/coli` from `/root/colibri`; do not install an unrelated apt package. |
| Syntax error near `(` | Paste separate commands separately; preserve shell quoting and line-continuation backslashes. |
| Refuses a public bind without `COLI_API_KEY` | Load the saved, nonempty key in the shell starting the API. Do not use the insecure override. |
| `Invalid or missing API key` / HTTP 401 | Enter the same key used by the running API in the client. Generating another key does not update an already-running server. |
| Host header rejected / HTTP 403 | Restart the API with `--allowed-host 10.218.131.37`, or the actual host used by clients. |
| UI has no field called Base URL | Find **Connection -> Engine address**, below **Model**. |
| No models shown | Wait for engine readiness, check Engine address and API key, probe the server, then test authenticated `/v1/models`. |
| Download directory does not exist | Run the `hf download` command. Creating/activating a virtual environment is not a download. |
| Cannot read `config.json` / model directory not found | Complete the GGUF download and successfully run `coli import` before `plan` or `serve`. |
| Unsupported architecture or GGML type | Check the checkout revision and upstream support. UD-IQ1_S is documented; UD-TQ1_0 and UD-Q1_0 are documented as unsupported types. |
| Address already in use | Inspect `ss -lntp`; stop only the known existing Colibri process. Do not kill unrelated processes. |
| Connection refused or timeout | Check listeners, process readiness, routing/VPN, and host/network firewall rules. |
| Kimi answers very slowly | Expect heavy disk streaming on this hardware. Do not apply Qwen speed estimates to Kimi. |
| Chat works but coding-agent tools fail | Check gateway tool support; Kimi's shared-gateway limitations may prevent agent workflows. |

## References and validation status

- [Colibri README](https://github.com/aswanth523/colibri/blob/main/README.md)
- [GGUF import and Kimi support](https://github.com/aswanth523/colibri/blob/main/docs/gguf.md)
- [Kimi engine and limitations](https://github.com/aswanth523/colibri/blob/main/docs/kimi_k3.md)
- [Unsloth Kimi K3 UD-IQ1_S download](https://huggingface.co/unsloth/Kimi-K3-GGUF/tree/main/UD-IQ1_S)

Instructions were checked against the public Colibri source and model listing
on 2026-11-28. The complete Kimi download and end-to-end server run have not been
validated on the example Ubuntu machine. Use the verification steps above
before treating an installation as complete.
