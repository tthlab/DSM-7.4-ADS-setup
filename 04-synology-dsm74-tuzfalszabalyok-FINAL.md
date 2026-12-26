# Synology DSM 7.4 Tűzfalszabályok (Active Directory + SMB3 + Kubuntu 26.04 LTS Kliensek)

Ez a dokumentum a **Synology DSM 7.4** alapú, önálló tartományvezérlőként (*Synology Directory Server*) és SMB3 fájlszerverként működő NAS tűzfalkonfigurációját tartalmazza, kifejezetten a **20 darab Kubuntu 26.04 LTS kliensből** álló hálózathoz szabva.

---

## 1. Alapelvek és hálózati felosztás

A biztonságos működéshez a tűzfalat **"Alapértelmezett tiltás" (Default Deny)** elven állítjuk be: csak azokat a portokat engedélyezzük, amelyeket a Kubuntu kliensek, a rendszergazdai gépek vagy a mentési/replikációs szerver ténylegesen használnak, minden mást eldobunk.

### Referencia IP-tartományok (Helyettesítsd a sajátoddal!)
*   **Belső LAN alhálózat (20 Kubuntu kliens + NAS):** `192.168.10.0/24` (vagy konkrét IP-tartomány, pl. `192.168.10.50` – `192.168.10.70`)
*   **Rendszergazdai menedzsment IP (DSM webes felület / SSH):** `192.168.10.5` (vagy a rendszergazdai alhálózat)
*   **Másodlagos NAS (Snapshot Replication / Hyper Backup cél):** `192.168.10.20` *(ha van)*

---

## 2. Szükséges portok áttekintése (Csak Linux/Kubuntu kliensekhez)

Mivel **nincsenek Windows kliensek**, a régi NetBIOS (`137–139`) portokra nincs szükség – az SMB3 (`TCP 445`) és a DNS/Kerberos/LDAP tökéletesen működik nélkülük.

| Szolgáltatás | Port(ok) | Protokoll | Forrás IP | Cél / Funkció |
| :--- | :--- | :--- | :--- | :--- |
| **DNS (AD névfeloldás + dyndns)** | `53` | TCP / UDP | `192.168.10.0/24` | Tartományi SRV rekordok és kliens DNS frissítés |
| **Kerberos hitelesítés** | `88`, `464` | TCP / UDP | `192.168.10.0/24` | TGT jegyek, SMB hitelesítés és jelszócsere |
| **NTP (Chrony időszinkron)** | `123` | UDP | `192.168.10.0/24` | Pontos idő szinkronizálása a Kerberoshoz |
| **RPC Endpoint Mapper** | `135` | TCP | `192.168.10.0/24` | Tartományba léptetés (`realm join` / `adcli`) |
| **LDAP és Global Catalog** | `389`, `3268` | TCP / UDP | `192.168.10.0/24` | SSSD felhasználó- és csoportlekérdezések |
| **LDAPS és GC SSL** | `636`, `3269` | TCP | `192.168.10.0/24` | Titkosított LDAP kapcsolatok |
| **SMB3 Fájlmegosztás** | `445` | TCP | `192.168.10.0/24` | `pam_mount` (Home + Közös mappák, `sec=krb5`) |
| **AD Dinamikus RPC portok** | `49152–65535` | TCP | `192.168.10.0/24` | Tartományba léptetés és gépfiók-karbantartás |
| **DSM Menedzsment (HTTPS)** | `5001` | TCP | Rendszergazda IP | Webes felület elérése (csak admin gépnek!) |
| **SSH (opcionális)** | `22` | TCP | Rendszergazda IP | Csak hibakereséshez, élesben ajánlott tiltani |
| **Snapshot Replication** | `5566` | TCP | Másodlagos NAS IP | Távoli pillanatfelvétel-replikáció *(ha van)* |
| **Hyper Backup Vault** | `6281` | TCP | Másodlagos NAS IP | Távoli mentés *(ha van)* |

---

## 3. Lépésről lépésre: Beállítás a Synology DSM 7.4 felületén

### 3.1. Tűzfal bekapcsolása és alapbeállítások
1. Nyisd meg: **Vezérlőpult > Biztonság > Tűzfal**.
2. Pipáld be a **Tűzfal engedélyezése** opciót.
3. Kattints a **Tűzfalprofil** mellett a **Szabályok szerkesztése** gombra.
4. A jobb felső sarokban válaszd ki a **Minden csatoló** (vagy a konkrét LAN hálózati kártya, pl. `LAN 1`) nézetet.
5. **Fontos:** Az ablak legalján az **Alapértelmezett művelet** legyen **Megtagadás (Deny)**! *(Csak azután állítsd át Megtagadásra, miután felvetted a saját rendszergazdai géped elérését az 1. szabályba, különben kizárod magad a DSM felületről!)*

