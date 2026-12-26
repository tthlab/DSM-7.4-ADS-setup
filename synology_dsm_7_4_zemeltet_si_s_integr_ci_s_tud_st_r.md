# Synology DSM 7.4 – Vállalati AD, DNS, NTP és SMB3.1.1 Rendszerintegrációs Tudástár

> **Architektúra:** Synology DSM 7.4 (Önálló AD DC, DNS, NTP, Btrfs fájlszerver) + Kubuntu 26.04 LTS kliensek  
> **Tartomány (példa):** `tartomany.local` (NetBIOS: `TARTOMANY`)  
> **Szint:** Alapoktól a profi (production-ready) üzemeltetésig  
> **Alapelv:** Biztonság (Zero-Trust tűzfal, SMB3 Encryption, WORM), Stabilitás (Btrfs + Snapshot + Hyper Backup), Ellenőrizhetőség.

---

## 0. Architektúra áttekintés és hálózati tervezés

Mielőtt bármit beállítunk, rögzítsük a példaparamétereket (ezeket cseréld a saját hálózatodra):

| Paraméter | Példa érték | Megjegyzés |
| :--- | :--- | :--- |
| **NAS Hostname / FQDN** | `nas.tartomany.local` | A tartományvezérlő és fájlszerver neve |
| **NAS Statikus IP** | `192.168.10.10/24` | Kötelezően statikus IP! |
| **Átjáró (Gateway)** | `192.168.10.1` | Router / tűzfal IP |
| **Kliens alhálózat** | `192.168.10.0/24` | Kubuntu 26.04 LTS munkaállomások |
| **Admin IP (Menedzsment)** | `192.168.10.50/32` | Csak innen érhető el a DSM és az SSH |
| **AD Tartomány** | `tartomany.local` | Kerberos Realm: `TARTOMANY.LOCAL` |
| **Időzóna** | `Europe/Budapest` | Kritikus a Kerberos hitelesítéshez! |

---

## 1. Alapozó fázis: Rendszer-előkészítés, Hálózat és Időszinkron (NTP)

### 1.1 DSM kezdeti hardening és Admin fiók védelem
1. **Control Panel → User & Group → User:** Hozz létre egy új, egyedi nevű rendszergazdai fiókot (pl. `sysadmin`), rendeld az `administrators` csoporthoz, majd tiltsd le a beépített `admin` fiókot.
2. **Control Panel → Security → Account:** Kapcsold be az **Auto Block** funkciót (pl. 5 sikertelen kísérlet 5 percen belül → végleges vagy 24 órás tiltás).
3. **Control Panel → Terminal & SNMP:** Engedélyezd az SSH-t (22-es port) **csak a konfiguráció és karbantartás idejére** (a tűzfal később az admin IP-re korlátozza).

### 1.2 Statikus hálózati beállítások
1. **Control Panel → Network → Network Interface:** Állítsd a fő interfészt (vagy Bond/LAG-ot) **Manual configuration** módba (`192.168.10.10`, maszk `255.255.255.0`, GW `192.168.10.1`).
2. **Control Panel → Network → General:**
   - **DNS Server:** Kezdetben `192.168.10.1` (vagy külső DNS, pl. `1.1.1.1`), **de** amint a Synology Directory Server feltelepül, **a NAS elsődleges DNS-e kötelezően saját maga (`127.0.0.1` vagy `192.168.10.10`) legyen!**
   - Tiltsd le az IPv6-ot, ha nincs rá tudatos vállalati infrastruktúra tervezve (megelőzi a Linux kliensek DNS/Kerberos késleltetését).

### 1.3 NTP kiszolgáló konfigurálása (A Kerberos alapja)
A Kerberos hitelesítés **5 percnél nagyobb időeltérés esetén azonnal meghiúsul**!
1. **Control Panel → Regional Options → Time:**
   - Időzóna: `Europe/Budapest`
   - Synchronize with NTP server: `hu.pool.ntp.org` (kattints az **Update Now**-ra).
2. **NTP szolgáltatás engedélyezése klienseknek:**
   - A **Time** fülön pipáld be: **Enable NTP service** (ezzel a NAS `UDP 123`-on kiszolgálja a Kubuntu gépeket).

