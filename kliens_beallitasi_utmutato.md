# Kubuntu 26.04 LTS kliens csatlakoztatása Synology DSM 7.4 Active Directory tartományhoz

**Oktatóanyag rendszergazdáknak – lépésről lépésre, magyarázattal**

Verzió: 1.0
Érintett rendszerek: Synology NAS DSM 7.4 (Directory Server / AD DS), Kubuntu 26.04 LTS kliens
Eredeti automatizálás: `03-setup-kubuntu-synology-ad-FINAL.sh` (v2)

---

## 0. Az anyag célja és használata

Ez az anyag azt mutatja be, hogyan léptessünk egy Kubuntu munkaállomást Synology NAS-on futó Active Directory tartományba, és hogyan állítsuk be hozzá a home mappát, a közös megosztásokat és a rendszergazdai jogosultságokat. Nem egyetlen, gépi futtatásra szánt scriptet, hanem **megértésen alapuló, reprodukálható lépéssort** ad. Minden lépésnél leírjuk:

- **mit** csinálunk,
- **miért** csináljuk,
- **hogyan** csináljuk (parancs vagy grafikus lépés),
- **hogyan ellenőrizzük**, hogy sikerült.

Az anyag végén található ellenőrzőlista és hibaelhárítási táblázat. Javasolt módszer: az anyagot végig olvasni, majd **egy tesztgépen** végigcsinálni, és csak utána éles gépen alkalmazni.

### 0.1 Előfeltételek

| Követelmény | Részletek |
|---|---|
| Kliens OS | Kubuntu 26.04 LTS, frissen telepítve vagy frissítve |
| Jogosultság | Helyi `sudo` jog a kliensen; tartományi rendszergazdai fiók (példánkban `Administrator`) a csatlakozáshoz |
| NAS | Synology DSM 7.4, az AD DS / Directory Server csomag telepítve és tartományvezérlőként működik |
| NAS megosztások | `home` (kvótával), `kozos`, `penzugy` – a megfelelő jogosultságokkal |
| AD csoportok | A csoport(ok), amelyek a megosztásokhoz és a sudo-hoz kellenek (példánkban `penzugy_csoport`, `linux_admins`) |
| Hálózat | A kliens és a NAS között nincs tűzfal, amely a DNS, Kerberos, LDAP, NTP és SMB forgalmat blokkolja |

### 0.2 Figyelmeztetések (olvasd el először!)

> **⚠️ Ne futtasd távolról, éles gépen, ismeretlen beállításokkal!** Ha SSH-n keresztül dolgozol a gépen, a tűzfal-beállítások hibás sorrendje kizárhat a gépből. Mindig legyen helyi (konzolos) hozzáférés, vagy tartsd nyitva a másodlagos SSH-munkamenetet.

> **⚠️ A tartományi jelszavak bizalmas adatok.** Ne írd be őket parancssorba, shell-előzményekbe vagy dokumentumba. A `realm join` és a `kinit` parancsok kérik a jelszót.

> **⚠️ A `.local` végződésű tartománynév kompatibilitási kockázatot hordoz.** Linuxon az Avahi/mDNS a `.local` végződést helyi hálózati névfeloldásra használhatja, ez zavart okozhat a DNS-feloldásban. Az anyag példáiban a `tartomany.local` nevet használjuk, mert ez szerepel az eredeti scriptben. Új, éles környezetben érdemes a tartományt olyan névvel létrehozni, amely nem `.local` végű (például egy saját, publikus DNS-zónából származó, de a belső hálózaton feloldott névtérrel). Ha már működő tartomány van, ezt ne változtasd meg.

---

## 1. Alapfogalmak – mit kell tudni a működés megértéséhez

Mielőtt bármit beállítanánk, érdemes áttekinteni, mely komponensek milyen szerepet töltenek be. Ha ezek ismertek, a hibaelhárítás is gyorsabb lesz.

| Fogalom | Mit jelent a gyakorlatban |
|---|---|
| **Active Directory (AD)** | Központi azonosítási adatbázis: felhasználók, csoportok, gépek. A Synology DSM 7.4 AD DS csomagja ezt biztosítja. |
| **Tartomány (domain)** | Az AD által kezelt logikai egység, példánkban `tartomany.local`. |
| **Kerberos realm** | A Kerberos-hitelesítés névtere. Hagyományosan a tartomány nevének nagybetűs változata: `TARTOMANY.LOCAL`. |
| **DNS** | A névfeloldás. A kliensnek a tartomány neveit (különösen a NAS nevét és a tartományvezérlő SRV-rekordjait) fel kell tudnia oldani. Ez a leggyakoribb hibaforrás. |
| **NTP / chrony** | Időszinkron. A Kerberos ~5 perces időeltérés felett megtagadja a hitelesítést. Ezért a kliens óráját a NAS-hoz kell igazítani. |
| **realmd** | Egy segédeszköz, amely a tartományba léptetést egyszerűsíti (`realm join`). |
| **adcli** | A tartományi gépfiók létrehozásáért és a keytab-kezelésért felelős eszköz. |
| **SSSD** | A tartományi felhasználók és csoportok lekérdezését, a hitelesítést és a gyorsítótárazást végzi. Ez „látja” az AD-felhasználókat a Linux-rendszerben. |
| **NSS / PAM** | A Linux rendszer szintű névfeloldó (NSS) és azonosítási (PAM) rétege. Az SSSD ezekbe kapcsolódik be. |
| **pam_mkhomedir** | Az első bejelentkezéskor automatikusan létrehozza a felhasználó helyi home könyvtárának vázát. |
| **pam_mount** | Bejelentkezéskor csatolja (mountolja) a hálózati megosztásokat a felhasználó számára. |
| **CIFS/SMB + Kerberos (`sec=krb5`)** | A megosztások jelszó helyett a Kerberos-jegyet használják a hitelesítéshez. Ezért fontos a működő `klist`. |
| **sudo és AD-csoport** | Az AD-csoport tagjai helyi rendszergazdai jogot kaphatnak a `sudoers` fájlon keresztül. |

### 1.1 A bejelentkezés logikai sorrendje

Érdemes ezt a sorrendet fejben tartani, mert a hibák többsége ebből következik:

1. A kliens **DNS-en** feloldja a tartomány nevét és a NAS-t.
2. A kliens **időt szinkronizál** a NAS-szal (chrony).
3. A felhasználó jelszavát az SSSD a **tartományvezérlőnek** (NAS) küldi, Kerberos-jegyet kér.
4. Sikeres hitelesítés után az SSSD **kiolvassa** a felhasználó azonosítóit, csoporttagságait.
5. A **pam_mkhomedir** létrehozza a helyi home-vázat, ha kell.
6. A **pam_mount** csatolja a NAS-megosztásokat, a Kerberos-jegy alapján.
7. A **profile.d** script átirányítja az XDG mappákat a kvótázott tárhelyre.

---

## 2. Példahálózat – a teljes anyag ezen keresztül értelmezendő

Az alábbi értékek **példák**. Az anyag minden helyen ezeket használja, de a saját környezetedben a valós értékeket kell behelyettesíteni. Ha az eredeti scriptet használtad, az ottani változók ugyanezek.

> **Példa-IP-tartomány:** `192.168.10.0/24` (ez egy privát hálózati tartomány; 254 használható cím, a `.1` általában az útválasztó).

