# AfterNET ircd deployment

This repository holds the standard way to run an AfterNET IRC server: the [nefarious2](https://github.com/evilnet/nefarious2) IRCv3 branch in Docker, managed from AfterNET's console at `komodo.afternet.org`.

| File | What it is |
| --- | --- |
| `compose.yaml` | The ircd. The same file for every server. |
| `.env.example` | The settings that differ per server. |
| `ircd.conf.example` | The starting configuration file for a server. |
| `agent/` | The console's agent, which runs on each server. |

Nothing in this repository is secret. Link passwords, operator passwords and TLS keys never go in here.

## How the pieces fit

- **The ircd** is one container, `nefarious`, from the image `ghcr.io/evilnet/nefarious2`.
- **Its files** live in one directory on the server, `/srv/ircd` unless you choose another: `ircd.conf`, the TLS key, the databases and the logs.
- **The network's shared configuration** (links, network-wide settings, your server's certificate) comes from a private git repository. The ircd pulls it by itself every few minutes, using a deploy key that stays on your server.
- **The console** shows the server's state and logs, and can restart or upgrade the ircd. A small agent on your server connects out to it.

## What the console can do on your server

The agent holds the Docker socket. Whoever administers AfterNET's console can therefore do anything on your server that Docker can do, and that amounts to root. You accept that when you connect. The agent is configured with console terminals turned off, which removes the ordinary way in but does not change that fact.

The server stays yours. To cut the console off, run `docker compose down` in `agent/`. The ircd keeps running.

## Onboarding a new server

For the person who runs the server. You need an accepted link application first.

### What you get from a network admin

- your server's name (`<name>.afternet.org`) and its numeric;
- your server's name in the console;
- the key for the file upload service (step 4).

### What you send back

Neither of these is secret. Send them over IRC or email.

- the agent's public key (step 2);
- the ircd's deploy key (step 6).

### 1. Prepare the machine

- An x86_64 Linux server with at least 512 MB of RAM and 3 GB of free disk.
- [Docker Engine](https://docs.docker.com/engine/install/) with the Compose plugin.
- A synchronised clock. Other servers refuse a link from a server whose clock is off.
- Inbound TCP ports open in your firewall and at your hosting provider: 6667, 6697, 7000 and 9998 for clients, and 4497 for the network link.
- Outbound access to `komodo.afternet.org` and `ghcr.io` on port 443, and to `gitlab.com` on port 22.

### 2. Connect the console agent

```bash
git clone https://github.com/Afternet-IRC-Network/ircd-deploy.git
cd ircd-deploy/agent
cp periphery.env.example periphery.env
```

Edit `periphery.env` and set `PERIPHERY_CONNECT_AS` to your server's name in the console. Then:

```bash
sudo docker compose up -d
sudo docker compose logs periphery | grep "Public Key"
```

Send the key on that line to the network admin. Until they add it, the agent's log says it cannot connect; that is expected. Once they have, the log shows `Logged in to Komodo Core`.

The file already contains the console's own public key, so your agent will talk to AfterNET's console and no other.

### 3. Create the ircd's directory

```bash
sudo mkdir -p /srv/ircd/{tls,gitsync,logs} /srv/ircd/data/{history,metadata,webpush}
sudo chown -R 1234:1234 /srv/ircd/tls /srv/ircd/gitsync /srv/ircd/logs /srv/ircd/data
```

The ircd runs as user id 1234 inside its container, which is why those directories belong to that id.

### 4. Put `ircd.conf` in place

From the `ircd-deploy` directory, copy the starting file and put your server's short name into it. For `example.afternet.org` the short name is `example`:

```bash
sudo cp ircd.conf.example /srv/ircd/ircd.conf
sudo sed -i 's/CHANGEME/example/g' /srv/ircd/ircd.conf
sudo chmod 644 /srv/ircd/ircd.conf
```

Then edit `/srv/ircd/ircd.conf`:

- **Operators:** add an `Operator` block for yourself. The file shows the block and the command that makes the password hash.
- **File uploads:** put the key from the network admin into the `Authtoken "FILEHOST"` block and remove the `#` in front of its lines.

Leave the rest as it is. Those settings are network policy and must match the other servers. If you ever send the file to someone, take the passwords and the key out first.

### 5. Put the TLS key in place

Your server's certificate is issued by AfterNET and reaches your server through the shared configuration. The ircd installs it as `/srv/ircd/tls/fullchain.pem` and keeps it current.

The matching private key goes at `/srv/ircd/tls/privkey.pem`, owned by 1234 and mode 600. The network admin arranges it with you when the certificate is issued:

```bash
sudo chown 1234:1234 /srv/ircd/tls/privkey.pem
sudo chmod 600 /srv/ircd/tls/privkey.pem
```

### 6. Start the ircd and send its deploy key

The network admin creates your ircd in the console and deploys it, or gives you the rights to. To start it by hand instead, from the `ircd-deploy` directory:

```bash
cp .env.example .env      # then fill in .env
sudo docker compose up -d
```

On its first start the ircd creates a deploy key for the shared configuration. With the standard `ircd.conf`, this shows its public half:

```bash
sudo cat /srv/ircd/gitsync/ssh/id_ed25519.pub
```

As an operator on your server, `/GITSYNC pubkey` shows the same key. Send it to the network admin. Once they have added it, the ircd picks up the network configuration at its next sync, or at once with `/GITSYNC force`.

### 7. Check

```bash
sudo docker ps                       # nefarious should be "healthy"
sudo docker logs --tail 50 nefarious
```

On IRC, as an operator: `/GITSYNC status` should show a successful sync, and `/MAP` should show your server linked.

## Changing the configuration

Edit `/srv/ircd/ircd.conf` in place. Do not swap a new file into its place: Docker mounts that exact file, so the container would keep seeing the old one until it is recreated. Check the file before applying it, from the directory that holds `compose.yaml` and your `.env`:

```bash
sudo docker compose run --rm --no-deps nefarious /home/nefarious/bin/ircd -n -k -f ircd.conf
```

A good file prints `Configuration file ircd.conf checked okay.` Then `/REHASH` as an operator.

## Upgrading the ircd

Nobody needs to push to this repository to upgrade an ircd. The version a server runs is the image tag in its `IRCD_VERSION` setting, and the images are built by the nefarious2 repository itself on every change to the IRCv3 branch:

- `ircv3` is the newest build;
- `ircv3.2-upgrade-<commit>` is one fixed build.

To upgrade, change `IRCD_VERSION` (in the Stack's Environment in the console, or in `.env`) and deploy. With `ircv3`, deploying again fetches the newest build.

An upgrade restarts the ircd. That disconnects its users and its link to the network, so agree on a time with a network admin first.

This repository changes only when the way the ircd is run changes: ports, mounts, the agent's version.

## For network admins

For each new server:

1. DNS: `<name>.afternet.org`.
2. Shared configuration: the server's Connect block, its certificate tag, and its deploy key (read-only) once the admin sends it.
3. Console: a Server with the agent's public key, automatic image pruning off.
4. Console: a Stack named `ircd-<name>` on that Server, tagged `ircd`, taking `compose.yaml` from this repository, with the project name `nefarious` and the server's values from `.env.example` as its Environment. Auto-update off.
5. Console: the owner's access to their own Server and Stack.

## Help

Ask in #afternet on AfterNET, or write to support@afternet.org.