#### Ellenőrzés (SSH-n keresztül):
```bash
# Időszinkron és NTP daemon állapot ellenőrzése
ntpq -p
timedatectl status 2>/dev/null || date
```

---

## 2. Tároló alrendszer: Btrfs kötet és `homes` kvóták

### 2.1 Btrfs Kötet létrehozása (Storage Manager)
1. Hozd létre a Storage Pool-t (pl. RAID1 / RAID6 / SHR-2).
2. A **Volume** létrehozásakor kötelezően **Btrfs** fájlrendszert válassz.
3. Engedélyezd a **Data checksum for advanced data integrity** opciót a létrehozott megosztott mappákon (csendes adathiba elleni védelem).

### 2.2 User Home szolgáltatás és Btrfs Kvóták
1. **Control Panel → User & Group → Advanced → User Home:**
   - Pipáld be: **Enable user home service**.
   - Válaszd ki a Btrfs kötetet.
   - Ezzel létrejön a `homes` megosztott mappa (adminoknak) és a dinamikus `home` útvonal (`//nas.tartomany.local/home` a bejelentkezett felhasználónak).
2. **Felhasználói és csoportszintű kvóták beállítása (Btrfs előny):**
   - **Control Panel → Shared Folder → `homes` → Edit → General:** ellenőrizd, hogy **Enable data checksum** aktív.
   - **Control Panel → Domain/LDAP → Domain Users / Domain Groups:**
     - Csoportszintű kvóta: Válaszd ki a `Domain Users` csoportot → **Edit → Quota** → állítsd be a `homes` mappán a limitet (pl. `50 GB` / felhasználó).
     - Egyedi felhasználói kvóta (felülírja a csoportszintűt): A **Domain Users** fülön egyesével módosítható (pl. vezetőknek `200 GB`).

---

## 3. Active Directory és DNS Server kiépítése

### 3.1 DNS Server és Synology Directory Server telepítése
1. A **Package Center**-ből telepítsd a **DNS Server** és a **Synology Directory Server** csomagokat.
2. Indítsd el a **Synology Directory Server** varázslót:
   - Válaszd a **Create a new domain** opciót.
   - **Domain name:** `tartomany.local`
   - **Workgroup (NetBIOS):** `TARTOMANY`
   - **Administrator password:** Erős, legalább 16 karakteres jelszó (ez lesz a `TARTOMANY\Administrator`).
   - A telepítő automatikusan konfigurálja a **DNS Server**-t, létrehozza a Forward Lookup zónát (`tartomany.local`) és a szükséges SRV rekordokat (`_ldap._tcp`, `_kerberos._tcp`, stb.).

### 3.2 Performance Mode aktiválása (Kritikus!)
1. Nyisd meg a **Synology Directory Server → Domain Settings** vagy **Control Panel → Domain/LDAP**.
2. Kapcsold be a **Performance mode** opciót (gyorsítja a Samba/Winbind/SSSD lekérdezéseket nagy felhasználó- és csoportlistáknál, csökkenti az AD válaszidőt).

### 3.3 DNS Server finomhangolás (Forwarders & Reverse Zone)
1. Nyisd meg a **DNS Server** csomagot.
2. **Resolution fül:**
   - Pipáld be: **Enable resolution services**.
   - **Enable forwarders:** Add meg a megbízható külső DNS-eket (pl. `1.1.1.1`, `9.9.9.9`).
   - **Forward policy:** `Forward first` (a belső `tartomany.local` kéréseket helyben válaszolja meg, minden mást továbbít).
3. **Zones fül → Create → Master zone (Reverse zone):**
   - Domain name: `10.168.192.in-addr.arpa`
   - Adj hozzá egy **PTR rekordot**: `10` → `nas.tartomany.local.` (a záró pont kötelező!).
   - *Miért kritikus?* A Kerberos és a Linux `sssd` sokszor ellenőrzi a fordított DNS-feloldást.

#### Ellenőrzés (SSH-n keresztül a NAS-on):
```bash
# 1. Domain és Samba AD állapot ellenőrzése
samba-tool domain info 127.0.0.1

# 2. SRV rekordok ellenőrzése (AD működésének szíve)
host -t SRV _ldap._tcp.tartomany.local 127.0.0.1
host -t SRV _kerberos._tcp.tartomany.local 127.0.0.1
host -t SRV _kerberos._udp.tartomany.local 127.0.0.1

# 3. Reverse DNS (PTR) ellenőrzése
host 192.168.10.10 127.0.0.1
```
*Elvárt eredmény:* Minden SRV lekérdezés `nas.tartomany.local.` célpontra mutat a megfelelő porttal (389, 88).

