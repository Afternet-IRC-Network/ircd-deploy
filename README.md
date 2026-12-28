# Setting up an AfterNET IRC server

This guide is for the admin of a new AfterNET server. It takes a Linux machine to a linked server in nine steps. You need an accepted link application first.

Your server runs [nefarious2](https://github.com/evilnet/nefarious2) in Docker. A small agent connects it to AfterNET's console at `komodo.afternet.org`, which shows its state and logs and can restart and upgrade it.

## Before you start

**The machine:**

- x86_64 Linux, at least 512 MB of RAM and 3 GB of free disk, with a synchronised clock.
- [Docker Engine](https://docs.docker.com/engine/install/) with the Compose plugin, plus `git` and `age` (`sudo apt install git age` on Debian and Ubuntu).
- Inbound TCP ports open: 6667, 6697, 7000 and 9998 for clients, 4497 for the network link, and 8444 for paste links (long messages shown as a web page).
- Outbound access to `komodo.afternet.org` and `ghcr.io` on port 443, and to `gitlab.com` on port 22.

**From a network admin:** your server's name (`<name>.afternet.org`), its numeric, and its name in the console.

**Know this first:** the agent has full control of Docker on your machine, so AfterNET's console admins can do anything there that Docker can, which amounts to root. To cut the console off at any time, run `sudo docker compose down` in `agent/`. The ircd keeps running.

## Steps

### 1. Get the files

```bash
git clone https://github.com/Afternet-IRC-Network/ircd-deploy.git
cd ircd-deploy
```

Run every command in this guide from this directory.

### 2. Start the console agent

```bash
cp agent/periphery.env.example agent/periphery.env
```

Edit `agent/periphery.env` and set `PERIPHERY_CONNECT_AS` to your server's name in the console. Then:

```bash
cd agent
sudo docker compose up -d
sudo docker compose logs periphery | grep "Public Key"
cd ..
```

Keep the key on that line for step 4.

### 3. Make the ircd's directory and key

```bash
sudo mkdir -p /srv/ircd/{tls,gitsync/ssh,logs} /srv/ircd/data/{history,metadata,webpush}
sudo ssh-keygen -q -t ed25519 -N "" -C "gitsync@nefarious" -f /srv/ircd/gitsync/ssh/id_ed25519
sudo chown -R 1234:1234 /srv/ircd/tls /srv/ircd/gitsync /srv/ircd/logs /srv/ircd/data
sudo cat /srv/ircd/gitsync/ssh/id_ed25519.pub
```

The last command prints one line starting `ssh-ed25519`. Keep it for step 4.

### 4. Send both keys to the network admin

Send the agent's key from step 2 and the `ssh-ed25519` line from step 3. Neither is secret: email or a paste is fine.

The network admin adds your server to the network and sends back one file, `privkey.pem.age`. Carry on with step 5 while you wait.

### 5. Add yourself as an operator

```bash
sudo cp ircd.conf.example /srv/ircd/ircd.conf
sudo chmod 644 /srv/ircd/ircd.conf
sudo docker run --rm --entrypoint /home/nefarious/bin/umkpasswd \
  ghcr.io/evilnet/nefarious2:ircv3 -m bcrypt 'your-password'
```

Edit `/srv/ircd/ircd.conf`: remove the `#` from the `Operator` block, and put in your nick and the password hash the last command printed. Leave the rest of the file as it is.

### 6. Install the TLS key

When `privkey.pem.age` arrives, put it in this directory and decrypt it:

```bash
sudo age -d -i /srv/ircd/gitsync/ssh/id_ed25519 -o /srv/ircd/tls/privkey.pem privkey.pem.age
sudo chown 1234:1234 /srv/ircd/tls/privkey.pem
sudo chmod 600 /srv/ircd/tls/privkey.pem
```

The certificate itself arrives on its own once the ircd is running, and renews on its own.

### 7. Keep IPv6 working

The ircd's Docker network uses IPv6, so that clients arriving over IPv6 keep their own addresses. Docker turns on IPv6 forwarding for it, and a machine that gets its IPv6 route from router advertisements (most hosting providers) then loses that route. This setting prevents it:

```bash
IF=$(ip -6 route show default | sed -n 's/.* dev \([^ ]*\).*/\1/p' | head -1)
echo "net.ipv6.conf.$IF.accept_ra = 2" | sudo tee /etc/sysctl.d/90-ipv6-accept-ra.conf
sudo sysctl -p /etc/sysctl.d/90-ipv6-accept-ra.conf
```

Skip this step if the machine has no IPv6: `ip -6 route show default` prints nothing.

### 8. Start the ircd

```bash
cp .env.example .env
```

Edit `.env`: set your server's name, description, numeric and admin contact. If something else on the machine already uses port 8444, set `PASTE_PORT` to a free port and open that one instead. Then:

```bash
sudo docker compose up -d
```

### 9. Check

```bash
sudo docker ps                         # nefarious should be "healthy"
sudo docker logs --tail 50 nefarious
ip -6 route show default               # still prints a route, if the machine has IPv6
```

Connect to your server with an IRC client and `/OPER <nick> <password>`. Then:

- `/GITSYNC status` should show a successful sync.
- `/MAP` should show your server linked to the network.

If the sync has not happened yet, `/GITSYNC force` runs one now.

## Afterwards

**Changing `ircd.conf`:** edit `/srv/ircd/ircd.conf` in place; do not replace the file with a new one. Check it, then `/REHASH` as an operator:

```bash
sudo docker compose run --rm --no-deps nefarious /home/nefarious/bin/ircd -n -k -f ircd.conf
```

A good file prints `Configuration file ircd.conf checked okay.`

**Network settings** such as features, links and blocklists are shared by every server and arrive through the sync. Ask a network admin to change those.

**Upgrading:** `sudo docker compose pull && sudo docker compose up -d`. This restarts the ircd and disconnects its users, so agree on a time with a network admin first.

## Help

Ask in #afternet on AfterNET, or write to support@afternet.org.

Network admins: see [NETWORK-ADMIN.md](NETWORK-ADMIN.md).