| Szerepkör | Példa FQDN | Példa IP-cím | Megjegyzés |
|---|---|---|---|
| Synology NAS (AD DS, DNS, Kerberos, NTP, SMB) | `nas.tartomany.local` | `192.168.10.10` | Ez a tartomány fő szervere |
| Rendszergazdai munkaállomás | – | `192.168.10.5` | Innen engedélyezzük az SSH-t |
| Kubuntu kliens (példa) | `kubu01.tartomany.local` | `192.168.10.51` | Az a gép, amelyet most beállítunk |
| Tartomány neve (DNS-zóna) | `tartomany.local` | – | Ennek a zónának a DNS-szerver a NAS |
| Kerberos realm | `TARTOMANY.LOCAL` | – | A tartomány nevének nagybetűs formája |
| Közös megosztás | `kozos` | – | Mindenki eléri |
| Csoportmegosztás | `penzugy` | – | Csak a `penzugy_csoport` tagjainak |
| Felhasználó (példa) | `kiss.anna` (`kissa`) | – | Teszt-AD-fiók |

**Miért fontos ez a táblázat?** Mert az egész beállítás azon múlik, hogy minden név és IP-cím egyezzen. Egy elgépelés (pl. `nas.tartomany.hu` a `tartomany.local` helyett) az összes későbbi lépést elrontja.

---

## 3. Hálózati beállítások a kliensen

A kliensnek **a NAS-t kell használnia DNS-szerverként**, mert a tartomány DNS-zónáját a Synology DNS-szolgáltatása tartja nyilván. A tartomány szolgáltatás-rekordjait (SRV) is a NAS publikálja. Ha a kliens más DNS-t használ (például a router vagy a szolgáltató DNS-ét), a tartományi csatlakozás el fog akadni.

### 3.1 Miért a DNS a leggyakoribb hibaforrás?

Az Active Directory nem IP-címekkel dolgozik, hanem névvel. A kliens például ezeket a neveket keresi:

- `_ldap._tcp.dc._msdcs.tartomany.local` (tartományvezérlő-keresés),
- `_kerberos._tcp.tartomany.local` (Kerberos KDC-keresés),
- `nas.tartomany.local` (a NAS-t tartalmazó megosztások elérése).

Ha ezek nem oldódnak fel, a `realm join` nem tudja megtalálni a tartományvezérlőt, a Kerberos nem tud jegyet kiadni, és a megosztások sem csatolódnak.

### 3.2 A DNS-beállítás ellenőrzése a jelenlegi állapotban

Kubuntu alatt a névfeloldást általában a **systemd-resolved** végzi. Ezt így nézzük meg:

```bash
resolvectl status
```

Keresd a kimenetben a hálózati interfészedet (pl. `Link 2 (enp3s0)`), és nézd meg a `Current DNS Server` sort. Ha itt nem a `192.168.10.10` szerepel, a beállítást módosítani kell.

Egy egyszerű teszt a feloldásra:

```bash
getent hosts nas.tartomany.local
```

Ha kiírja a `192.168.10.10` címet, rendben vagy. Ha nem ad eredményt, a DNS nincs rendben.

A tartomány SRV-rekordjának ellenőrzése (a `dnsutils` csomag kell hozzá, amelyet a script telepít):

```bash
dig @192.168.10.10 _ldap._tcp.dc._msdcs.tartomany.local SRV +short
```

Ha egy vagy több sort kapsz vissza, a tartományvezérlő-keresés működik.

### 3.3 A DNS beállítása NetworkManagerrel (grafikus és parancssori módszer)

A Kubuntu asztali változata a NetworkManagert használja.

**Grafikus módszer:**

1. Nyisd meg a **Beállítások → Hálózat** menüt.
2. Válaszd ki a kábeles vagy Wi-Fi kapcsolatot, majd kattints a fogaskerékre.
3. Az **IPv4** fülön állítsd a *Módszer* értékét **Manuális** vagy **Automatikus (csak a címek)** értékre, ha a címet DHCP adja, de a DNS-t kézzel állítod be.
4. A *DNS-szerverek* mezőbe írd: `192.168.10.10`
5. A *Keresési domainek* mezőbe írd: `tartomany.local`
6. Állítsd be, hogy a DHCP által küldött DNS-t figyelmen kívül hagyja (ha van ilyen opció), különben a router DNS-e felülírja a beállítást.
7. Mentsd, majd kapcsold ki-be a kapcsolatot.

**Parancssori módszer:**

Először azonosítsd a kapcsolat nevét:

```bash
nmcli con show
```

Ezután (a `Wired connection 1` helyére a saját kapcsolatneved kerül):

```bash
sudo nmcli con mod "Wired connection 1" ipv4.dns "192.168.10.10"
sudo nmcli con mod "Wired connection 1" ipv4.dns-search "tartomany.local"
sudo nmcli con mod "Wired connection 1" ipv4.ignore-auto-dns yes
sudo nmcli con up "Wired connection 1"
```

**Mit csinálnak ezek?**

- Az `ipv4.dns` a DNS-szervert állítja be.
- Az `ipv4.dns-search` azt mondja meg, hogy a rövid neveket (pl. `nas`) a rendszer melyik domainhez egészítse ki. Így a `nas` név is működik, nem csak a teljes `nas.tartomany.local`.
- Az `ipv4.ignore-auto-dns yes` megakadályozza, hogy a DHCP felülírja a kézzel beállított DNS-t.

**Ellenőrzés:**

```bash
resolvectl status
getent hosts nas
getent hosts nas.tartomany.local
```

Mindkét `getent` parancsnak a NAS címét kell visszaadnia.

### 3.4 Ha a DNS nem oldja fel a neveket: a hosts fájl

Van olyan helyzet, amikor a DNS még nem áll rendelkezésre (pl. a NAS-t éppen állítod be, vagy a DNS-zóna még nincs kész), vagy a teszteléshez gyors, átmeneti megoldás kell. Ilyenkor a **hosts fájl** kézi névfeloldást ad: a rendszer először ebben nézi meg a neveket.

**Fontos:** a hosts fájl **nem helyettesíti** a DNS-t tartósan. Ha egy szerver IP-címe megváltozik, a hosts fájl nem frissül magától, és egy csendes hiba lesz belőle. Csak áthidaló megoldásként vagy kisméretű, statikus környezetben használd.

#### 3.4.1 A hosts fájl szerkezete

Minden sor egy bejegyzés, a formátum:

```
<IP-cím>    <teljes név (FQDN)>    <rövid név>    [további aliasok]
```

- Az IP-cím és a nevek között bármennyi szóköz vagy tabulátor állhat.
- A `#` karakter utáni rész megjegyzés.
- A sorrend számít: az első egyező bejegyzés nyer.

Példa (a mi példahálózatunkra):

```
# --- Tartomány: tartomany.local (példa) ---
192.168.10.10    nas.tartomany.local    nas
192.168.10.10    tartomany.local        tartomany
```

Egy gép a tartományvezérlő nevét is megadhatja, ha a NAS a DC is egyben. A példában a tartomány neve a NAS-ra mutat, mert a Synology AD DS ezt a szerepkört tölti be.

#### 3.4.2 Hosts fájl szerkesztése Linuxon (kliens)

