# Network admin checklist

What a network admin does for each new server. The server admin's side is in [README.md](README.md).

1. DNS: `<name>.afternet.org`.
2. Shared configuration: the server's Connect block and its certificate tag, and the server's deploy key as a read-only deploy key. Make changes on `master`, then merge `master` into `ircv3`, which is `master` plus the settings for IRCv3 servers.
3. The private key of the server's certificate, encrypted to that same deploy key and sent to the server's admin:

   ```bash
   age -a -R <name>.pub -o privkey.pem.age privkey.pem
   ```

   `<name>.pub` is a file holding the one line the admin sent. The result is text and can go by email or as a paste.
4. Console: a Server with the agent's public key, automatic image pruning off.
5. Console: a Stack named `ircd-<name>` on that Server, tagged `ircd`, taking `compose.yaml` from this repository, with the project name `nefarious` and the server's values from `.env.example` as its Environment. Auto-update off.
6. Console: the owner's access to their own Server and Stack.

## Upgrades

The version a server runs is the image tag in its `IRCD_VERSION` setting. The images are built by the nefarious2 repository on every change to its IRCv3 branch: `ircv3` is the newest build, `ircv3.2-upgrade-<commit>` is one fixed build. To upgrade a server, change `IRCD_VERSION` in its Stack's Environment and deploy.

This repository changes only when the way the ircd is run changes: ports, mounts, the agent's version.
