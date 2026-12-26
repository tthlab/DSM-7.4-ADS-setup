# Active Directory Szervezeti Egységek (OU) és Csoportok Kialakítása – Oktatói Útmutató

> **Környezet:** Synology DSM 7.4 (Synology Directory Server) – `tartomany.local`  
> **Cél:** Életszerű, átlátható és biztonságos AD struktúra felépítése, amely hosszú távon is könnyen üzemeltethető és összhangban van a Kubuntu 26.04 LTS kliensekkel.

---

## 1. Az alapelv: Mi az OU, és miért NEM ugyanaz, mint a Csoport?

A kezdő rendszergazdák leggyakoribb hibája, hogy összekeverik a **Szervezeti Egységet (OU – Organizational Unit)** a **Biztonsági Csoporttal (Security Group)**.

* **Az OU (Szervezeti Egység) = Mappa (Tároló)**
  * **Mire jó?** Objektumok (felhasználók, számítógépek, csoportok) rendszerezésére, **Csoportházirendek (GPO)** alkalmazására és rendszergazdai jogosultságok delegálására (pl. a HR-es csak a `HR` OU-ban lévő jelszavakat állíthassa vissza).
  * **Fontos:** Egy felhasználó vagy gép **egyszerre csak egyetlen** OU-ban lehet.
* **A Security Group (Biztonsági Csoport) = Belépőkártya**
  * **Mire jó?** Hozzáférési jogok (SMB megosztások, nyomtatók, alkalmazások) kiosztására.
  * **Fontos:** Egy felhasználó **több** csoportnak is tagja lehet egyszerre.

> **Ökölszabály:** *Az OU-t a felügyelet és a házirendek miatt hozod létre, a Csoportot a fájljogosultságok miatt!*

---

## 2. Életszerű céges példa: „Példa Kft.” (35 fő)

Tételezzük fel, hogy a cégünknek (`tartomany.local`) az alábbi részlegei és igényei vannak:
* **Vezetőség** (3 fő) – látják az összes osztály pénzügyi/vezetői riportját, nagyobb `home` kvótát kapnak.
* **Pénzügy** (5 fő) – csak ők férnek hozzá a `\\nas.tartomany.local\penzugy` mappához.
* **Műszaki / Gyártás** (20 fő) – csak a `\\nas.tartomany.local\muszaki` mappához férnek hozzá.
* **HR** (3 fő) – bizalmas dolgozói adatok.
* **IT** (2 fő) – külön rendszergazdai fiókokkal (`_adm` végződés) adminisztrálnak, **soha nem** a napi levelezős fiókjukkal!
* **Külsősök / Gyakornokok** (2 fő) – ideiglenes fiókok, korlátozott jogokkal.

---

## 3. Az ajánlott OU-struktúra (És hogy miért pont így)

A Synology Directory Server alapértelmezett `Users` és `Computers` tárolóit **ne használd** a saját objektumaidnak, mert azok csak *Konténerek*, nem igazi OU-k (nem tudsz rájuk közvetlenül GPO-t kötni).

Hozd létre a tartomány gyökerében a saját céges főkonténeredet (pl. `PeldaKft`), és ezen belül bontsd szét funkció szerint:

```text
tartomany.local
└── PeldaKft                         <-- Minden saját objektum itt él (könnyű menteni és szűrni)
    ├── Users                        <-- Felhasználók
    │   ├── Vezetoseg
    │   ├── Penzugy
    │   ├── Muszaki
    │   ├── HR
    │   └── Kulsosok
    ├── Computers                    <-- Kubuntu 26.04 LTS munkaállomások
    │   ├── Munkaallomasok_Iroda
    │   ├── Munkaallomasok_Muszaki
    │   └── Laptopok
    ├── Groups                       <-- Biztonsági csoportok (külön, hogy átlátható legyen)
    │   ├── Osztalyok                <-- Szerepkör alapú csoportok (pl. Dept_Penzugy)
    │   └── Megosztasok              <-- Erőforrás alapú csoportok (pl. Share_Penzugy_RW)
    ├── Service_Accounts             <-- Szolgáltatásfiókok (nyomtató szkennelés, backup, stb.)
    └── Tier0_Admin                  <-- Különleges védelmű admin fiókok (pl. kovács.jános_adm)
```