A fájl helye: `/etc/hosts`. Szerkesztése rendszergazdai joggal:

```bash
sudo nano /etc/hosts
```

Add hozzá a fenti sorokat a fájl **végéhez**, az eredeti `127.0.0.1` és `::1` sorokat ne töröld.

**Ellenőrzés:**

```bash
getent hosts nas.tartomany.local
```

Ha a rendszer a hosts fájlt használja, ez a NAS címét adja vissza. Ha a DNS-t is beállítottad, a hosts bejegyzés előnyt élvez, mert a Linux alapértelmezett `nsswitch.conf` sorrendje szerint a `files` (hosts) a `dns` előtt áll. Ezt így lehet megnézni:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

A kimenetnek valami ilyesmit kell mutatnia: `hosts: files mdns4_minimal [NOTFOUND=return] dns`. Ha a `files` nincs az első helyen, a hosts fájl nem érvényesül.

#### 3.4.3 Hosts fájl szerkesztése Windows rendszergazdai gépen

Ha a tartományt Windowsról is kezeled (pl. a Synology DSM-webfelületet a munkaállomásról nyitod meg, vagy RSAT-tal kezelsz AD-t), a Windows hosts fájlja a következő helyen van:

```
C:\Windows\System32\drivers\etc\hosts
```

1. Nyisd meg a **Jegyzettömböt rendszergazdaként** (Start → Jegyzettömb → jobb klikk → *Futtatás rendszergazdaként*).
2. **Fájl → Megnyitás**, majd a fájltípust állítsd *Minden fájl* értékre, és navigálj a fenti útvonalra.
3. Add hozzá ugyanazokat a sorokat, mint Linuxon, majd mentsd.
4. A gyorsítótár ürítése:

```
ipconfig /flushdns
```

5. Teszt (PowerShell vagy Parancssor):

```
ping nas.tartomany.local
```

A válasznak a `192.168.10.10` címről kell érkeznie.

#### 3.4.4 Mikor ne használj hosts bejegyzést?

- Ha a DNS-zóna már rendben van, ne másold le az IP-címeket kézzel.
- Ha a NAS IP-címe dinamikus, a bejegyzés gyorsan elavul.
- Ha több gépen kell karbantartani, az nehezen követhető. Ilyenkor a DNS-t kell rendbe tenni.

### 3.5 Időszinkron előkészítése

A Kerberos hitelesítés szigorú időtűrése miatt a kliens óráját a NAS-hoz kell igazítani. Ezt a 4.1 pontban állítjuk be, de először érdemes ellenőrizni, hogy a NAS elérhető-e a kliensről:

```bash
ping -c 3 192.168.10.10
```

### 3.6 Kapcsolatellenőrző lista a hálózatra

Mielőtt tovább lépsz, minden pontnak teljesülnie kell:

- [ ] `ping 192.168.10.10` sikeres
- [ ] `getent hosts nas.tartomany.local` a `192.168.10.10` címet adja
- [ ] `dig @192.168.10.10 _ldap._tcp.dc._msdcs.tartomany.local SRV +short` ad vissza sort
- [ ] A kliens **NAS** DNS-szervert használ (`resolvectl status`)
- [ ] A tűzfalak nem blokkolják a 53 (DNS), 88 (Kerberos), 389/636 (LDAP), 123 (NTP), 445 (SMB) portokat a kliens és a NAS között

---

## 4. Az előkészítés lépései: csomagok és alapbeállítások

### 4.1 Csomagok telepítése

Frissítsd a csomaglistát, majd telepítsd a szükséges csomagokat. Az eredeti script ezt egy lépésben, nem-interaktívan végzi. Kézzel így csináld:

```bash
sudo apt-get update
sudo apt-get install -y chrony realmd sssd sssd-tools libnss-sss libpam-sss \
  adcli samba-common-bin oddjob oddjob-mkhomedir packagekit krb5-user \
  libpam-mount cifs-utils keyutils dnsutils ufw unattended-upgrades
```

**Mire valók?**

| Csomag | Feladat |
|---|---|
| `chrony` | Időszinkron a NAS-szal |
| `realmd` | A tartományi csatlakozás vezérlése |
| `sssd`, `sssd-tools`, `libnss-sss`, `libpam-sss` | Az AD-felhasználók és csoportok kezelése, hitelesítés |
| `adcli` | A gépfiók létrehozása a tartományban |
| `samba-common-bin` | Közös segédprogramok (pl. `net`) |
| `oddjob`, `oddjob-mkhomedir` | A home-mappák automatikus létrehozása |
| `packagekit` | A realmd számára szükséges háttérszolgáltatás |
| `krb5-user` | Kerberos kliens eszközök (`kinit`, `klist`) |
| `libpam-mount`, `cifs-utils` | A hálózati megosztások csatolása |
| `keyutils` | A Kerberos-jegyek kezelése a kernelben |
| `dnsutils` | `dig` a DNS-ellenőrzéshez |
| `ufw` | Tűzfal |
| `unattended-upgrades` | Automatikus biztonsági frissítések |

### 4.2 A Kerberos alapértelmezett beállításainak előre megadása

A `krb5-user` telepítésekor a rendszer rákérdez a Kerberos-tartományra. Ezt nem akarjuk kézzel válaszolni, ezért a válaszokat előre megadjuk. Ez csak akkor szükséges, ha a `krb5-user` telepítése interaktív kérdést ad. A script így oldja meg:

```bash
echo "krb5-config krb5-config/default_realm string TARTOMANY.LOCAL" | sudo debconf-set-selections
echo "krb5-config krb5-config/kerberos_servers string nas.tartomany.local" | sudo debconf-set-selections
echo "krb5-config krb5-config/admin_server string nas.tartomany.local" | sudo debconf-set-selections
```

Ezeket a `apt-get install` **előtt** kell futtatni.

---

## 5. Lépés: Időszinkron (chrony)

### 5.1 Mit csinálunk és miért?

A Kerberos jegyek időbélyeget tartalmaznak. Ha a kliens órája több mint kb. 5 perccel eltér a tartományvezérlőétől, a hitelesítés elutasításra kerül (`Clock skew too great`). A chrony az órát folyamatosan a NAS-hoz igazítja.

### 5.2 A beállítás

Hozz létre egy külön konfigurációs fájlt. Ubuntu alatt a `/etc/chrony/conf.d/` mappa a chrony fő konfigurációjából beolvasódik, így az alap `chrony.conf` nem kell módosítani:

```bash
sudo mkdir -p /etc/chrony/conf.d
sudo nano /etc/chrony/conf.d/synology-ad.conf
```

Tartalma:

```
# Synology AD tartományvezérlő mint elsődleges NTP-forrás
server 192.168.10.10 iburst prefer

# Ha az óraeltérés nagyobb mint 1 másodperc, az első 3 frissítéskor ugrással javítja
makestep 1.0 3
```

**Mit jelent a sorok?**

- `server 192.168.10.10` – a NAS a időforrás.
- `iburst` – indításkor gyorsan, több csomaggal próbálkozik, így gyorsabban szinkronizál.
- `prefer` – ezt a forrást részesíti előnyben, ha több is van.
- `makestep 1.0 3` – ha az eltérés nagyobb mint 1 másodperc, az első 3 szinkronizáláskor azonnal beállítja az órát (nem lassan „csúsztatja”).

