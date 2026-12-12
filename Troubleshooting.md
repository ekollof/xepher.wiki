# Troubleshooting

## First steps

Before reporting a bug, check the WeeChat core log and the plugin's own log:

```
/debug dump           # write full WeeChat state to ~/.local/share/weechat/weechat.log
/set xmpp.look.debug_level 2   # increase verbosity
/save
```

Reconnect your account; verbose output will now appear in the plugin buffer.
Reset with `/set xmpp.look.debug_level 0` when done.

---

## Log files

| File | Contents |
|------|----------|
| `~/.local/share/weechat/logs/xmpp.account.<name>.weechatlog` | Per-account plugin log |
| `~/.local/share/weechat/xmpp/raw_xml_<name>.log` | Raw XMPP XML stream |
| `~/.local/share/weechat/weechat.log` | WeeChat core log |

Read the last 200 lines of the account log:

```sh
tail -200 ~/.local/share/weechat/logs/xmpp.account.myaccount.weechatlog
```

Search for OMEMO-related events:

```sh
grep -i "omemo\|bundle\|devicelist" \
    ~/.local/share/weechat/logs/xmpp.account.myaccount.weechatlog
```

---

## Correlating OMEMO events with raw XML

For OMEMO key-transport or session-bootstrap issues, use the correlation helper:

```sh
tools/correlate_omemo_xml.sh --account <name>
```

This cross-references WeeChat log events with timestamps from the raw XML log
so you can see exactly which stanzas triggered which log lines.

---

## Common problems

### Plugin fails to load

**Symptom:** `/plugin load xmpp.so` shows an error or the plugin is not listed.

**Checks:**
1. Verify the build succeeded: `make` should print no errors.
2. Check that `xmpp.so` ended up in `~/.local/share/weechat/plugins/`.
3. Confirm WeeChat can find it: the path must match what WeeChat scans —
   check with `/set weechat.plugin.path`.
4. Ensure all runtime libraries are installed (`ldd xmpp.so` should show no
   missing libraries).

---

### Cannot connect to XMPP server

**Symptom:** `/account connect` hangs or immediately disconnects.

**Checks:**
1. Verify DNS resolves for your server and that port 5222 (or 5223 for TLS) is
   reachable.
2. Check credentials: JID and password are correct.
3. Look in the raw XML log for `<failure>` stanzas or TLS errors.
4. Some servers require explicit TLS; try both `user@domain` and
   `user@domain/resource`.

---

### MUC nick shows as full JID

**Symptom:** Messages in a MUC room display `room@conf.server/nick` instead
of just `nick`.

This is a known issue that was fixed in commit `253f987`. Make sure you are
running an up-to-date build:

```sh
git pull && make clean && make && make install
```

Then `make install` and `/plugin reload xmpp` (or restart WeeChat).

---

### Join fails with "Nickname Conflict"

**Symptom:** `/join` is refused with `Nickname Conflict` (XEP-0045 §7.2.8)
because an occupant with your nick is already in the room — usually your
own previous session lingering after a dropped connection or plugin
reload, occasionally a weeks-old "ghost" occupant the server never timed
out, or another of your clients still joined under that nick.

- Xepher automatically retries once as `<nick>_` (reusing any join
  password) and switches back to your original nick once it is free. A
  refused `/nick` is never rewritten.
- Immediate workaround: join under a different nick:
  `/join room@conference.example.org/yournick_`
- If the ghost persists for days it is stuck server-side: a room
  moderator/owner can kick the ghost occupant to free the nick (check
  the occupant list after joining under the suffixed nick to confirm).
- Also check that no other device (phone, second machine, bouncer) is
  joined under that nick.

If it still fails, capture the raw XML (`/set xmpp.look.raw_xml_log on`)
around the join and include it in a bug report.

---

### PM buffer reappears after `/close`

**Symptom:** A direct-message buffer you closed with `/close` comes back
automatically on the next connect or when the contact sends a message.

**Cause:** An old MAM cache entry or a presence handler auto-creating the
buffer.

**Fix:** This was resolved in earlier commits. Ensure you are on a recent
build. If the problem persists, clear the LMDB cache for the account:

```sh
rm -rf ~/.local/share/weechat/xmpp/<account>.db
```

Then restart WeeChat. A fresh MAM sync will rebuild the cache without the
stale sentinel.

---

### Typing indicator shows full JID instead of nick

**Symptom:** The typing bar shows `room@conference.server/nick` instead of
`nick`.

This was fixed alongside the MUC nick display bug. Update to the latest build
and restart WeeChat.

---

### OMEMO: pre-key exhaustion after signed pre-key rotation

**Symptom:** After some time, new sessions fail with "no pre-key" errors or
the bundle appears to contain the same pre-keys as before.

**Cause (fixed):** A previous bug caused `ensure_prekeys` to regenerate all
100 pre-keys starting from ID=1 after each signed pre-key rotation, silently
reusing IDs that remote devices had already consumed. This caused session
establishment failures and silent decryption errors for devices that tried to
use a "fresh" pre-key that had already been used to build an earlier session.

**Fix:** Pre-key ID continuity is now enforced — the maximum allocated pre-key
ID is persisted in LMDB and new batches always start from `max_id + 1`, matching
Signal protocol requirements. If you experienced this issue, run:

```
/omemo republish
/omemo reset-keys     # WARNING: clears all sessions; only if sessions are broken
```

---

### OMEMO: self-message or carbon-copy not decrypting

**Symptom:** Messages you send do not appear in plaintext on your other devices,
or a message sent to yourself shows as encrypted.