---

## 4. SMB3.1.1 fájlszerver finomhangolása és hardening

Navigálj ide: **Control Panel → File Services → SMB → Advanced Settings**.

### 4.1 Kötelező protokoll- és biztonsági beállítások
1. **Maximum SMB protocol:** `SMB3` (támogatja az SMB3.1.1-et).
2. **Minimum SMB protocol:** `SMB2` (az SMB1/CIFS teljesen tiltva!).
3. **Transport encryption mode:** `Force` (vagy `Client defined`, de a szigorú architektúra szerint **Force / Aktív SMB Encryption**).
   - *Megjegyzés:* Ezzel minden `home` és megosztott adatforgalom AES-128/256-GCM/CCM titkosítással megy végbe a hálózaton.
4. **Enable Opportunistic Locking / SMB2 Leases / Durable Handles:** **Bekapcsolva** (stabilabb fájlzárolás és gyorsabb újracsatlakozás átmeneti hálózatkimaradáskor).
5. **NTLMv1 letiltása:**
   - Az **Others** fülön győződj meg róla, hogy a **Enable NTLMv1 authentication** **NINCS** bepipálva!

### 4.2 Ajánlott profi beállítások Linux kliensekhez
- **Enable veto files:** Érdemes kizárni a felesleges szemetet (pl. `/Thumbs.db/.DS_Store/`).
- **Enable Transfer Log:** **Kapcsold be** (naplózza a törléseket, áthelyezéseket és hozzáféréseket audit céljából).

#### Ellenőrzés (Kubuntu 26.04 LTS kliensről vagy NAS SSH-ról):
```bash
# Aktuális SMB konfiguráció ellenőrzése a NAS-on
testparm -s 2>/dev/null | grep -E "min protocol|max protocol|smb encrypt|ntlm auth|durable"
```

---

## 5. Adatvédelem: Snapshot Replication (WORM) és Hyper Backup

### 5.1 Snapshot Replication – Óránkénti / GFS + Immutable (WORM)
A Btrfs pillanatfelvételek szinte nulla tárhellyel, azonnal készülnek, a **WORM (Write Once, Read Many)** pedig megvédi őket még kompromittált rendszergazdai fiók vagy zsarolóvírus ellen is.

1. Telepítsd a **Snapshot Replication** csomagot a Package Center-ből.
2. Válaszd a **Snapshots** menüt, majd jelöld ki a **`homes`** (és minden üzleti megosztott) mappát → **Settings**:
   - **Schedule:** Pipáld be a **Enable snapshot schedule**-t.
     - Gyakoriság: **Every hour** (00:00-tól 23:00-ig, minden nap).
   - **Retention (GFS stratégia):**
     - **Specify the number of latest snapshots to keep:** `48` (2 nap óránként)
     - **Advanced retention policy:**
       - `Hourly`: 48
       - `Daily`: 30
       - `Weekly`: 12
       - `Monthly`: 12
       - `Yearly`: 3
   - **Immutable Snapshot (WORM):**
     - Pipáld be: **Enable immutable snapshots**.
     - Védelmi időtartam: `7` nap (a zsarolóvírus-támadás felismerésére általában 24-72 óra elég; a 7 nap biztonságos tartalék).
     - *Figyelem!* Az immutable snapshotokat a lejáratig **senki** (még a `root` sem) nem törölheti!
3. **Éjszakai terület-visszanyerés (Space Reclamation):**
   - **Storage Manager → Global Settings → Space Reclamation:**
   - Állíts be időzítést az éjszakai órákra (pl. `02:00 – 05:00`), hogy a törölt fájlok és lejárt pillanatfelvételek helyének felszabadítása ne terhelje a nappali AD/SMB3 I/O-t.
4. **Opcionális távoli replikáció (Disaster Recovery):**
   - Második Synology NAS esetén a **Replication** fülön állíts be titkosított replikációt a **TCP 5566** porton keresztül.