### 5.3 Szolgáltatás indítása és ellenőrzés

```bash
sudo systemctl enable --now chrony
sudo systemctl restart chrony
sudo chronyc makestep
```

Ellenőrzés:

```bash
chronyc sources -v
chronyc tracking
```

**Mit kell látni?**

- A `chronyc sources -v` kimenetében a `192.168.10.10` sor elején `^*` jel (vagy legalább `^+`) álljon: ez azt jelenti, hogy a rendszer használja a forrást.
- A `chronyc tracking` kimenetében az `System time` értéke legyen néhány milliszekundum vagy kevesebb.

Ha a `^?` jel látszik, a NAS nem válaszol: ellenőrizd a hálózatot és a NAS-on az NTP-beállítást (DSM → Vezérlőpult → Dátum és idő).

---

## 6. Lépés: Kerberos konfiguráció

### 6.1 Mit csinálunk és miért?

A `/etc/krb5.conf` fájl mondja meg a Kerberos kliensnek, melyik a tartomány (realm), melyik KDC (kulcselosztó) szerver adja ki a jegyeket, és hogyan oldja fel a neveket.

### 6.2 A fájl szerkezete

Mentsd el a meglévő fájlt biztonsági másolatként, majd szerkeszd:

```bash
[ -f /etc/krb5.conf ] && sudo cp /etc/krb5.conf "/etc/krb5.conf.bak.$(date +%F_%H%M%S)"
sudo nano /etc/krb5.conf
```

Tartalma:

```
[libdefaults]
    default_realm = TARTOMANY.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = true
    ticket_lifetime = 24h
    renew_lifetime = 7d
    forwardable = true
    rdns = false
    default_ccache_name = FILE:/tmp/krb5cc_%{uid}

[realms]
    TARTOMANY.LOCAL = {
        kdc = nas.tartomany.local
        admin_server = nas.tartomany.local
    }

[domain_realm]
    .tartomany.local = TARTOMANY.LOCAL
    tartomany.local = TARTOMANY.LOCAL
```

### 6.3 A beállítások magyarázata

| Beállítás | Jelentés |
|---|---|
| `default_realm` | Alapértelmezett Kerberos-tartomány. **Nagybetűs!** |
| `dns_lookup_realm = false` | Nem keresi a tartományt DNS TXT-rekordból (a mi környezetünkben ezt kézzel adjuk meg) |
| `dns_lookup_kdc = true` | A KDC-t DNS SRV-rekordból keresi – a NAS publikálja |
| `ticket_lifetime = 24h` | A jegy 24 óráig érvényes |
| `renew_lifetime = 7d` | A jegy 7 napig megújítható újra bejelentkezés nélkül |
| `forwardable = true` | A jegy továbbítható (a megosztás-csatolásnál ez kell) |
| `rdns = false` | Nem fordít visszafelé DNS-névvel – csökkenti a hibás névfeloldás kockázatát |
| `default_ccache_name = FILE:/tmp/krb5cc_%{uid}` | A jegyeket fájlban tárolja, felhasználónként külön, a `/tmp`-ben |
| `[realms]` | A tartomány KDC-jének és admin szerverének megadása |
| `[domain_realm]` | Megmondja, melyik DNS-névtér melyik Kerberos-tartományhoz tartozik |

### 6.4 Ellenőrzés

Kerberos-jegy kérés (a tartományi felhasználó jelszavát kéri):

```bash
kinit kiss.anna@TARTOMANY.LOCAL
klist
```

A `klist` kimenetében látnod kell a `krbtgt/TARTOMANY.LOCAL@TARTOMANY.LOCAL` jegyet. Ha `kinit` hibát ad:

- `Clock skew too great` → időszinkron hiba (lásd 5. fejezet),
- `Cannot find KDC for realm` → DNS vagy `krb5.conf` hiba,
- `Preauthentication failed` → rossz jelszó.

A jegyet töröld le, ha már nincs rá szükség:

```bash
kdestroy
```

---

## 7. Lépés: Tartományba léptetés (realm join)

### 7.1 Mit csinálunk és miért?

A `realm join` létrehoz egy **gépfiókot** az AD-ban (a gép is „felhasználóként” szerepel a tartományban), és elmenti a gép kulcsát a kliensen. Ez a gépfiók teszi lehetővé, hogy a gép a saját nevében kommunikáljon a tartományvezérlővel.

### 7.2 Előfeltételek ellenőrzése

Mielőtt futtatod, győződj meg róla, hogy:

- [ ] A DNS és az időszinkron rendben van (3. és 5. fejezet),
- [ ] A `krb5.conf` be van állítva (6. fejezet),
- [ ] Ismered a tartományi rendszergazda (`Administrator`) jelszavát,
- [ ] A gép nevét a DSM-ben és az AD-ban nem használja más gép.

### 7.3 A csatlakozás

```bash
sudo realm join --user=Administrator tartomany.local
```

A rendszer bekéri a rendszergazdai jelszót. Ha sikerül, nincs kimenet vagy egy rövid összefoglaló lesz.

**Mit csinál a háttérben?**

1. Csatlakozik a tartományvezérlőhöz (NAS).
2. Az `adcli` segítségével létrehoz egy gépfiókot az AD-ban.
3. Elmenti a gép Kerberos-kulcsát `/etc/krb5.keytab` fájlba.
4. Létrehoz egy alapértelmezett `sssd.conf` fájlt, amelyet a következő lépésben felülírunk.

### 7.4 Ellenőrzés

```bash
realm list
```

Kimenetben látnod kell a `tartomany.local` nevet, a `configured: kerberos-member` sort, és az `login-formats` alatt a felhasználói formátumokat.

Ha a `realm list` nem mutatja a tartományt, a csatlakozás nem sikerült. Nézd meg a naplót:

```bash
sudo journalctl -u sssd --since "10 minutes ago"
```

A gépfiókot a DSM-ben is ellenőrizheted: **Directory Server → Számítógépek** (vagy az AD-kezelő felületen, a gép nevével).

---

## 8. Lépés: SSSD konfiguráció finomhangolása

### 8.1 Mit csinálunk és miért?

A `realm join` alapértelmezett SSSD-konfigurációt hoz létre. Ez működik, de nem felel meg a környezet igényeinek: nem tölti be a megjelenítendő nevet (displayName), nem tárol gyorsítótárat, nem kezeli a Synology-specifikus GPO-viselkedést. Ezért kézzel írjuk felül.

### 8.2 Biztonsági mentés és szerkesztés

```bash
sudo cp /etc/sssd/sssd.conf "/etc/sssd/sssd.conf.bak.$(date +%F_%H%M%S)"
sudo nano /etc/sssd/sssd.conf
```

Tartalma:

```
[sssd]
domains = tartomany.local
config_file_version = 2
services = nss, pam, ssh

[nss]
memcache_timeout = 300

[domain/tartomany.local]
ad_domain = tartomany.local
krb5_realm = TARTOMANY.LOCAL
realmd_tags = manages-system joined-with-adcli
id_provider = ad
auth_provider = ad
access_provider = ad
chpass_provider = ad
sudo_provider = none

# Név- és megjelenítési beállítások
use_fully_qualified_names = False
fallback_homedir = /home/%u
default_shell = /bin/bash
ldap_user_name = sAMAccountName
ldap_group_name = sAMAccountName
ldap_user_gecos = displayName

# Gyorsítótár és offline működés
cache_credentials = True
krb5_store_password_if_offline = True
entry_cache_timeout = 5400
entry_cache_nowait_percentage = 50
enumerate = False
ignore_group_members = False
ldap_id_mapping = True

# DNS-frissítés és gépjelszó-karbantartás
dyndns_update = True
dyndns_refresh_interval = 43200
dyndns_ttl = 3600
ad_maximum_machine_account_password_age = 30
ldap_referrals = False
ad_gpo_access_control = permissive
```

### 8.3 A kulcs beállítások magyarázata

| Beállítás | Miért fontos |
|---|---|
| `use_fully_qualified_names = False` | A felhasználó `kiss.anna` néven jelentkezik be, nem `kiss.anna@tartomany.local`-ként. Egyszerűbb a parancssorban és a megosztásokban. |
| `fallback_homedir = /home/%u` | A home-könyvtár helye: `/home/kiss.anna`. |
| `ldap_user_gecos = displayName` | A teljes nevet (például „Kiss Anna”) tölti be a felhasználó leírásába, így a rendszer ezt mutatja. |
| `ldap_user_name = sAMAccountName` | Az AD bejelentkezési nevét használja felhasználónévként. |
| `enumerate = False` | Nem listázza le az összes AD-felhasználót indításkor. Ez nagy tartományban jelentősen gyorsítja a rendszert. |
| `entry_cache_timeout = 5400` | A felhasználói adatokat 90 percig (5400 mp) tárolja a gyorsítótárban. |
| `cache_credentials = True` | Offline esetén is be tud jelentkezni a korábban már bejelentkezett felhasználó. |
| `krb5_store_password_if_offline = True` | Offline bejelentkezéshez tárolja a jelszót. (Biztonsági kompromisszum – lásd 11. fejezet.) |
| `dyndns_update = True` | A gép DNS-bejegyzését frissíti az AD-ban, ha változik az IP-cím. |
| `ad_maximum_machine_account_password_age = 30` | A gépfiók jelszavát 30 naponként megújítja. |
| `ad_gpo_access_control = permissive` | A GPO-alapú hozzáférés-szabályozást nem érvényesíti szigorúan (csak figyelmeztet). Ha szigorú GPO-kontrollra van szükség, ezt `enforcing`-re kell állítani, de akkor a belépés tiltásait a Synology-oldali házirendeknek kell támogatniuk. |
| `ldap_referrals = False` | Nem követi az LDAP-hivatkozásokat. Csökkenti a hibás átirányítások kockázatát. |

### 8.4 Jogosultság és újraindítás

Az SSSD konfiguráció tartalmaz jelszavakat és kulcsokat, ezért a fájl jogosultságát szűkíteni kell:

```bash
sudo chmod 600 /etc/sssd/sssd.conf
sudo systemctl restart sssd
```

### 8.5 Ellenőrzés

Az SSSD állapota:

```bash
sudo sssctl domain-status tartomany.local
```

A kimenetben az `Online status` legyen `Online`.

Egy AD-felhasználó azonosítói:

```bash
id kiss.anna
getent passwd kiss.anna
```

Ha ezek visszaadnak egy UID-et, GID-et és home-könyvtárat, az SSSD látja az AD-t.

Ha a `getent` üres, lásd a hibaelhárítást a 12. fejezetben.

---

## 9. Lépés: Első home-könyvtár létrehozása (pam_mkhomedir)

### 9.1 Mit csinálunk és miért?

Az AD-felhasználóknak nincs helyi home-könyvtáruk. Az első bejelentkezéskor a `pam_mkhomedir` modul létrehozza a `/home/kiss.anna` mappát a `/etc/skel` (sablon) tartalmával.

### 9.2 Engedélyezés

```bash
sudo pam-auth-update --enable mkhomedir
```

A parancs interaktív képernyőt nyit. Ha nem kell kézi kiválasztás, a `--force` kapcsolóval is futtatható, de ilyenkor az összes többi PAM-profil is érvénybe léphet. Ajánlott a kérdések végigkattintása, és csak a *Create home directory on login* legyen bejelölve.

### 9.3 Ellenőrzés

```bash
grep -r mkhomedir /etc/pam.d/common-session
```

A kimenetben szerepeljen a `pam_mkhomedir.so` sor.

---

## 10. Lépés: Hálózati megosztások csatolása (pam_mount)

Ez az anyag egyik legösszetettebb része. A pam_mount a bejelentkezéskor, az AD-jegy alapján csatolja a három megosztást:

| Megosztás | NAS-on | Csatolási pont (kliensen) | Kinek |
|---|---|---|---|
| Saját tárhely | `home` (kvótával) | `/home/%(USER)/Sajat_Tarhely` | Minden tartományi felhasználó, csak a sajátját |
| Közös | `kozos` | `/media/%(USER)/kozos` | Mindenki |
| Csoportos | `penzugy` | `/media/%(USER)/penzugy` | Csak a `penzugy_csoport` tagjai |

### 10.1 A szerveroldali előfeltételek (DSM)

A kliens-beállítás előtt a NAS-on ezeknek készen kell lenniük:

- [ ] A `home` megosztás létrehozva, a Synology *home* funkció engedélyezve, a felhasználókhoz kvótával.
- [ ] A `kozos` megosztás létrehozva, a tartományi felhasználók írási-olvasási joggal.
- [ ] A `penzugy` megosztás létrehozva, a `penzugy_csoport` csoport írási-olvasási joggal, mindenki más tiltva.
- [ ] A **Fájlszolgáltatás → SMB** beállításban a Kerberos-hitelesítés engedélyezve van (Kerberos-alapú azonosítás).
- [ ] Az SMB-protokoll legalább **3.1.1** (a kliens `vers=3.1.1` opciót használ).

> **Megjegyzés:** Az AD-csoportok nevét a DSM-ben pontosan úgy kell megadni, ahogy a `pam_mount.conf.xml`-ben szerepel (kis- és nagybetű, szóközök).

### 10.2 A fájl szerkesztése

```bash
[ -f /etc/security/pam_mount.conf.xml ] && sudo cp /etc/security/pam_mount.conf.xml \
  "/etc/security/pam_mount.conf.xml.bak.$(date +%F_%H%M%S)"
sudo nano /etc/security/pam_mount.conf.xml
```