**Cause (fixed):** A guard condition previously skipped encrypting for your own
device when the sender and recipient JID were the same (self-message), and also
skipped including the sender's current device in multi-device sends. This meant
carbon copies received on other own devices could not be decrypted.

**Fix:** The own-device block is now always included in every encrypted message,
matching Profanity's reference implementation. No user action required; the fix
is active after rebuilding.

---

### OMEMO: `no key for our device <id>`

**Symptom:** Received OMEMO messages fail to decrypt; logs mention
`no key for our device` with your device ID.

**Cause:** The sender's client did not include a `<key rid='…'>` entry for your
device inside the `<keys jid='your@jid'>` wrapper in their encrypted stanza.
This is usually on the sender side (stale devicelist, missing your device after
you joined, or a client bug). It is distinct from session-bootstrap failures on
your machine.

**Checks:**
1. Run `/omemo status` and `/omemo check` — confirm your bundle is published.
2. Enable raw XML logging and inspect the incoming `<encrypted>` stanza for a
   `<keys jid='your@jid'>` block containing your `rid`.
3. Ask the sender to refresh their view of your devices (or send from another
   client). On your side:

```
/omemo republish          # republish your bundle nodes
/omemo kex <jid>          # force key transport to a contact (PM) or occupant
```

If the problem continues in PM only, reset and renegotiate:

```
/omemo reset-keys         # WARNING: clears all sessions
/omemo                    # re-enable OMEMO
```

---

### OMEMO: MUC encryption (experimental)

**Symptom:** OMEMO works in PM but fails in a group room — pending forever,
garbled session logs, or undecryptable messages.

**Checks:**
1. Room must be **non-anonymous** — `/modes` should show `N`. OMEMO is refused
   in semi-anonymous or fully anonymous rooms.
2. Wait for `🔒OMEMO (pending)` to clear (occupant bundle prefetch) before
   sending; or run `/omemo fetch <occupant-jid>` for stuck contacts.
3. Disable unwanted feed buffers: `/set xmpp.look.feeds off` (legacy OMEMO PEP
   nodes are filtered, but this silences all microblog buffers).
4. Garbled `No session for:` log lines with nonsense JIDs were a libsignal
   logging bug during MUC decrypt recovery (fixed in `6aa24fd`) — upgrade,
   `make install`, then `/plugin reload xmpp` (or restart WeeChat).

See [Usage → Encryption](Usage#encryption), `docs/planning-muc-omemo.md`, and
[GitHub issue #6](https://github.com/ekollof/xepher/issues/6).

---

### Server capability / connect issues

**Symptom:** Missing MAM, bookmarks, or unexpected connect behaviour.

After connect, the plugin auto-prints a `/disco summary` to the account buffer
and account log (`xmpp.account.<name>.weechatlog`). Re-run manually:

```
/disco summary
/disco summary refresh
```

Include this output when reporting server-specific bugs.

The summary also reports XEP-0398 PEP↔vCard avatar conversion
(`urn:xmpp:pep-vcard-conversion:0`, advertised on the account). On
Prosody this needs Prosody ≥ 0.11 with `mod_vcard_legacy` enabled
(`"vcard_legacy"` in `modules_enabled`, replacing `mod_vcard`); with
it, avatars published by any client stay in sync across PEP, vCard
and MUC occupant presences.

---

### OMEMO: messages not decrypting

**Symptom:** Received messages show as encrypted (no plaintext body).

1. Check that OMEMO is enabled: the status bar item should show `OMEMO`.
2. Run `/omemo status` to confirm your device ID and that your bundle is
   published.
3. Use the OMEMO correlation helper to see which key-transport stanzas were
   received:
   ```sh
   tools/correlate_omemo_xml.sh --account <name>
   ```
4. Try `/omemo fetch <jid>` to force a fresh devicelist and bundle fetch.

---

### CMake rejects the WeeChat version

Xepher requires WeeChat **4.3 or newer**, including its development headers.
Check which development package CMake sees:

```sh
pkg-config --modversion weechat
```

Upgrade WeeChat and the matching development package, then run `make` again.
If multiple installations exist, check `PKG_CONFIG_PATH` for an older
`weechat.pc`. Support for versions below 4.3 has been dropped.

---

### `make` fails with missing headers

Run `make install-deps` to install system packages, or install the libraries
listed in [Installation](Installation) manually.

---

### Plugin reload / reinstall

`/plugin reload xmpp` is supported. It disconnects accounts, closes XMPP
buffers, and re-inits from config — reconnect afterward.

```sh
make && make install   # atomic install (temp+rename); safe while WeeChat runs
# in WeeChat:
/plugin reload xmpp
```

If WeeChat **SIGBUS**es after you replaced `xmpp.so`, you likely overwrote the
plugin with a plain `cp` while it was still mapped. Use `make install` (or any
atomic rename install), then reload — do not truncate the live file in place.

---

## Enabling raw XML logging

Raw XML logging is **off by default**. Enable it inside WeeChat:

```
/set xmpp.look.raw_xml_log on
```

Log files are written to `~/.local/share/weechat/xmpp/raw_xml_<account>.log`.

To watch it live while WeeChat is running:

```sh
tail -f ~/.local/share/weechat/xmpp/raw_xml_myaccount.log
```

---

## Reporting a bug

Please open an issue at
[github.com/ekollof/xepher/issues](https://github.com/ekollof/xepher/issues)
and include:

- WeeChat version (`/version`)
- Plugin version (shown by `/xmpp`)
- Distribution and compiler version (`g++ --version`)
- Relevant lines from the account log and/or raw XML log
- Steps to reproduce