### Miért pontosan így építettük fel?
1. **Külön `Users` és `Computers`:** Egy Kubuntu munkaállomásra más házirend vagy SSH/sudo beállítás vonatkozik, mint egy emberre. Ha egy kalapban lennének, átláthatatlanná válna.
2. **Külön `Service_Accounts`:** Ezeknek a fiókoknak gyakran „a jelszó soha nem jár le” beállítást adunk, és nincs szükségük `home` mappára. Így egy pillanat alatt látszik, melyik fiók tartozik géphez/szolgáltatáshoz, és melyik emberhez.
3. **Külön `Tier0_Admin`:** A **Least Privilege (legkisebb jogosultság)** elve miatt. Ha egy rendszergazda a napi fiókjával kattint egy rossz linkre, a támadó nem kap azonnal Domain Admin jogot.
4. **Külön `Disabled_Objects` (opcionális, ha nő a cég):** A kilépett dolgozók fiókjait ne töröld azonnal (a `homes` mappájuk és fájljogaik miatt). Tiltsd le őket, vedd ki a csoportjaikból, és mozgasd egy `Disabled_Users` OU-ba.

---

## 4. A profi csoportkezelési modell: AGDLP (Egyszerűsítve)

Soha ne adj SMB megosztási jogosultságot közvetlenül egy felhasználónak (pl. „Kovács János kapjon írási jogot a Pénzügy mappára”)! Amikor Kovács János elmegy vagy osztályt vált, rémálom lesz minden mappát egyesével átállítani.

Használd helyette a kétlépcsős modellt:

1. **Szerepkör csoport (`Dept_*`)** – Ebbe kerülnek a **felhasználók**.
   * `Dept_Penzugy` (tagok: Kovács János, Nagy Anna)
   * `Dept_Vezetoseg` (tagok: Főnök Péter)
2. **Erőforrás csoport (`Share_*`)** – Ezt állítod be az **SMB megosztott mappán** a Synology Control Panelben!
   * `Share_Penzugy_RW` (Írás/Olvasás jog a `penzugy` mappán)
   * `Share_Penzugy_RO` (Csak olvasás jog a `penzugy` mappán)
3. **Összekapcsolás:** A szerepkör csoportot teszed bele az erőforrás csoportba!
   * A `Dept_Penzugy` tagja lesz a `Share_Penzugy_RW` csoportnak.
   * A `Dept_Vezetoseg` tagja lesz a `Share_Penzugy_RO` csoportnak.

> **Miért zseniális ez?**  
> Ha felvesztek egy új pénzügyest, csak **egyetlen** helyre kell betenned: a `Dept_Penzugy` csoportba. Automatikusan megkapja az összes pénzügyes mappát, kvótát és jogosultságot!

---

## 5. Lépésről lépésre létrehozás a Synology DSM 7.4-ben

1. Nyisd meg a **Synology Directory Server** csomagot.
2. Bal oldalon kattints a **Users & Computers** menüre.
3. Jobb klikk a `tartomany.local` gyökérre → **New → Organizational Unit**.
   * Neve: `PeldaKft`
4. A `PeldaKft`-n belül hozd létre a fenti al-OU-kat (`Users`, `Computers`, `Groups`, `Service_Accounts`, `Tier0_Admin`), és azokon belül a részlegeket.
5. **Felhasználó létrehozása:** Jobb klikk a `Penzugy` OU-ra → **New → User**.
   * Adj meg egy egységes felhasználónév-konvenciót (pl. `vezeteknev.keresztnev`, ékezetek nélkül: `kovacs.janos`).
6. **Csoport létrehozása:** Jobb klikk a `Groups/Osztalyok` OU-ra → **New → Group**.
   * Neve: `Dept_Penzugy`.
   * Type: **Security** (soha ne Distribution, mert arra nem adható fájljogosultság!).
7. **Kubuntu gépek áthelyezése:** Amikor egy Kubuntu 26.04 LTS gépet beléptetsz a tartományba, alapértelmezés szerint a beépített `Computers` konténerbe kerül. Időnként nézz be oda, és húzd át (vagy jobb klikk → **Move**) a megfelelő `PeldaKft/Computers/...` OU-ba!

---

## 6. Ellenőrzés parancssorból (Profi tipp)

SSH-n a Synology NAS-on azonnal ellenőrizheted, hogy az OU-struktúrád és a csoportjaid rendben létrejöttek-e:

```bash
# Összes OU kilistázása
samba-tool ou list

# Egy adott OU tartalmának (pl. Pénzügy felhasználók) ellenőrzése
samba-tool ou listobjects "OU=Penzugy,OU=Users,OU=PeldaKft,DC=tartomany,DC=local"

# Egy csoport tagjainak ellenőrzése
samba-tool group listmembers "Dept_Penzugy"
```