Tartalma:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<!DOCTYPE pam_mount SYSTEM "pam_mount.conf.xml.dtd">
<pam_mount>

    <debug enable="0" />

    <luserconf name=".pam_mount.conf.xml" />

    <mntoptions allow="nosuid,nodev,loop,encryption,fsck,nonempty,allow_root,allow_other,sec,cruid,uid,gid,vers,iocharset,file_mode,dir_mode,noserverino,mfsymlinks" />
    <mntoptions require="nosuid,nodev" />

    <!-- 1. Felhasználó saját home-mappája (Synology 'home' megosztás, kvótával) -->
    <volume fstype="cifs"
            server="nas.tartomany.local"
            path="home"
            mountpoint="/home/%(USER)/Sajat_Tarhely"
            uid="10000-2000000000"
            options="sec=krb5,cruid=%(USERUID),uid=%(USERUID),gid=%(USERGID),vers=3.1.1,iocharset=utf8,file_mode=0700,dir_mode=0700,noserverino,mfsymlinks" />

    <!-- 2. Közös céges megosztás -->
    <volume fstype="cifs"
            server="nas.tartomany.local"
            path="kozos"
            mountpoint="/media/%(USER)/kozos"
            uid="10000-2000000000"
            options="sec=krb5,cruid=%(USERUID),uid=%(USERUID),gid=%(USERGID),vers=3.1.1,iocharset=utf8,file_mode=0770,dir_mode=0770,noserverino,mfsymlinks" />

    <!-- 3. Csoport-specifikus megosztás -->
    <volume fstype="cifs"
            server="nas.tartomany.local"
            path="penzugy"
            mountpoint="/media/%(USER)/penzugy"
            uid="10000-2000000000"
            sgrp="penzugy_csoport"
            options="sec=krb5,cruid=%(USERUID),uid=%(USERUID),gid=%(USERGID),vers=3.1.1,iocharset=utf8,file_mode=0770,dir_mode=0770,noserverino,mfsymlinks" />

    <cifsmount>mount -t cifs //%(SERVER)/%(VOLUME) %(MNTPT) -o %(OPTIONS)</cifsmount>
    <umount>umount %(MNTPT)</umount>
    <mkmountpoint enable="1" remove="true" />

</pam_mount>
```

### 10.3 A beállítások magyarázata

| Elem | Jelentés |
|---|---|
| `<volume fstype="cifs">` | Egy SMB-megosztás csatolása. |
| `server` | A NAS FQDN-je. **Névvel** kell megadni, nem IP-vel, mert a Kerberos-hitelesítés a szerver nevéhez kötött (SPN). |
| `path` | A megosztás neve a NAS-on. |
| `mountpoint` | Ahová a rendszer csatolja. `%(USER)` a felhasználónévvel helyettesítődik. |
| `uid="10000-2000000000"` | Azok a UID-tartományok, amelyekre a szabály vonatkozik. Ez fedi a tartományi felhasználókat. |
| `sgrp` | Csak ennek az AD-csoportnak a tagjainak csatolja. |
| `sec=krb5` | Kerberos-jeggyel hitelesít, jelszó nélkül. |
| `cruid=%(USERUID)` | A csatolás tulajdonosa a bejelentkezett felhasználó. |
| `vers=3.1.1` | SMB-protokoll verzió. |
| `file_mode`, `dir_mode` | Az engedélyek: a `0700` csak a tulajdonosnak, a `0770` tulajdonosnak és csoportnak. |
| `noserverino` | Stabilabb inode-kezelés CIFS-en keresztül. |
| `mkmountpoint enable="1"` | Létrehozza a csatolási pontot, ha nincs. |

> **Figyelem:** A `/media/%(USER)` mappák a bejelentkezéskor jönnek létre. A `/media` általában root tulajdonban van. Ha a csatolás „Permission denied” hibát ad, ellenőrizd a `/media` jogosultságait, és a `mkmountpoint` működését.

### 10.4 Az XML érvényességének ellenőrzése

Egy hibás XML-fájl a bejelentkezést is megakaszthatja, ezért mentés után ellenőrizd (az `xmllint` a `libxml2-utils` csomagban van):

```bash
sudo apt-get install -y libxml2-utils
xmllint --noout /etc/security/pam_mount.conf.xml && echo "XML rendben"
```

---

## 11. Lépés: A PAM-modulok sorrendje

### 11.1 Miért fontos?

A PAM-modulok sorrendje számít. A pam_mount-nak az SSSD (`pam_sss.so`) **után** kell lennie a `common-session` fájlban, különben a csatoláskor még nincs jegy, és a megosztás nem jön létre.

### 11.2 Ellenőrzés

```bash
grep -n "pam_sss.so\|pam_mount.so" /etc/pam.d/common-session
```

A `pam_sss.so` sorszámának kisebbnek kell lennie, mint a `pam_mount.so` sorszámának. Példa helyes kimenet:

```
27:session  [default=1]  pam_permit.so
28:session  requisite    pam_deny.so
...
35:session  optional     pam_sss.so
40:session  optional     pam_mount.so
```

### 11.3 Ha rossz a sorrend

A legbiztosabb, ha a `pam-auth-update` kezeli, nem kézzel szerkesztjük. Ha mégis kézzel javítasz:

```bash
sudo sed -i '/pam_mount.so/d' /etc/pam.d/common-session
echo "session optional pam_mount.so" | sudo tee -a /etc/pam.d/common-session
```

Ezután ellenőrizd újra a sorrendet.

---

## 12. Lépés: XDG mappák átirányítása a kvótázott tárhelyre

### 12.1 Mit csinálunk és miért?

A Kubuntu alapértelmezetten a `~/Dokumentumok`, `~/Letöltések` stb. mappákat hozza létre a helyi lemezen. Ezt átirányítjuk úgy, hogy ezek **szimbolikus linkek** legyenek, amelyek a NAS-on lévő `Sajat_Tarhely` mappába mutatnak. Így a felhasználó adatai a kvótázott, szerveren tárolt tárhelyen vannak, a helyi gép pedig nem telik meg.

### 12.2 A mappanevek beállítása

A mappák neve a rendszer nyelvétől függ. Magyar Kubuntu esetén:

- Dokumentumok
- Letöltések
- Képek
- Videók
- Zenék

Angol rendszer esetén: `Documents`, `Downloads`, `Pictures`, `Videos`, `Music`.

Ha nem tudod biztosan, nézd meg a `~/.config/user-dirs.dirs` fájlt.

### 12.3 A profile.d szkript létrehozása

Ez a szkript minden bejelentkezéskor lefut, és csak tartományi felhasználóknál (UID ≥ 10000) aktív:

```bash
sudo nano /etc/profile.d/nas-xdg-dirs.sh
```

Tartalma:

```bash
# Csak tartományi felhasználóknál (UID >= 10000) fut le
if [ "$(id -u)" -ge 10000 ] && [ -d "$HOME/Sajat_Tarhely" ]; then
    for dir in Dokumentumok Letöltések Képek Videók Zenék; do
        mkdir -p "$HOME/Sajat_Tarhely/$dir"
        if [ -d "$HOME/$dir" ] && [ ! -L "$HOME/$dir" ]; then
            rmdir "$HOME/$dir" 2>/dev/null
        fi
        if [ ! -e "$HOME/$dir" ]; then
            ln -s "$HOME/Sajat_Tarhely/$dir" "$HOME/$dir"
        fi
    done