### 3.2. Szabályok létrehozása (Szigorú sorrendben!)
A Synology tűzfal **fentről lefelé** értékeli ki a szabályokat; az első illeszkedő szabály érvényesül.

#### 1. szabály: Rendszergazdai menedzsment (DSM HTTPS + SSH)
*   **Portok:** Válassz a beépített alkalmazások listájából: `Management UI (5000, 5001)` (vagy egyéni portként csak a `5001` TCP-t, valamint igény szerint a `22` TCP-t).
*   **Forrás IP:** **Specifikus IP** -> add meg a rendszergazdai munkaállomásod statikus IP-címét (pl. `192.168.10.5`).
*   **Művelet:** **Engedélyezés (Allow)**.
*   *Miért jó?* A 20 Kubuntu kliens felhasználói még a DSM bejelentkező oldalát sem érik el a böngészőből, így nem tudnak próbálkozni a webes felületen.

#### 2. szabály: Active Directory + DNS + NTP + SMB3 a Kubuntu klienseknek
*   **Portok:** Válassz a beépített alkalmazások listájából, vagy adj meg egyéni portokat:
    *   Beépített alkalmazásokból pipáld ki:
        *   `Synology Directory Server` (automatikusan lefedi az `53`, `88`, `135`, `389`, `445`, `464`, `636`, `3268`, `3269` és `49152-65535` portokat)
        *   `DNS Server` (`53` TCP/UDP)
        *   `Windows fájlszerver` / `SMB` (`445` TCP)
    *   Egyéni portként add hozzá:
        *   `123` (UDP) – a `chrony` NTP időszinkronizációhoz.
*   **Forrás IP:** **Alhálózat** -> `192.168.10.0` / `255.255.255.0` (vagy szűkebb IP-tartomány, pl. `192.168.10.50` – `192.168.10.70`).
*   **Művelet:** **Engedélyezés (Allow)**.

#### 3. szabály: Távoli mentés és replikáció (Opcionális – ha van második NAS)
*   **Portok:** Egyéni portok -> `5566` (TCP – Snapshot Replication), `6281` (TCP – Hyper Backup Vault).
*   **Forrás IP:** **Specifikus IP** -> a másodlagos Synology NAS IP-címe (pl. `192.168.10.20`).
*   **Művelet:** **Engedélyezés (Allow)**.

#### 4. szabály: Minden más forgalom tiltása (Záró szabály)
*   **Portok:** **Mind (All)**
*   **Forrás IP:** **Mind (All)**
*   **Művelet:** **Megtagadás (Deny)**.

6. Kattints az **OK** gombra, majd a főablakban az **Alkalmaz** gombra.

---

## 4. Kiegészítő hálózati védelem a DSM 7.4-ben

1. **Automatikus blokkolás (Auto Block):**
   * Nyisd meg: **Vezérlőpult > Biztonság > Védelem > Automatikus blokkolás**.
   * Engedélyezd (pl. `5` sikertelen próbálkozás `10` percen belül), és az **Engedélyezési/tiltási lista** alatt add hozzá a saját rendszergazdai IP-címedet (`192.168.10.5`) az **Engedélyezési listához**, hogy tesztelés közben véletlenül se zárd ki magad.
2. **DoS-védelem engedélyezése:**
   * Nyisd meg: **Vezérlőpult > Biztonság > Védelem > DoS-védelem**, és pipáld be a **DoS-védelem engedélyezése** opciót a hálózati csatolón.
3. **Nem használt szolgáltatások leállítása:**
   * **Vezérlőpult > Fájlszolgáltatások:** Győződj meg róla, hogy az **AFP**, **NFS** (ha nem használod), **FTP**, **WebDAV** és **Rsync** szolgáltatások ki vannak kapcsolva, ha csak SMB3-at használsz.
   * **Vezérlőpult > Terminál és SNMP:** Kapcsold ki a **Telnet** szolgáltatást, és az **SSH** is csak akkor legyen aktív, ha épp karbantartást végzel.
4. **Külső NTP frissítés a NAS-ról az internet felé:**
   * Mivel a Synology tűzfal alapértelmezetten csak a **bejövő (Incoming)** kapcsolatokat szűri, a NAS saját külső NTP szinkronizációja (`UDP 123` kifelé) és a DSM frissítések letöltése (`HTTPS 443` kifelé) akadálytalanul működni fog. *(Ha a hálózati routeren/tűzfalon kifelé is szűröd a NAS forgalmát, engedélyezd a NAS IP-címéről kimenő `UDP 123` és `TCP 443` portokat.)*