### 5.2 Hyper Backup – AD, DNS és Rendszerkonfiguráció titkosított mentése
A Snapshot **nem** menti az Active Directory adatbázist és a DNS zónafájlokat konzisztens módon! Erre a **Hyper Backup** kötelező.

1. Telepítsd a **Hyper Backup** csomagot.
2. **Create → Data backup task:**
   - **Cél:** Külső USB meghajtó (rotálva) vagy távoli Synology / S3 / WebDAV tároló.
   - **Application backup fülön kötelezően pipáld be:**
     - `Synology Directory Server`
     - `DNS Server`
   - **System Configuration:** A Hyper Backup automatikusan tartalmazza a rendszerkonfigurációt, felhasználókat, tűzfalszabályokat.
   - **Settings:**
     - Pipáld be: **Enable client-side encryption** (válassz erős jelszót, és a letöltött `.pem` helyreállító kulcsot tárold offline, jelszókezelőben!).
     - Ütemezés: Naponta éjfél után (pl. `01:00`).
     - Rotation: **Smart Recycle** (256 verzió).

---

## 6. Zero-Trust Tűzfal (Default Deny)

Navigálj ide: **Control Panel → Security → Firewall**.
A tűzfal szabályok **felülről lefelé** értékelődnek ki.

### 6.1 Szabálylista létrehozása (Sorrend számít!)

| # | Leírás | Portok / Protokoll | Forrás IP | Művelet |
| :-: | :--- | :--- | :--- | :--- |
| 1 | DSM Menedzsment + SSH | TCP `5001, 22` | `192.168.10.50` (Admin IP) | **Allow** |
| 2 | DNS | TCP/UDP `53` | `192.168.10.0/24` (Kliens subnet) | **Allow** |
| 3 | Kerberos | TCP/UDP `88, 464` | `192.168.10.0/24` | **Allow** |
| 4 | NTP Időszinkron | UDP `123` | `192.168.10.0/24` | **Allow** |
| 5 | AD / LDAP / LDAPS / GC | TCP `135, 389, 636, 3268, 3269` | `192.168.10.0/24` | **Allow** |
| 6 | AD Dinamikus RPC | TCP `49152-65535` | `192.168.10.0/24` | **Allow** |
| 7 | SMB3 (Közvetlen TCP) | TCP `445` | `192.168.10.0/24` | **Allow** |
| 8 | *(Opcionális)* Replikáció | TCP `5566` | Távoli DR NAS IP | **Allow** |
| 9 | NetBIOS tiltása (Explicit) | TCP/UDP `137-139` | `All` | **Deny** |
| 10 | **Default Deny** | `All` | `All` | **Deny** |

### 6.2 Aktiválási tipp (Ne zárd ki magad!)
1. Először hozd létre az 1-es szabályt az aktuális admin géped IP-jével.
2. Pipáld be a **Enable firewall** opciót és kattints az **Apply**-ra.
3. Ellenőrizd, hogy a DSM továbbra is elérhető-e, majd egy **nem admin** IP-ről próbálj SSH-zni (`22`) – el kell dobnia.

---

## 7. Napi és havi üzemeltetési ellenőrzőlista (Profi rutin)

### Napi / Automatikus ellenőrzések
- **Control Panel → Notification:** Állíts be e-mail értesítést minden `Warning` és `Error` eseményre (Hyper Backup siker/hiba, Snapshot hiba, SMART hiba, Auto Block események).
- Ellenőrizd a **Log Center → Transfer Logs** bejegyzéseit gyanús fájltörlésekre.

### Havi egészségügyi ellenőrzés (SSH parancsok a NAS-on)
```bash
# 1. AD adatbázis integritás ellenőrzése
samba-tool dbcheck

# 2. AD replikációs és kiszolgáló állapot
samba-tool domain info 127.0.0.1

# 3. Aktív SMB3 kapcsolatok és titkosítás ellenőrzése
smbstatus -b

# 4. Btrfs kötet és pillanatfelvételek gyors áttekintése
btrfs filesystem df /volume1
```

### Féléves katasztrófa-teszt (DR Drill)
- Legalább félévente **próbálj meg visszaállítani** egy tesztfájlt a `homes` mappából egy Snapshotból, és ellenőrizd a Hyper Backup **Integrity Check** eredményét (a Hyper Backup feladatban a *Backup Integrity Check* gombbal).