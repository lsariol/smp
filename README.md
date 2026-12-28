# Mobasity SMP

Single-purpose Prominence II: Hasturian Era 4.3.0 server for Spark. Docker Compose, Lighthouse, Cove and Playit. No custom application, profiles, or Minecraft binaries in Git.

## Before deployment

- Confirm `free -h`, `df -h /srv/server/storage`, and CPU capacity. Reserve at least 8 GiB of heap plus overhead (and memory for other services); 10–12 GiB available to Minecraft is a reasonable initial budget. Reduce player count or add RAM if needed.
- Check the `172.30.90.0/24` subnet against host routes and existing Docker networks (`ip route`, `docker network ls`, `docker network inspect <network>`). Change the subnet and static Minecraft address together if it conflicts.
- Read and accept the Minecraft EULA (https://aka.ms/MinecraftEULA) before startup. The example accepts it when executed.
- Create directories on Spark:

```sh
sudo install -d -m 0750 -o 1000 -g 1000 /srv/server/storage/smp/worlds/prominence-ii
sudo install -d -m 0750 /srv/server/storage/smp/backups/prominence-ii
```

Confirm permissions for the chosen backup image user on first backup. Use Spark's standard owner/group if different and update Minecraft UID/GID accordingly. Never put world or backup directories under Lighthouse staging.

## 1. Playit and Cove

Create a free Playit account and a Docker agent at https://playit.gg/. Save the issued secret in Cove, using the existing Cove shell:

```text
create SMP_PLAYIT_SECRET_KEY <agent-secret>
generate SMP_RCON_PASSWORD 64
```

Do not commit values. No CurseForge key should be needed with the pinned Java 17 image. If its bundled key fails, obtain your own and wire `CF_API_KEY: ${SMP_CF_API_KEY}` into Compose and create that key in Cove.

## 2. First startup (before registering with Lighthouse)

Lighthouse's checked source has a five-minute Compose swap and two-minute verification timeout. The initial modpack download and world generation can take much longer. Prewarm the real persistent data on Spark, with the exact same Compose configuration, before registering the repository. Do not run this bootstrap against an already Lighthouse-managed project.

Clone the repository to a temporary location outside Lighthouse staging. Copy `.env.example` to `.env`, chmod 600, and fill both Cove values securely (don't paste secrets in the shell history). This file is only for the one-time local bootstrap. Keep the tunnel and backup stopped during this step.

```sh
docker compose config -q
docker compose pull
docker compose up -d minecraft
docker logs -f smp
```

Wait for a successful Minecraft startup (`Done`) and a healthy state (`docker inspect --format '{{.State.Health.Status}}' smp`). Check that Fabric and pack 4.3.0 are installed. Add your Minecraft username to the whitelist using `docker exec smp rcon-cli whitelist add YourUsername`. Verify `docker exec smp rcon-cli whitelist list` and `docker exec smp rcon-cli list`. Add others after deployment. Grant ops only as needed.

Stop/remove the bootstrap containers (never remove volumes or data):

```sh
docker compose down
rm -f .env
```

Do not use `down -v`, delete the storage folder, or use the temporary clone to manage the stack after Lighthouse takes ownership. If installation fails, inspect logs before retrying. If a clean install is necessary, move the failed data directory aside, never delete an existing world. The official server pack is https://www.curseforge.com/minecraft/modpacks/prominence-2-hasturian-era/files/10527515. It has its own HOW_TO_RUN.md; inspect it before adapting a Docker fallback. AUTO_CURSEFORGE expects the client manifest file (10527489), not the server ZIP (10527515). No fallback has been runtime-tested.

## 3. Lighthouse deploy

Create your `lsariol/smp` GitHub repository and give Lighthouse's existing read token access; grant the publishing GitHub App access if you want release publication. Commit this scaffold and push main. Create Cove keys first, then use Spark's `lh` alias:

```sh
lh add https://github.com/lsariol/smp
lh check smp
```

After the preflight and bootstrap succeed, create and push the v0.1.0 tag from your Git checkout. Lighthouse watches tagged releases on main.

```sh
git tag v0.1.0
git push origin v0.1.0
```

On Spark, check `lh list`, `lh history smp`, `docker ps`, `docker logs smp`, `docker logs smp-tunnel` and `docker logs smp-backup`. If warm starts exceed Lighthouse's timeout, add a properly implemented per-project timeout to Lighthouse before using it for automatic deployments; do not fake readiness or retry endlessly. If a tag already exists, use a new matching changelog/version instead of rewriting a published tag.

## 4. Public access

In Playit, create a Minecraft Java tunnel for the running agent: local address `172.30.90.10`, local port `25565`, TCP. Never forward RCON (25575). No host ports or Cloudflare Tunnel are needed. Test the free assigned public address first, using a client outside your LAN. Everyone needs the same Prominence II 4.3.0 client pack (CurseForge or matching Modrinth release).

Optional: try a Cloudflare DNS-only SRV record for `_minecraft._tcp.smp` with priority 0, weight 0, the actual allocated Playit port and the underlying allocation hostname (must resolve to A/AAAA, not another SRV). If the Playit dashboard doesn't provide it, look up `_minecraft._tcp.<assigned-hostname>` using `dig SRV`. Verify that the custom hostname resolves and actually connects in-game. Free SRV compatibility is not guaranteed; the assigned Playit address works independently and official external domains may require Premium. Do not use Cloudflare's orange-cloud HTTP proxy. Only advertise `smp.mobasity.com` once tested.

## 5. Operations and backups

```sh
docker exec smp rcon-cli list
docker exec smp rcon-cli whitelist add YourUsername
docker exec smp rcon-cli save-all flush
docker exec smp-backup backup now
```

The backup sidecar coordinates with RCON and uses rsync incremental snapshots (hourly, 14-day retention). Confirm the backup logs and files and test restore to an isolated directory. The backup does not guarantee consistency for every mod's external data; before version upgrades, schedule downtime, use Lighthouse's intentional stop controls to prevent reconciliation (see `lh help`), and take a full offline copy of the stopped `/data` tree, keeping ownership. Copy backups off Spark too. Backups may contain player data and RCON configuration; restrict access. Do not restore over a running server. Git rollback alone cannot undo changes to world data. Keep the pack version pinned until a deliberate, backed-up update.

## Lighthouse compatibility

Audited against https://github.com/lsariol/lighthouse/tree/de0d1351d014d677bafa83fe9c7981d7d52528a3. Root Compose, explicit `name: smp`, release mode, literal configuration, exact project-prefixed Cove secret references, project-scoped storage, private project network, no published ports, no special privileges, real Minecraft readiness probe. Lighthouse builds no custom images here and Compose starts the referenced images. Its built-in backup feature only supports Postgres; the sidecar handles Minecraft. Its public URL label accepts HTTPS only, so Minecraft uses a separate informational label (not a guarantee that Sonar will display a public URL). Playit has no explicit tunnel health check here; a running container alone does not establish public connectivity. Verify DNS and game connection independently. The checked implementation's 5m swap and 2m verification are not configurable by this Compose file.

Static validation only: Docker daemon, real download, modpack startup, Playit agent and Lighthouse deployment were not executed in the scaffold environment. Verify image availability (`docker compose pull`), modpack startup, backup restoration, and live Lighthouse behavior on Spark. The existing `2.1.1` Playit and `2026.8.1` backup tags are retained from the original scaffold; pull them to confirm availability. If unavailable, select a verified upstream tag and commit it. No changes to other repositories or Spark have been made.
