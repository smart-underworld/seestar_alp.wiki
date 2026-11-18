# Authentication & the Interoperability PEM

Starting with Seestar firmware **7.18+** (app version 3.1.1), the telescope no longer answers local
API commands from a non‑localhost client until that client has completed a
challenge‑response **authentication handshake**. If you point `seestar_alp` at a
recent‑firmware scope and do nothing else, the scope will *stream events* but
will **silently ignore every command you send** — gotos, settings changes,
start‑stacking, everything. This page explains why, and the two supported ways
to get authenticated.

> **TL;DR** — On firmware 7.18+ you must authenticate. Either
> **(a)** extract an **interoperability PEM** key and set `interop_pem` in your
> `config.toml`, or **(b)** run [seestar-proxy](https://github.com/smart-underworld/seestar-proxy)
> and connect through the official Seestar phone app. If commands "do nothing"
> and you only see telemetry updating, this is almost certainly why.

> ⚠️ **Before you use the interoperability PEM:** whether the interoperability
> rationale and its legality apply to you depends on the laws of your region, and
> **it is up to you to determine whether they apply in your jurisdiction.** The
> § 1201(f) interoperability exemption described here is a U.S. provision; laws on
> reverse engineering, circumvention, and interoperability differ significantly
> elsewhere. You are solely responsible for ensuring your use of this feature
> complies with the laws where you are. See
> [Interoperability & legal notice](#interoperability--legal-notice) below.

---

## Background: why authentication is required

ZWO added a per‑connection authentication gate to the scope's local JSON‑RPC
API (TCP port 4700) in firmware 7.18. Any connection that does **not** originate
from `127.0.0.1` on the device itself must prove it holds a trusted signing key
before the firmware will process commands. Unauthenticated connections are not
rejected outright — the firmware keeps the socket open and keeps pushing the
async event stream — it just drops every synchronous command on the floor. That
makes the failure mode confusing: the UI looks "connected" and telemetry keeps
updating, but nothing you do takes effect.

This behavior was first partially supported in **v3.2.2** (interop‑PEM client
authentication for firmware 7.18+, [#735](https://github.com/smart-underworld/seestar_alp/pull/735))
and substantially hardened in **v3.3.0** (robustness, self‑healing retries,
firmware 9.75 / app 3.4.0 support).

---

## Interoperability & legal notice

> **Interoperability Notice.** The PEM key is used for **interoperability
> purposes under 17 U.S.C. § 1201(f)** (the DMCA interoperability exemption),
> enabling independent programs to interoperate with your Seestar device via the
> challenge‑response authentication required by firmware 7.18+. **The legality of
> key extraction and use varies by jurisdiction.** The § 1201(f) exemption
> applies within the United States; laws governing reverse engineering,
> circumvention, and interoperability differ significantly across countries and
> regions. **You are solely responsible for ensuring that your use of this
> feature complies with the laws of your region.**

This is the same notice carried in
[`device/config.toml.example`](https://github.com/smart-underworld/seestar_alp/blob/main/device/config.toml.example)
and in the [seestar-tool](https://github.com/bguthro/seestar-tool) README. The
key is *your own device's* key, extracted to let independently‑created software
talk to hardware you own.

`seestar_alp` is an independent, unofficial project. It is **not affiliated
with, endorsed by, or supported by ZWO Co., Ltd.** "Seestar" is a trademark of
ZWO Co., Ltd., used here descriptively.

---

## Two ways to authenticate

You only need **one** of these.

### Option A — `interop_pem` (recommended for headless / always‑on setups)

Give `seestar_alp` a copy of the RSA client key as a `.pem` file and it will
perform the handshake itself on every connection — no phone, no app, no extra
process. Best for Raspberry Pi / server / Docker deployments that run
unattended.

1. **Obtain the PEM key** (see [Extracting the PEM](#extracting-the-pem) below).
2. **Point `config.toml` at it:**

   ```toml
   [seestar_initialization]
   # Path to the PEM key. Windows paths contain backslashes, so use SINGLE
   # quotes (a TOML literal string) to avoid "\U"/"\s" escape errors that
   # crash startup.
   interop_pem = '/etc/seestar/seestar_client_key.pem'
   # e.g. on Windows:  interop_pem = 'C:\Users\you\seestar_client_key.pem'
   ```

3. **Restart `seestar_alp`.** On connect it loads the key, signs the firmware's
   challenge, and verifies. On success the log shows `Authentication successful`.

You can also set the path from the web UI (**Settings** → the
*"Path to PEM key for Seestar firmware 7.18+ authentication"* field), which
writes the same `interop_pem` value.

> **Windows path gotcha:** always wrap the path in **single quotes**. A
> double‑quoted TOML string treats backslashes as escape sequences, so
> `"C:\Users\..."` fails to parse (`\U`, `\s`, …) and crashes startup.

### Option B — seestar-proxy + the Seestar app

If you'd rather not handle the key yourself, run
[seestar-proxy](https://github.com/smart-underworld/seestar-proxy) and connect to
your scope through the **official Seestar phone app** once. The app performs the
authentication, and the proxy multiplexes the now‑authenticated connection so
`seestar_alp` (and other clients) can share it.

seestar-proxy is a small TCP proxy/multiplexer that handles JSON‑RPC routing
(port 4700), fans out the binary imaging frame stream (port 4800), bridges UDP
discovery (port 4720), and offers a web dashboard. Optional integration with the
proxy was added to the Raspberry Pi setup/update scripts in **v3.2.2**
([#734](https://github.com/smart-underworld/seestar_alp/pull/734)).

Leave `interop_pem` empty when using this option.

---

## Extracting the PEM

The RSA client key is embedded in ZWO's official Seestar Android app. The
unaffiliated [**seestar-tool**](https://github.com/bguthro/seestar-tool) project
has an **Extract PEM** feature that pulls it out of a Seestar APK/XAPK:

1. Download seestar-tool from its
   [Releases](https://github.com/bguthro/seestar-tool/releases) page
   (macOS, Linux, Windows builds available), or build from source with Rust.
2. Open the **Extract PEM** tab, pick a Seestar `.apk`/`.xapk`, and click
   **Extract PEM Key**.
3. Save the result as a `.pem` file and point `interop_pem` at it.

seestar-tool's **Diagnostics** tab also extracts the key automatically in the
background so it can run authenticated `get_device_state` / `pi_get_info` calls —
a good way to confirm a key works against your scope before wiring it into
`seestar_alp`.

> The same interoperability/§ 1201(f) notice above applies to PEM extraction.

---

## How the handshake works (under the hood)

For the curious or for anyone debugging. `seestar_alp` performs the sequence the
firmware expects (`device/seestar_device.py`):

1. **`get_verify_str`** → the firmware returns a random **challenge string**.
2. **`verify_client`** → the client signs the challenge with its RSA private key
   using **SHA1withRSA / PKCS#1 v1.5**, base64‑encodes the signature, and sends
   `{"sign": "<base64 sig>", "data": "<challenge>"}`. The firmware derives the
   expected public key from its embedded private key and verifies the signature.
3. **`pi_is_verified`** → sanity check confirming the socket is now in the
   verified state.

Signing requires the Python **`cryptography`** package (already in
`requirements.txt`); if it is missing, authentication is disabled with an error
in the log.

### Firmware 9.75 / app 3.4.0

Newer firmware (9.75, shipped with app 3.4.0) replies to `verify_client` with a
`result` of `{"key_envelope": {...}}` — the wrapped session key for its
encrypted‑RPC layer — and signals success via `code == 0` instead of
`result == 0`. `seestar_alp` accepts this envelope form as success
([#781](https://github.com/smart-underworld/seestar_alp/pull/781)). On 9.75+,
`pi_is_verified` may read `false` for an otherwise‑verified connection (it
reflects the unit's own hardware/licence check), so the client does not
second‑guess a successful `verify_client`.

### Self‑healing behavior

Authentication is **opt‑in** (only attempted when `interop_pem` is set) and
**non‑fatal**:

- A fresh connection authenticates **inline**, before the first
  `get_device_state`, so it's ready immediately in the common case.
- If the scope is **busy** (e.g. mid‑imaging it can stall `get_verify_str` for
  several seconds), the socket is **kept open** rather than dropped — the event
  stream keeps flowing — and the heartbeat loop **retries auth in the
  background**, throttled to roughly once every 10 s, until it lands
  ([#754](https://github.com/smart-underworld/seestar_alp/pull/754),
  [#755](https://github.com/smart-underworld/seestar_alp/pull/755)).

This avoids a connect → auth‑fail → disconnect loop that would otherwise kill
live telemetry.

---

## Symptoms & troubleshooting

### "Everything connects but no command does anything"

Classic unauthenticated‑firmware‑7.18+ symptom: telemetry updates, but gotos /
settings / stacking silently fail. `seestar_alp` detects the pattern — a
connection that has **never once received a synchronous reply** while events
keep streaming — and logs an explicit error instead of timing out silently
([#768](https://github.com/smart-underworld/seestar_alp/pull/768),
[#759](https://github.com/smart-underworld/seestar_alp/issues/759)):

- **If `interop_pem` *is* configured:** authentication is likely failing (wrong
  key, or the firmware rejected `verify_client`). Check the `interop_pem`
  path/contents, or fall back to seestar-proxy + the app.
- **If `interop_pem` is *not* configured:** set `interop_pem` in `config.toml`,
  or authenticate via seestar-proxy and the Seestar app, to restore control.

### The web‑UI warning banner

When a device needs authentication, the web UI shows a dismissible banner:

> **Authentication required:** Firmware 7.32+ requires authentication, but this
> device is not authenticated — most commands will fail. Authenticate by running
> seestar-proxy and connecting via the Seestar app, or set `interop_pem` in your
> `config.toml`. This warning will reappear every 15 seconds until authentication
> succeeds.

The banner reliably shows and dismisses, and no longer pops up spuriously
mid‑session during imaging
([#744](https://github.com/smart-underworld/seestar_alp/pull/744),
[#745](https://github.com/smart-underworld/seestar_alp/pull/745)).

### Reading the logs

| Log line | Meaning |
|---|---|
| `Loaded interop PEM key from <path>` | Key file found and read. |
| `Interop PEM key not found at <path>` | Wrong/missing path — fix `interop_pem`. |
| `Authentication successful` | Handshake completed; commands will work. |
| `verify_client failed: …` | Firmware rejected the signature — usually a wrong key. |
| `Authentication failed after connect; staying connected, will retry from heartbeat` | Scope likely busy; retrying in the background (self‑healing). |

Raise `log_level` to `DEBUG` in the `[logging]` section to see the individual
`get_verify_str` / `verify_client` / `pi_is_verified` steps.

---

## Firmware version reference

Authentication applies to firmware **7.18 and newer** (the web‑UI banner cites
**7.32+**). Approximate app‑version ↔ firmware mapping (from
[seestar-tool](https://github.com/bguthro/seestar-tool)):

| App version | Firmware (`version_string`) | Notes |
|---|---|---|
| 3.4.0 | 9.75 | `verify_client` returns `key_envelope` (encrypted‑RPC layer) |
| 3.1.2 | 7.32 | Banner cites this as the auth threshold |
| 3.1.1 | 7.18 | First firmware to require the challenge‑response handshake |
| 3.1.0 | 7.06 | Pre‑auth |
| 3.0.x | 6.45–6.70 | Pre‑auth |

Older (pre‑7.18) firmware needs no key — leave `interop_pem` empty.

---

## Emulator note

The in‑repo QEMU firmware emulator (`emulator/`) can exercise the full firmware
7.18+ handshake, but it always reports **unverified**: its license signature
check can only pass with a real device's captured signing key, which is not
shipped in the repo. Mark an emulator target with `is_emulator = true` in its
`[[seestars]]` block to suppress the firmware‑auth warning banner for it:

```toml
[[seestars]]
name = "Seestar Emulator"
ip_address = "127.0.0.1"
device_num = 1
is_emulator = true
```

---

## See also

- [`device/config.toml.example`](https://github.com/smart-underworld/seestar_alp/blob/main/device/config.toml.example) — the `interop_pem` setting and its inline interoperability notice
- [seestar-tool](https://github.com/bguthro/seestar-tool) — Extract PEM, firmware update, diagnostics
- [seestar-proxy](https://github.com/smart-underworld/seestar-proxy) — TCP proxy/multiplexer (Option B)
- Release notes: [v3.3.0](https://github.com/smart-underworld/seestar_alp/releases/tag/v3.3.0) · [v3.2.2](https://github.com/smart-underworld/seestar_alp/releases/tag/v3.2.2)
