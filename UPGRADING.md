# Upgrading a running skillbot deployment

## Node.js 26 and dotenv 18

This release requires **Node.js 26** (the current LTS, "Lithium"; Node 24 is
now in maintenance) and upgrades dotenv from 17 to 18. There is no state to
migrate and no `.env` change; the bot connects, identifies and answers exactly
as before.

Coming from a release older than the irc-framework/SASL one? Read
[Earlier release](#earlier-release-irc-framework-sasl-and-nodejs-24) first
(skip its Node 24 install), then follow these steps.

1. Install Node 26:

   ```bash
   nvm install 26
   nvm use 26
   nvm alias default 26   # so new shells, cron and services get 26 too
   node --version         # expect v26.x
   ```

   Or from NodeSource on Debian/Ubuntu:

   ```bash
   curl -fsSL https://deb.nodesource.com/setup_26.x | sudo -E bash -
   sudo apt-get install -y nodejs
   ```

   If the bot runs under systemd with an absolute path to the old Node binary,
   update `ExecStart` to the new one (`which node`) and `systemctl daemon-reload`.

2. Pull, reinstall and test (on Node 26):

   ```bash
   cd /path/to/skillbot
   git rev-parse HEAD   # note this, for rolling back
   git pull
   rm -rf node_modules
   npm ci
   npm test
   ```

3. Check the service environment for `DOTENV_*` variables. dotenv 18 reads
   `DOTENV_PATH`, `DOTENV_OVERRIDE`, `DOTENV_ENCODING`, `DOTENV_FAST` and
   `DOTENV_DEBUG` (and their `DOTENV_CONFIG_*` forms) from the environment as
   defaults. The bot sets none of these; if your systemd unit or shell profile
   does, they now apply. `DOTENV_DEBUG` in particular makes dotenv log on every
   start even though the bot asks it to be quiet.

4. Under PM2 only, move PM2 itself onto Node 26 first. The daemon keeps the
   Node it was started with, and its boot unit hardcodes that Node's path.
   From a shell on Node 26:

   ```bash
   npm install -g pm2   # with nvm, global packages are per Node version
   pm2 update           # respawn the daemon on Node 26
   pm2 unstartup        # then run the command it prints
   pm2 startup          # then run the command it prints
   pm2 save
   ```

5. Restart and watch:

   ```bash
   sudo systemctl restart skillbot    # or: pm2 restart skillbot
   journalctl -u skillbot -f          # or: pm2 logs skillbot
   ```

   Under PM2, check that `pm2 show skillbot` reports node.js version 26.x.

   A healthy start: the bot connects, authenticates with SASL and joins every
   channel straight away.

### Rolling back

Node 26 can stay installed: the previous release requires Node 24 or newer.

```bash
cd /path/to/skillbot
git reset --hard <commit noted in step 2>
rm -rf node_modules
npm ci
sudo systemctl restart skillbot    # or: pm2 restart skillbot
```

`git reset --hard` keeps the checkout on its branch, so the next upgrade's
`git pull` still works.

## Earlier release: irc-framework, SASL and Node.js 24

That release swapped the IRC client library and required **Node.js 24**. There is
no database and no state to migrate — the upgrade is a reinstall and a restart.

### 0. Authentication moved to SASL

The bot now identifies with **SASL** during connection registration instead of
messaging NickServ after connecting.

Nothing new to configure — the same `IDENTIFY` secret is reused as the SASL
password. It is now required at startup: the bot exits immediately with
`IDENTIFY is not set` rather than silently running unidentified.

Why: the old flow sent `IDENTIFY` and then joined on a fixed 10-second timer,
with `#theskillwithin` joined immediately. A timer is a guess, not a
confirmation — whenever services lagged, joins went out before identification
completed and `+r` channels rejected them silently, leaving the bot in fewer
channels with nothing in the logs. SASL completes before registration
finishes, so joining while unidentified is no longer possible.

If authentication fails the bot now disconnects and logs
`SASL authentication failed (<reason>)` rather than carrying on unidentified.
Check that first if it starts looping on reconnect after this upgrade.

### 1. Node.js 24

`node-fetch` is gone; the bot uses the built-in `fetch`. Node 24 was the LTS at
the time. Current releases need Node 26 instead: follow the steps at the top of
this file.

With nvm:

```bash
nvm install 24
nvm use 24
node --version   # expect v24.x
```

Or from NodeSource on Debian/Ubuntu:

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

If the bot runs under systemd with an absolute path to the old Node binary,
update `ExecStart` to the new one (`which node`) and `systemctl daemon-reload`.

### 2. Pull and reinstall

```bash
cd /path/to/skillbot
git pull
rm -rf node_modules
npm ci
npm test
```

`npm test` runs entirely offline — it stubs the IRC client and never connects to
a server — so it is safe to run on the box before restarting.

### 3. Environment

`.env` is unchanged. Both variables are still required:

```
IDENTIFY=your-nickserv-password
YOUTUBE=your-youtube-data-api-key
```

Nothing else needs to change. The bot joins the same channels and answers the
same commands as before.

### 4. Restart and watch

```bash
sudo systemctl restart skillbot    # or: pm2 restart skillbot
journalctl -u skillbot -f          # or: pm2 logs skillbot
```

What a healthy start looks like: the bot connects, authenticates with SASL
during registration, and joins every channel straight away.

Things it will now log that it never used to:

- `Nick skillbot is in use, trying skillbot_` — the old nick is still lingering
  on the server, usually because the process was killed rather than quit. The
  bot renames itself and carries on instead of hanging silently. It keeps the
  suffixed nick until the next restart.
- `IRC socket closed, reconnecting` — a normal blip; it reconnects with
  exponential backoff and retries indefinitely.
- `IRC connection closed for good` — it has stopped trying. This should not
  happen; if it does, restart the service.
- `YouTube lookup failed: ...` / `YouTube API error: 403` — a failed title
  lookup. Previously this crashed the whole process; now it is just a log line.
  A 403 usually means the API key is expired or over quota.

### Rolling back

```bash
git checkout <previous-commit>
rm -rf node_modules
npm ci
```

The release before irc-framework runs on Node 18+ and needs no other changes,
so a rollback does not require downgrading Node.