fi
```

Jogosultság:

```bash
sudo chmod +x /etc/profile.d/nas-xdg-dirs.sh
```

**Hogyan működik?**

1. Ellenőrzi, hogy tartományi felhasználó-e.
2. Ellenőrzi, hogy a `Sajat_Tarhely` már csatolva van-e.
3. Minden mappához: létrehozza a NAS-on, majd a helyi nevet szimbolikus linkké alakítja, ha még nem az.
4. Ha a helyi mappa üres, törli (`rmdir` csak üres mappát töröl, nem veszít adatot).

> **Figyelem:** Ha a helyi mappában már van tartalom, a szkript nem nyúl hozzá (az `rmdir` sikertelen, és a link nem jön létre). Ilyenkor manuálisan kell átmozgatni a fájlokat a `Sajat_Tarhely` alá.

---

## 13. Lépés: Sudo-jogosultság az AD-csoport számára

### 13.1 Mit csinálunk és miért?

A `penzugy_csoport` helyett most a rendszergazdai csoportot (példánkban `linux_admins`) engedélyezzük. Az AD-csoport tagjai így helyi rendszergazdai jogot kapnak a kliensen. A `sudo_provider = none` beállítás miatt a sudo jogokat nem az SSSD, hanem a `/etc/sudoers.d/` fájl adja.

### 13.2 A fájl létrehozása

Ha a csoport neve szóközt tartalmaz, a sudoers-ben escape-elni kell. Példánkban nincs szóköz, így egyszerű:

```bash
sudo nano /etc/sudoers.d/ad-admins
```

Tartalma:

```
# Synology AD rendszergazdai csoport helyi sudo jogosultsága
%linux_admins ALL=(ALL:ALL) ALL
```

Jogosultság (a sudoers fájlnak kötelező):

```bash
sudo chmod 440 /etc/sudoers.d/ad-admins
```

### 13.3 Szintaxis-ellenőrzés

**Mindig** ellenőrizd, mielőtt kilépsz a munkamenetből. Egy hibás sudoers-fájl miatt elveszítheted a rendszergazdai hozzáférést:

```bash
sudo visudo -cf /etc/sudoers.d/ad-admins
```

A kimenetnek `parsed OK`-t kell mutatnia. Hiba esetén töröld a fájlt:

```bash
sudo rm -f /etc/sudoers.d/ad-admins
```

### 13.4 Ellenőrzés csoporttagra

Egy `linux_admins` csoporttagként bejelentkezett felhasználóval:

```bash
sudo -l
```

A kimenetben szerepeljen a `(ALL : ALL) ALL` sor.

---

## 14. Lépés: Kliens oldali tűzfal (UFW)

### 14.1 Mit csinálunk és miért?

A cél: a gép minden bejövő kapcsolatot tiltson, kivéve az SSH-t, és az SSH-t is csak a rendszergazdai munkaállomásról engedélyezzük (`192.168.10.5`). Kimenő forgalom engedélyezett.

### 14.2 Előzetes figyelmeztetés

> **⚠️ A `ufw reset` törli a meglévő tűzfal-szabályokat.** Ha már van más szabály, azt vissza kell vezetni. Távoli SSH-munkamenetből futtatva a szabályok sorrendje miatt kizárhatod magad: **először** az SSH-szabályt add meg, **csak utána** engedélyezd a tűzfalat.

### 14.3 A szabályok felépítése

Helyes sorrend:

```bash
# 1. Alapértelmezett politikák
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. Az SSH-t csak az admin munkaállomásról engedélyezzük (ELŐSZÖR!)
sudo ufw allow from 192.168.10.5 to any port 22 proto tcp comment 'Admin SSH hozzaferes'

# 3. Naplózás mérséklése
sudo ufw logging low

# 4. Engedélyezés (csak most!)
sudo ufw --force enable
```

**Megjegyzés:** Az eredeti script `ufw --force reset`-tel kezdi, és így állítja be. Ha a gépen nincs más szabály, az eredmény azonos. Ha a `reset` helyett csak a fenti lépéseket futtatod, nem vesz el meglévő szabály, ami nem kívánt.

### 14.4 Ellenőrzés

```bash
sudo ufw status verbose
```

Kimenetben látnod kell:

- `Status: active`
- `Default: deny (incoming), allow (outgoing)`
- Az SSH-szabályt a `192.168.10.5` forrással.

---

## 15. Lépés: Automatikus frissítések és a naplók mérete

### 15.1 Automatikus biztonsági frissítések

A biztonsági frissítések automatikus telepítése csökkenti a sebezhetőséget. Az `unattended-upgrades` csomag ezt végzi. A beállítás:

```bash
sudo tee /etc/apt/apt.conf.d/20auto-upgrades > /dev/null << 'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
EOF
```

**Mit jelentenek?**

- `Update-Package-Lists "1"` – naponta frissíti a csomaglistát.
- `Unattended-Upgrade "1"` – naponta telepíti a biztonsági frissítéseket.
- `AutocleanInterval "7"` – hetente törli a régi csomagletöltéseket.

### 15.2 A journald naplóméret-korlátja

A rendszernaplók (journald) idővel megtölthetik a lemezt. Korlátozzuk 500 MB-ra:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo tee /etc/systemd/journald.conf.d/size-limit.conf > /dev/null << 'EOF'
[Journal]
SystemMaxUse=500M
EOF
sudo systemctl restart systemd-journald
```

### 15.3 Ellenőrzés

```bash
systemctl status unattended-upgrades --no-pager
journalctl --disk-usage
```

---

## 16. Újraindítás és az első belépés

### 16.1 Újraindítás

```bash
sudo reboot
```

Az újraindítás szükséges, hogy a PAM, az SSSD és a csatolási szabályok együtt, tisztán induljanak.

### 16.2 Első belépés egy tartományi fiókkal

1. A bejelentkező képernyőn kattints a *Más felhasználó* vagy a *Más felhasználó bejelentkezése* lehetőségre.
2. Add meg a felhasználónevet: `kiss.anna` (nem kell `@tartomany.local`).
3. Add meg a jelszót.

Az első bejelentkezésnél a következőknek kell lezajlaniuk:

- A home-mappa létrejön (`/home/kiss.anna`),
- A megosztások csatolódnak (`Sajat_Tarhely`, `kozos`, és ha a csoport tagja, a `penzugy`),
- Az XDG mappák linkje létrejön.

### 16.3 Ellenőrzés bejelentkezés után (terminálban)

```bash
chronyc tracking
klist
df -h ~/Sajat_Tarhely
sudo ufw status
mount | grep cifs
ls -l ~ | grep '^l'
```

Értelmezés:

| Parancs | Várt eredmény |
|---|---|
| `chronyc tracking` | Az óra eltérése milliszekundum szintű |
| `klist` | Van `krbtgt/TARTOMANY.LOCAL` jegy |
| `df -h ~/Sajat_Tarhely` | A NAS megosztása látszik, a kvóta mérete |
| `sudo ufw status` | `active`, SSH csak az admin IP-ről |
| `mount \| grep cifs` | A `Sajat_Tarhely`, `kozos` (és a csoportos) csatolás látszik |
| `ls -l ~ \| grep '^l'` | A `Dokumentumok`, `Letöltések` stb. szimbolikus link (`l` az elején) |

---

## 17. Ellenőrző lista (összefoglaló)

Használd ezt nyomtatva vagy másolva, minden gépnél:

**Hálózat és név**
- [ ] `resolvectl status` – a DNS a NAS (`192.168.10.10`)
- [ ] `getent hosts nas.tartomany.local` – a NAS IP-jét adja
- [ ] (Ha használtad) a hosts fájlban a bejegyzések helyesek
- [ ] `ping 192.168.10.10` sikeres

**Idő**
- [ ] `chronyc sources -v` – a NAS `^*` vagy `^+`
- [ ] `chronyc tracking` – eltérés kevesebb mint néhány ms

