# Reset of the password of a Jellyfin user through CLI (LXC)

## 🎯 Objective

Reset the password of a Jellyfin user (`USER$` in this example) **without recreating the account**, directly from the LXC container, when the web interface shows *Connection Failure* or when the password is lost.

Environment:

- Jellyfin installed in an Ubuntu LXC
- SQLite database: `/var/lib/jellyfin/data/jellyfin.db`
- Root access to the LXC

---

## 1. Connect to the Jellyfin container

From the Proxmox host (PVE), as root:

```bash
pct enter <CTID_JELLYFIN>
```

(The prompt then becomes `root@jellyfin:/#`.)

Check that Jellyfin is running and listening on port 8096:

```bash
systemctl status jellyfin.service
ss -lntp | grep -E '8096|8920' || echo "Rien n'écoute sur 8096/8920"
```

---

## 2. Stop the Jellyfin service cleanly

```bash
systemctl stop jellyfin.service
```

---

## 3. Back up the Jellyfin database

Go to the data directory:

```bash
cd /var/lib/jellyfin/data
ls jellyfin.db
```

Create a timestamped backup:

```bash
cp jellyfin.db jellyfin.db.bak_$(date +%F_%H-%M-%S)
```

> In case of a problem, it is enough to restore:
>
> ```bash
> systemctl stop jellyfin.service
> cp jellyfin.db.bak_YYYY-MM-DD_HH-MM-SS jellyfin.db
> systemctl start jellyfin.service
> ```

---

## 4. Check the list of users

Install `sqlite3` if necessary:

```bash
apt update
apt install -y sqlite3
```

List the Jellyfin users:

```bash
sqlite3 jellyfin.db "SELECT Id, Username FROM Users;"
```

Identify the target user, for example: USER$.

---

## 5. Reset the password of the user

Set the `Password` field to `NULL` for the user:

```bash
sqlite3 jellyfin.db "UPDATE Users SET Password=NULL WHERE Username='USER$';"
```

Check:

```bash
sqlite3 jellyfin.db "SELECT Username, Password FROM Users WHERE Username='USER$';"
```

Expected result:

```text
USER$|
```

(Empty `Password` column)

---

## 6. Restart Jellyfin

```bash
systemctl start jellyfin.service
systemctl status jellyfin.service
```

The service must go back to `active (running)`.

---

## 7. Login and password change

1. Open the Jellyfin interface: `http://<IP_LXC_JELLYFIN>:8096`
2. Authenticate with:
   - **User**: USER$
   - **Password**: **leave empty**
3. Once logged in, go to:
   - **Dashboard → Users → USER$ → Password**
   - Set a secure **new password**.

---

## 8. Summary of the commands used

```bash
# In the Jellyfin LXC
systemctl stop jellyfin.service

cd /var/lib/jellyfin/data
cp jellyfin.db jellyfin.db.bak_$(date +%F_%H-%M-%S)

sqlite3 jellyfin.db "SELECT Id, Username FROM Users;"
sqlite3 jellyfin.db "UPDATE Users SET Password=NULL WHERE Username='USER$';"
sqlite3 jellyfin.db "SELECT Username, Password FROM Users WHERE Username='USER$';"

systemctl start jellyfin.service
systemctl status jellyfin.service
```

---

## Notes

- This method does not delete **any user** or profile.
- Always keep at least **one backup** of `jellyfin.db` before modification.
- The procedure is reusable for any user by simply changing:
  ```sql
  WHERE Username='nom_utilisateur';
  ```
