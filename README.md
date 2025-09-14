**Quick Start**
- **Prereqs:** Docker and `docker compose` installed; basic Docker CLI familiarity.
- **Start:** Run `docker compose up -d` in the repo root.
- **Open:** Visit `http://localhost:8080` — phpMyAdmin auto‑logs in as MySQL `root`.
- **Stop:** `docker compose down`

**What’s Included**
- **MariaDB 10.11:** Service `db` with root password `passwd`.
- **phpMyAdmin:** Service `phpmyadmin`, auto‑connected to `db` as `root`.
- **Auto‑login:** `PMA_HOST=db`, `PMA_USER=root`, `PMA_PASSWORD=passwd`.
- **Port:** phpMyAdmin on host `8080`.

**Data Persistence**
- **Bind mount:** Database files stored in `./data/db` on the host.
- **Keep repo clean:** `data/` contents are git‑ignored, but the directory stays tracked.
- **Reset DB:** Stop containers, then remove data with `rm -rf ./data/db/*` and start again.

**Useful Commands**
- **View logs:** `docker compose logs -f db` or `docker compose logs -f phpmyadmin`
- **Recreate cleanly:** `docker compose down -v && rm -rf ./data/db/* && docker compose up -d`
- **Shell inside DB:** `docker compose exec db bash` then `mariadb -uroot -ppasswd`

**Troubleshooting**
- **Port in use:** Change `8080` in `docker-compose.yml` or free the port.
- **DB not ready:** phpMyAdmin depends on `db`, but initial startup may take ~10–20s.
- **Reset root password:** Delete data dir contents to re‑initialize (`passwd` is set at first boot only).