**Tartomány**
- [ ] `kinit kiss.anna@TARTOMANY.LOCAL` sikeres, `klist` mutatja a jegyet
- [ ] `realm list` – a `tartomany.local` configured
- [ ] `sudo sssctl domain-status tartomany.local` – Online
- [ ] `id kiss.anna` – van UID és GID

**Home és megosztások**
- [ ] Első belépés után a `/home/kiss.anna` létezik
- [ ] `xmllint --noout /etc/security/pam_mount.conf.xml` – rendben
- [ ] `grep -n "pam_sss\|pam_mount" /etc/pam.d/common-session` – a sorrend helyes
- [ ] `mount | grep cifs` – a megosztások csatolva

**XDG**
- [ ] `ls -l ~ | grep '^l'` – a mappák szimbolikus linkek

**Sudo**
- [ ] `sudo visudo -cf /etc/sudoers.d/ad-admins` – parsed OK
- [ ] Az AD-admin csoporttag `sudo -l` kimenete rendben

**Tűzfal és frissítések**
- [ ] `sudo ufw status verbose` – active, SSH csak az admin IP-ről
- [ ] `systemctl status unattended-upgrades` – aktív
- [ ] `journalctl --disk-usage` – max 500 MB körül

---

## 18. Hibaelhárítás

| Tünet | Valószínű ok | Megoldás |
|---|---|---|
| `getent hosts nas...` nem ad eredményt | DNS nincs beállítva | 3.3 fejezet; hosts fájl átmenetileg (3.4) |
| `realm join` – „Couldn't find the domain” | DNS vagy hálózat | `dig @192.168.10.10 ...SRV`; tűzfal (53, 389, 88) |
| `kinit` – „Clock skew too great” | Időeltérés | `sudo chronyc makestep`; 5. fejezet |
| `kinit` – „Cannot find KDC for realm” | `krb5.conf` vagy DNS hiba | 6. fejezet; `dns_lookup_kdc` |
| `kinit` – „Preauthentication failed” | Rossz jelszó vagy zárolt fiók | Jelszó ellenőrzése; AD-fiók állapota |
| `realm list` üres | Nem sikerült a csatlakozás | `sudo journalctl -u sssd`; újra `realm join` (előbb `realm leave`) |
| `id kiss.anna` nem ad eredményt | SSSD nincs rendben | `sssctl domain-status`; `sssd.conf` jogosultsága (600); `systemctl restart sssd` |
| A bejelentkezés után nincs home | pam_mkhomedir nincs engedélyezve | 9. fejezet |
| Nincs megosztás csatolva | Kerberos-jegy hiánya vagy sorrend | `klist` belépés után; 11. fejezet (PAM-sorrend) |
| „Permission denied” a csatoláskor | Megosztás-jogosultság vagy `sec=krb5` hiba | DSM-jogok; SMB Kerberos-beállítás; `vers=3.1.1` |
| A bejelentkezés elakad | Rossz `pam_mount.conf.xml` vagy PAM | Másik TTY-n (Ctrl+Alt+F3) bejelentkezve visszaállítás a `.bak` fájlokból |
| `sudo` nem működik AD-tagként | Csoportnév vagy sudoers hiba | `sudo visudo -cf`; a csoportnév pontos egyezése |

### 18.1 Az eszköz visszaállítása (tartományból való kilépés)

Ha tiszta állapotot kell visszaállítani:

```bash
sudo realm leave tartomany.local
sudo rm -f /etc/sudoers.d/ad-admins
sudo rm -f /etc/profile.d/nas-xdg-dirs.sh
sudo cp /etc/sssd/sssd.conf.bak.* /etc/sssd/sssd.conf   # ha van mentés
```

A biztonsági másolatok (`.bak.*`) fájlnevei a dátumot tartalmazzák, a pontos nevet `ls` paranccsal nézd meg.

---

## 19. Biztonsági megjegyzések

1. **Jelszavak:** Az SSSD a `krb5_store_password_if_offline` beállítás miatt offline esetben tárolhatja a jelszót. Ez kényelmes, de csökkenti a biztonságot laptopok esetén. Éles, hordozható gépen fontold meg a kikapcsolását.
2. **Gépfiók:** A `/etc/krb5.keytab` fájl a gép kulcsát tartalmazza. Jogosultsága legyen `root:root 600`.
3. **Sudo-jog:** Az AD-csoport tagjai teljes rendszergazdai jogot kapnak. A csoport tagságát szigorúan kezeld.
4. **Tűzfal:** Csak a szükséges portokat nyisd meg. A jelen beállítás minden bejövő forgalmat tilt, az SSH-t is csak egy IP-ről engedi.
5. **Frissítések:** Az automatikus biztonsági frissítés hasznos, de egy ritkán ellenőrzött gépen váratlan újraindítást okozhat. A `Unattended-Upgrade::Automatic-Reboot` beállítást érdemes kikapcsolva hagyni.
6. **Naplók:** A journald korlátja (500 MB) megakadályozza a lemez megtelését, de a naplók tartalmaznak felhasználónévkéréseket; a hozzáférést szabályozd.

---

## 20. Függelék A – Változótábla (a saját környezetre igazítandó értékek)

Ha a fenti példaértékeket cseréled, ezt a táblázatot használd:

| Példa érték | Mit jelent | Helyettesítendő a saját környezetben |
|---|---|---|
| `tartomany.local` | AD DNS-tartomány | A tartomány neve |
| `TARTOMANY.LOCAL` | Kerberos realm | A tartomány neve nagybetűkkel |
| `nas.tartomany.local` | NAS teljes neve | A NAS FQDN-je |
| `192.168.10.10` | NAS IP-címe | A NAS IP-címe |
| `192.168.10.5` | Admin munkaállomás IP | Az SSH-t engedélyező IP |
| `Administrator` | Tartományi admin | Csatlakoztatásra jogosult fiók |
| `linux_admins` | Sudo AD-csoport | Az AD-csoport neve |
| `penzugy_csoport` | Csoportmegosztás AD-csoportja | Az AD-csoport neve |
| `kozos`, `penzugy` | Megosztások | A DSM-ben létrehozott megosztások |
| `Dokumentumok`… | Helyi XDG mappanevek | A rendszer nyelvének megfelelően |
| `300`, `5400` | SSSD cache-idők | Szükség szerint |
| `500M` | Journald korlát | Szükség szerint |

---

## 21. Függelék B – Szójegyzék

- **AD DS** – Active Directory Domain Services, a Synology címtárszolgáltatása.
- **Gépfiók (machine account)** – A kliens AD-beli azonosítója.
- **Keytab** – Titkos kulcsokat tartalmazó fájl, amellyel a szolgáltatás jelszó nélkül hitelesít.
- **KDC** – Key Distribution Center, a Kerberos jegykiadó szolgáltatása.
- **SPN** – Service Principal Name, a szolgáltatás Kerberos-azonosítója.
- **SRV-rekord** – DNS-rekord, amely egy szolgáltatás (pl. LDAP, Kerberos) helyét és portját adja meg.
- **UID / GID** – Felhasználó- és csoportazonosító Linuxon.
- **XDG** – Freedesktop-szabvány a felhasználói mappák helyére (Dokumentumok, Letöltések stb.).

---

*Vége. Javasolt: minden beállítás után készíts jegyzőkönyvet (dátum, gép neve, ellenőrző lista eredménye), hogy a későbbi hibaelhárításhoz legyen referencia.*
