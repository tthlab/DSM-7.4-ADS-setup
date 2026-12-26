# Kubuntu 26.04 LTS Kliens Oldali UFW Tűzfalszabályok (Synology AD + SMB3 + pam_mount)

Ez a dokumentum a **20 darab Kubuntu 26.04 LTS munkaállomás** helyi **UFW (Uncomplicated Firewall)** tűzfalkonfigurációját tartalmazza.

---

## 1. Hogyan működik az UFW a Synology AD + `pam_mount` mellett?

A Kubuntu kliensek minden AD-s és fájlmegosztási kapcsolatot **kimenő (Outgoing)** irányban indítanak a Synology NAS (`192.168.10.10`) felé:
*   DNS lekérdezések és dinamikus DNS frissítés (`53` TCP/UDP)
*   Kerberos jegykérés (`88`, `464` TCP/UDP)
*   `chrony` NTP időszinkronizáció (`123` UDP)
*   LDAP / SSSD lekérdezések (`389`, `636`, `3268`, `3269` TCP)
*   SMB3 fájlmegosztás (`445` TCP)

Mivel az UFW alapértelmezett házirendje **minden kimenő forgalmat engedélyez (`default allow outgoing`)**, és **minden kéretlen bejövő kapcsolatot blokkol (`default deny incoming`)**, a kliensoldali tűzfal **nem zavarja meg** sem a tartományi beléptetést, sem a `pam_mount` csatolásokat, miközben teljesen elszigeteli a munkaállomásokat egymástól.

---

## 2. Ajánlott UFW szabályok (Reprodukálható parancsok)

### Referencia IP-címek (Helyettesítsd a sajátoddal!)
*   **Rendszergazdai menedzsment munkaállomás IP:** `192.168.10.5` *(ahol SSH-n keresztül távolról kezeled a 20 Kubuntu gépet)*

### Lépésről lépésre konfiguráció (Futtasd rootként vagy `sudo`-val)

```bash
# 1. UFW telepítése (ha esetleg nincs fent)
sudo apt update && sudo apt install -y ufw

# 2. Korábbi szabályok alaphelyzetbe állítása (tiszta indulás)
sudo ufw --force reset

# 3. Alapértelmezett házirend beállítása:
#    - Minden kéretlen bejövő kapcsolat TILTÁSA
#    - Minden kimenő kapcsolat ENGEDÉLYEZÉSE (AD, DNS, Kerberos, SMB3, Chrony, Internet)
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 4. SSH távoli adminisztráció engedélyezése KIZÁRÓLAG a rendszergazdai gépről
#    (Így a 20 kliens egymást nem éri el SSH-n, csak az admin gép tud belépni rájuk)
sudo ufw allow from 192.168.10.5 to any port 22 proto tcp comment 'Admin SSH hozzaferes'

# 5. Opcionális: KDE Connect engedélyezése a helyi hálózaton (ha használják a dolgozók)
# sudo ufw allow from 192.168.10.0/24 to any port 1714:1764 proto udp comment 'KDE Connect UDP'
# sudo ufw allow from 192.168.10.0/24 to any port 1714:1764 proto tcp comment 'KDE Connect TCP'

# 6. Naplózás bekapcsolása (alacsony szinten, hogy ne telítse a /var/log/ufw.log fájlt)
sudo ufw logging low

# 7. UFW tűzfal bekapcsolása (bootoláskor automatikusan elindul)
sudo ufw --force enable

# 8. Állapot és szabályok ellenőrzése
sudo ufw status verbose
```

---

## 3. Mit szabad és mit TILOS megnyitni a Kubuntu klienseken?

| Szolgáltatás / Port | Állapot a kliensen | Indoklás |
| :--- | :--- | :--- |
| **Bejövő SMB (`445`, `139`)** | **TILTANI** (`deny`) | A Kubuntu gépek kliensek, nem fájlszerverek; nem kell megosztaniuk semmit a hálózaton. |
| **Bejövő SSH (`22`)** | **Csak Admin IP-ről** | Ha Ansible-lel vagy SSH-val kezeled a 20 gépet, csak a `192.168.10.5` IP-ről engedd. Ha nem kell SSH, hagyd tiltva! |
| **Bejövő mDNS / Avahi (`5353/udp`)** | **TILTANI** (`deny`) | A `.local` tartománynév (`tartomany.local`) miatt az Avahi/mDNS néha bezavarhat a DNS feloldásba; a tiltása (vagy az Avahi kikapcsolása) stabilabbá teszi a névfeloldást. |
| **Bejövő nyomtató (`631/tcp` CUPS)** | **TILTANI** (`deny`) | A kliens kifelé eléri a hálózati nyomtatókat, bejövő kapcsolatra nincs szüksége. |
| **ICMP Ping (Echo Request)** | **Engedélyezve** (UFW alapértelmezett) | Hasznos hálózati hibakereséshez, hogy a rendszergazda lássa, él-e a kliens. |

---

## 4. Fontos tipp a `.local` tartományhoz: Avahi (mDNS) összehangolása
Ha a belső AD tartományod neve `.local`-ra végződik (pl. `tartomany.local`), az Ubuntu/Kubuntu rendszereken alapértelmezetten futó `avahi-daemon` néha megpróbálja mDNS-en (multicast) feloldani a `nas.tartomany.local` nevet a Synology DNS szerver helyett.

A teljes stabilitás érdekében érdemes a Kubuntu klienseken a `/etc/nsswitch.conf` fájlban ellenőrizni, hogy a `dns` megelőzi-e az `mdns4_minimal`-t, vagy egyszerűen letiltani a multicast `.local` keresést:

```bash
# Ellenőrzés: a 'dns' szónak az 'mdns4_minimal' ELŐTT kell állnia, vagy kikapcsolható az avahi:
grep "^hosts:" /etc/nsswitch.conf
```
*(Ha nincs szükség helyi mDNS eszközkeresésre, a `sudo systemctl disable --now avahi-daemon` paranccsal teljesen kikapcsolható, így minden `.local` kérés azonnal a Synology DNS szerverhez megy.)*

---

## 5. Beilleszthető blokk a telepítő bash szkripthez (`03-setup-kubuntu-synology-ad-FINAL.sh`)

Ha az automatizált telepítő szkriptbe is szeretnéd beépíteni a tűzfalbeállítást, illeszd be ezt a részt a szkript végére (a `log_info "A telepítés..."` sor elé):

```bash
# --- 12. KLIENS OLDALI UFW TŰZFAL BEÁLLÍTÁSA ---
ADMIN_MGMT_IP="192.168.10.5"
log_info "Kliens oldali UFW tűzfal konfigurálása (Admin SSH: $ADMIN_MGMT_IP)..."
apt-get install -y -qq ufw
ufw --force reset > /dev/null
ufw default deny incoming > /dev/null
ufw default allow outgoing > /dev/null
ufw allow from "$ADMIN_MGMT_IP" to any port 22 proto tcp comment 'Admin SSH hozzaferes' > /dev/null
ufw logging low > /dev/null
ufw --force enable > /dev/null
```
