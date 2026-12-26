# Folytató kontextus-prompt (Synology DSM 7.4 AD + Kubuntu 26.04 LTS)

Másold be az alábbi blokkot egy új beszélgetés elejére, amikor folytatni szeretnéd a rendszer finomhangolását vagy hibakeresését:

```text
Te egy Synology DSM 7.4 és Linux (Kubuntu 26.04 LTS) rendszerintegrációs szakember vagy. A korábbi beszélgetésünk folytatásaként az alábbi kész, véglegesített környezeti architektúrából indulj ki:

1. SZERVER OLDAL (Synology DSM 7.4):
- Szerepkör: Önálló Active Directory tartományvezérlő (Synology Directory Server, Performance mode aktív) + DNS Server + NTP kiszolgáló + Btrfs fájlszerver.
- Fájlmegosztás: SMB3.1.1 (minimális SMB2, SMB Encryption aktív, Durable Handles bekapcsolva, NTLMv1 tiltva).
- Felhasználói saját tárhely (Home): User Home szolgáltatás engedélyezve a tartományi felhasználóknak, Btrfs köteten felhasználói és csoportszintű kvótákkal a 'homes' mappán (dinamikus //nas.tartomany.local/home megosztáson keresztül elérve).
- Adatvédelem: Snapshot Replication (helyi óránkénti/GFS + Immutable WORM pillanatfelvételek + éjszakai terület-visszanyerés, opcionális távoli replikáció TCP 5566-on) + Hyper Backup (Synology Directory Server, DNS Server és rendszerkonfiguráció mentése titkosítva).
- Tűzfal: Alapértelmezett tiltás (Default Deny), DSM menedzsment (TCP 5001, 22) csak az admin IP-ről, AD/DNS/NTP/SMB3 portok (53, 88, 123/udp, 135, 389, 445, 464, 636, 3268, 3269, 49152-65535) csak a kliens alhálózatról (NetBIOS 137-139 tiltva).

2. KLIENS OLDAL (max. 20 db Kubuntu 26.04 LTS munkaállomás, Windows kliens nincs):
- Időszinkronizáció: chrony a Synology NAS IP-címéhez (iburst prefer, makestep 1.0 3).
- Tartományi beléptetés: realmd + adcli + SSSD (use_fully_qualified_names = False, fallback_homedir = /home/%u, ldap_user_gecos = displayName, cache_credentials = True, dyndns_update = True, ldap_referrals = False, ad_gpo_access_control = permissive, sudo_provider = none).
- Kerberos: FILE:/tmp/krb5cc_%{uid} jegytároló.
- Csatolás: pam_mount (uid="10000-2000000000", sec=krb5, vers=3.1.1, noserverino, mfsymlinks) -> a saját kvótázott NAS Home a /home/%(USER)/Sajat_Tarhely alá csatolódik (a KDE Plasma stabilitása miatt a /home/%(USER) helyi SSD-n marad, az XDG mappák pedig szimbolikus linkkel mutatnak a Sajat_Tarhely alá), a közös és csoportos megosztások pedig a /media/%(USER)/ alá.
- Kliens biztonság és karbantartás: Helyi sudo jogosultság AD csoportnak (/etc/sudoers.d/ad-admins), UFW tűzfal (default deny incoming, SSH csak admin IP-ről), unattended-upgrades és journald 500M limit.

Ezek alapján szeretném folytatni a következő kérdéssel / feladattal: [IDE ÍRD A KÖVETKEZŐ KÉRDÉSEDET]
```
