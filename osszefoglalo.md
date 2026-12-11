# Unix, Windows operációs rendszerek – Összefoglaló

Forrás: három előadásanyag.
1. **01..pdf**: A Linux/Unix története, disztribúciók, kernel, Linux desktop
2. **02..pdf**: UNIX/Linux használata, parancsok, shell (bash), scriptek, regex, awk, processzek
3. **Windows és kiberbiztonság(1).pdf** (Németh Richárd: *Ember mint szereplő a kibertérben – informatikai megközelítésben*)

---

## Tartalomjegyzék

- [1. rész – A Linux és a Unix története, disztribúciók](#1-rész--a-linux-és-a-unix-története-disztribúciók)
  - [Alapfogalmak](#alapfogalmak)
  - [Idővonal](#idővonal)
  - [Fontos személyek](#fontos-személyek)
  - [A Unix/Linux története röviden](#a-unixlinux-története-röviden)
  - [BSD / FreeBSD](#bsd--freebsd)
  - [Linux kontra Windows](#linux-kontra-windows)
  - [Linux disztribúciók](#linux-disztribúciók)
  - [A Linux kernel](#a-linux-kernel)
  - [A Linux desktop fejlődése](#a-linux-desktop-fejlődése)
- [2. rész – UNIX/Linux használat, shell, bash](#2-rész--unixlinux-használat-shell-bash)
- [3. rész – Windows- és kiberbiztonság](#3-rész--windows--és-kiberbiztonság)
- [Függelék – Gyors ismétlés vizsgára](#függelék--gyors-ismétlés-vizsgára)
- [Megjegyzések a forrásokhoz](#megjegyzések-a-forrásokhoz)

---

# 1. rész – A Linux és a Unix története, disztribúciók

## Alapfogalmak

- A **Linux** a szabad és nyílt forráskódú szoftverek egyik legismertebb példája.
- Szigorú értelemben a **Linux csak a rendszermag (kernel)**, amelyet **Linus Torvalds** kezdett fejleszteni **1991-ben**.
- A köznyelvben a teljes Unix-szerű operációs rendszert is így hívják. Ez a Linux kernelre és a **GNU-projekt** alapprogramjaira épül (a GNU **1983-ban** indult **Richard Matthew Stallman** vezetésével). Ezért a pontosabb név: **GNU/Linux**.
- A „Linux” szót a **disztribúciókra** (terjesztésekre) is használják, általában a disztribúció nevével együtt (pl. Debian GNU/Linux).

## Idővonal

| Év | Esemény |
|---|---|
| 1950-es évek vége | A **Bell Labs** számítóközpontja a számítástechnika egyik fellegvára (kötegelt számítások saját célra és külső megrendelőknek) |
| **1958** | Elkészül a **BESYS** (Bell Labs System), „minden operációs rendszer ősapja”. Nem volt titkos, a szalagot bárki megkaphatta |
| **1961** | A Bell harmadik generációs számítógépet állít munkába, és szövetségre lép a **General Electric**-kel, az **MIT**-vel és az **AT&T**-vel a **Multics** (Multiplexed Information and Computing Service) létrehozására |
| 1965–1968 | A Multics „uralja” a számítástechnikát. Aztán a szövetség felbomlik, és az AT&T kiszáll |
| ezután | Az AT&T saját rendszere a **GECOS**. A Multics fejlesztése leáll |
| ~1969 | Dennis Ritchie és Ken Thompson egy kisebb gépen saját rendszert ír (a **Space Travel** játék miatt). Egy kolléga tréfás neve: **UNICS** (Uniplexed Information and Computing Service), ebből lett a **UNIX** (a dia „1961 nyarát” ír, lásd a megjegyzéseket) |
| – | A **DEC PDP-11** gépeken (24 KB memória) már komoly UNIX fut, és ebből 12 KB-ot elfoglal |
| **1971. október 3.** | **Az első hivatalos UNIX**: 60 parancs, pl. `chdir`, `chmod`, `ls`, `boot` |
| **1972** | A UNIX második verziója. **Dennis Ritchie** megalkotja a **C nyelvet** (a B nyelv utódja) |
| 1979 | A UNIX már a 7. verziónál tart |
| 1982 | Az **SGI** kiadja az **IRIX**-et. Megjelenik a kisgépes **MINIX** is |
| 1984 | **ULTRIX** (később DIGITAL UNIX) |
| 1985 | Elkészül a 9. UNIX. **Richard Stallman** kezdeményezésére elindul a **GNU**: ingyenes, szabadon terjeszthető, közösségi UNIX-„kiváltó” (a projektet 1983-ban jelentették be) |
| **1989** | Az **SCO** piacra dobja az első valóban kommersz rendszert: **SCO UNIX System V/386** |
| **1991** | **Linus Torvalds** finn diák üzenete a *comp.os.minix* hírcsoportban: „Készítek egy ingyenes rendszert (csak hobbi, nem olyan nagy és profi mint a GNU) 386(486) AT gépekre.” |
| **1994** | **Linux 1.0.0**. Linus addig nem engedte 1.0-nak nevezni, mert még nem felelt meg a **POSIX** (UNIX-szabvány) elvárásainak |
| **1995** | Április: az **Apache** webszerver első kiadása (egy éven belül piacvezető). Indul a **MySQL** fejlesztése, így alakul ki a **LAMP** (Linux + Apache + MySQL) |
| **1996** | A Linux **moduláris** lesz (csak a szükséges modulok töltődnek be, így gyorsabb és kisebb memóriaigényű). Indul a **KDE**. Februárban megjelenik a **GIMP** |
| 1997 | Indul a **GNOME** (a KDE-re adott válasz) |
| 90-es évek 2. fele | A szervereken szinte kizárólag UNIX, főleg Linux fut |
| **1998. január** | Megnyitják a **Netscape** forráskódját (a Firefox alapja) |
| **2000** | Megnyitják a **StarOffice** forráskódját (ebből lett az OpenOffice.org). Indul a magyar gyökerű **MPlayer** |
| 2001–2002 | **Arch Linux** (Judd Vinet). Első stabil kiadás: 2002. március 11. |
| 2002 | Indul a magyar **blackPanther OS** |
| **2004. október** | **Ubuntu** első kiadás: „Linux emberi lények számára” |
| 2005 | **openSUSE** projekt (augusztus 4.). **SUSE Linux 10 OSS** (október 6.) |
| 2005–2010 | 3D asztalok: **Compiz**, **Beryl**, majd **Compiz Fusion** |
| 2006 | A Red Hat Linux 9 frissítései véget érnek (Fedora Legacy) |
| 2010 | A **Unity** az Ubuntu alapértelmezett felülete |
| 2021 | A **CentOS** támogatása megszűnik, az utódja a **CentOS Stream** |
| 2023. március | A **blackPanther OS 22.1** integrálja a **ChatGPT**-t (saját állításuk szerint ez az első ilyen disztribúció) |

## Fontos személyek

| Név | Miért fontos? |
|---|---|
| **Linus Torvalds** | Finn diák, 1991-ben kezdte a Linux kernelt. A dia a „guruk” között is említi |
| **Richard Matthew Stallman** | A **GNU** projekt elindítója (1983), a szabad szoftver mozgalom vezéralakja |
| **Dennis Ritchie** | A UNIX egyik megalkotója, a **C nyelv** atyja (1972) |
| **Ken (Thompson)** | A UNIX másik megalkotója (a dián csak „Ken”) |
| **Andrew Tanenbaum** | Professzor, oktatási célra fejlesztette a **MINIX**-et, ennél akart Linus jobbat írni |
| **Judd Vinet** | Kanadai programozó, az **Arch Linux** és a **Pacman** megalkotója |
| **Ian Murdock** | A **Debian** alapítója (1993) |
| **Lance Davis** | A **CentOS** fejlesztője |

## A Unix/Linux története röviden

- **Linux verziószámozás (1994-től):** 3 szám, pl. `1.0.0`
  - 1. szám: nagyobb fejlesztések
  - 2. szám: **páros = stabil**, **páratlan = fejlesztői** változat
  - 3. szám: apróbb változások
- Az internetes ipar az **Apache** miatt fedezte fel a Linuxot.
- A nagy kérdés az volt, hogy lesz-e a Linux a **Microsoft** kihívója a PC-ken. Ehhez a **GNOME** és a **KDE** járult hozzá a legtöbbel.

## BSD / FreeBSD

- A **FreeBSD** nyílt forráskódú rendszer, amely a **Berkeley Software Distribution (BSD)** Unix-változaton alapul.
- Célja: **stabilitás, teljesítmény, biztonság**, ezért szervereken és hálózati alkalmazásoknál népszerű.
- Jellemzői:
  - nagy terhelést és párhuzamos feldolgozást jól kezel
  - biztonság: **ACL** (Access Control Lists) és **jails** (elszigetelés)
  - **Ports** rendszer a csomagkezeléshez
  - kiváló dokumentáció, erős közösség
- Asztali gépen, szerveren, beágyazott rendszerben és felhőben is használható.

## Linux kontra Windows

| # | Szempont | Linux | Windows |
|---|---|---|---|
| 1 | **Licenc** (a fő különbség) | Szabadon letölthető, korlátlanul telepíthető és fejleszthető | Korlátozott telepítésszám, visszafejteni tilos |
| 2 | **Telepítés, használat** | Sokáig a „guruk” terepe („csak föl kell mountolni!”) | Nem szakértőknek készült, mindent felismer |
| 3 | **Stabilitás** | Kb. Windows 98-ig sokkal stabilabb volt | Ma már alig van különbség |
| 4 | **Szerver vs. kliens** | A szervereken erős, az internet webszervereinek túlnyomó többsége linuxos | A kliens gépeken egyeduralkodó |
| 5 | **Biztonság** | A nyílt forráskód miatt gyors hibajavítás (max. hetek). Jogosultsági rendszer: tulajdonos, csoport, többiek, így a vírusnak nincs írási joga | 6–12 havonta szervizcsomag. A dia szerint nincs ilyen jogosultsági rendszer |
| 6 | **Frissítés** | Az összes telepített programot frissíti | Az Update csak a Microsoft-programokat és a drivereket |
| 7 | **Gépigény** | Régi és gyenge gépen is fut (minimalista disztrók) | Magasabb igény, modern hardverre optimalizált |

## Linux disztribúciók

- **Disztribúció:** egy készítő által összeállított csomag, amely egy GNU/Linux alaprendszerből és válogatott, testre szabott programokból (gyakran egyedi kernelből) áll. A szempont lehet a célközönség, a felhasználás célja, a hardver, a kezelhetőség, a biztonság stb.
- A sokféleség **kompatibilitási problémákat** okoz (eltérő bináris formátumok, indexelés). Segítő szabványok: **Linux Standard Base (LSB)** és **Filesystem Hierarchy Standard (FHS)**.
- **Főbb disztribúciók:** Arch Linux, Debian, Elementary OS, Fedora, Red Hat, CentOS, Gentoo, Kali Linux, KDE neon, Linux Mint, Mageia, Manjaro, Slackware, SuSE, Ubuntu, Zorin, **blackPanther OS (magyar)**.

### Áttekintő táblázat

| Disztró | Alap / eredet | Csomagkezelő | Lényeg |
|---|---|---|---|
| **Arch Linux** | Független, Judd Vinet, 2001/2002 | **Pacman** | x86-64, haladóknak, **KISS** elv („Keep It Simple, Stupid”), telepítőprogram nélkül, ezért „nehéznek” tartják. Ihlette: Slackware, Polish Linux Distribution, CRUX |
| **Debian GNU/Linux** | Ian Murdock, 1993 | fejlett (apt/dpkg) | Teljesen ingyenes, **Debian szabad szoftver irányelvek**, **Debian társadalmi szerződés**. Ágai: stable / testing / unstable. GNU Hurd port is készül |
| **Elementary OS** | Ubuntu | – | Csak 64 bites, **Pantheon** felület (GNOME-alapú), **Epiphany** böngésző, személyes és irodai célra |
| **Red Hat (RHEL)** | – | **RPM** (elsőként használta) | A Red Hat Linux 9 volt az utolsó (2006-ig Fedora Legacy). Utódja a fizetős **RHEL**. Telepítő: **Anaconda**, tűzfal: **Lokkit**. Szerzői jogok miatt nincs MP3/NTFS. RPM-re épült: Mandriva, Yellow Dog, ASPLinux |
| **Fedora** | Red Hat + közösség | RPM | Az **RHEL alapja**, csak szabad szoftver az alaptelepítésben |
| **CentOS** | RHEL forráscsomagokból (Lance Davis) | RPM | 100%-ban binárisan kompatibilis az RHEL-lel, Red Hat branding nélkül. **2021-ben megszűnt**, az utód a **CentOS Stream** |
| **Gentoo** | Független | **Portage** | Forrásból fordít, maximálisan optimalizálható, alkalmas forkolásra |
| **Kali Linux** | Debian | – | Digitális kriminalisztika és **behatolásvizsgálat**. Fenntartó: **Offensive Security**. Eredeti név: Kernel Auditing Linux. Kb. **600** pentest eszköz |
| **Linux Mint** | Ubuntu (ill. **LMDE**: Debian testing) | – | Ír fejlesztés, asztali gépekre. Felületek: Cinnamon, MATE, Xfce. Codecek alapból |
| **Manjaro** | Arch | Pacman | Rolling release, 3 ág: instabil / tesztelői / stabil |
| **Slackware** | SLS Linux | `.txz` csomagok | Az egyik legrégebbi. KISS elv, gyors és stabil, de nem felhasználóbarát. **BSD-szerű** init szkriptek. Nem kezeli a függőségeket |
| **SUSE** | Németország, **Novell** tulajdon | – | Termékek: **SLES** és **SLED**. A **SLES 8** IBM szerveren az első Linux **Common Criteria (ISO 15408)** minősítéssel. A Desktop Linux Consortium alapító tagja |
| **Ubuntu** | Debian, **Canonical Ltd.** | apt | Könnyű használat. A név afrikai szó: „emberiesség másokkal szemben”, „azért vagyok, mert mi vagyunk”. Alapból minden port zárva |
| **blackPanther OS** | Magyar, RPM-alapú, 2002 | RPM | Windows-alternatíva magyaroknak. Magyar parancskészlet (`parancsok`), **NAV-kompatibilis számlázó**, 2023-ban ChatGPT-integráció |

### Debian ágai
- **stable**: ajánlott verzió, főleg biztonsági frissítésekkel, gyakran régebbi programokkal.
- **testing**: a következő stable „váróterme”, ide azok a csomagok kerülnek az unstable-ből, amelyekben egy ideig nem jött elő hiba.
- **unstable (Sid)**: a legfrissebb, teszteletlen programok („bleeding-edge”), csak bátraknak.
- **Debian-alapú disztrók:** Ubuntu (Kubuntu, Xubuntu, Edubuntu…), Linux Mint, Aptosid, Knoppix (Live CD), Linspire/Freespire, CrunchBang (megszűnt), BunsenLabs, LMDE, MEPIS, **Raspbian** (Raspberry Pi), SparkyLinux (lengyel, rolling).

### Fedora 5 fő kiadása (a Fedora 30 óta)
**Workstation** (munkaállomás), **Server**, **CoreOS** (felhő/konténer), **Silverblue** (PC, CoreOS-szerű technológiával), **IoT**. Továbbá: **Spins** (más asztali környezettel) és **Fedora Labs** (témaspecifikus csomagok).

### Kali Linux ismert eszközei
**Armitage** (grafikus támadáskezelő), **Nmap** (portszkenner), **Wireshark** (csomagelemző), **Metasploit** (pentest keretrendszer), **John the Ripper** (jelszótörő), **Sqlmap** (SQL injection), **Aircrack-ng** (Wi-Fi), **Burp Suite**, **OWASP ZAP** (webes szkennerek).

### Linux Mint saját eszközei
**MintUpdate** (frissítések 1–5-ös biztonsági szinttel), **Mint4win** (telepítés Windows alá kipróbálásra), **Driver Manager**, **Control Center**.

### Ubuntu
- **Hivatalos változatok:** Edubuntu (iskola), **Kubuntu** (KDE), **Lubuntu** (LXQt, a legkisebb erőforrásigény), **Xubuntu** (Xfce), Ubuntu Budgie, Ubuntu Cinnamon, Ubuntu Kylin (kínai), Ubuntu MATE, Ubuntu Studio (multimédia), Ubuntu Server, Ubuntu Unity, Ubuntu Cloud, Ubuntu for IoT.
- Előtelepített programok: LibreOffice, Firefox, Empathy, Shotwell.
- A szoftvereket licenc és támogatottság szerint **4 komponensbe** sorolják (a lista a dián csak képként szerepel).
- **Minimális rendszerigény:** 2 GHz-es kétmagos CPU, **4096 MiB RAM** (virtuális gépen 2048 MiB), **25 GB** tárhely (minimum 8,6 GB), 3D GPU legalább 256 MB VRAM-mal, 1024×768-as kijelző, USB/DVD a telepítéshez.

## A Linux kernel

- Unix-szerű, **monolitikus**, ugyanakkor **moduláris** kernel (a modulok újraindítás nélkül be- és kitölthetők).
- Eredetileg az **Intel 386**-ra készült (a védett mód tanulmányozására), ma rengeteg architektúrán fut (x86, x86-64, ARM, PowerPC, SPARC, MIPS, IA-64, S/390, Alpha, Motorola 68000 stb.).
- **C nyelven** íródott, licence **GNU GPL v2**. Támogatói többek között az IBM, az Intel és a Red Hat.
- **Feladatai:**
  - **memóriakezelés**
  - **folyamatkezelés** (ütemezés, többfelhasználós és többfeladatos működés)
  - **hardverabsztrakció** (a programok a kernelen keresztül érik el az I/O eszközöket)
  - **hálózat** (TCP/IP)
  - **fájlrendszerek** (ext4, XFS, Btrfs…)

## A Linux desktop fejlődése

1. **Kezdetek (1990-es évek eleje):** csak kernel és parancssor. Az alap grafikus réteg az **X Window System (X11)**.
2. **Első asztali környezetek (90-es évek közepe):** **KDE (1996)**, az első jelentős DE. **GNOME (1997)**: a KDE-re adott válasz, szabadabb licenccel.
3. **Klasszikus korszak (2000-es évek eleje):** KDE és GNOME dominál (Red Hat, Mandrake, Debian, Ubuntu). Ablakkezelők: **Enlightenment, Window Maker, Fluxbox**.
4. **3D effektek (2005–2010):** **Compiz**, **Beryl**, majd **Compiz Fusion**. **Unity** (Ubuntu, 2010).
5. **Modern környezetek (2010-es évek):** **GNOME 3** („Activity Overview”), **KDE Plasma 5**. Könnyű asztalok: **Xfce, LXDE, LXQt**. Megjelenik a **Wayland** az X11 utódjaként.
6. **Jelenkor (2020-as évek):** **PipeWire** (hang és videó), **Flatpak** és **Snap** (konténeres, disztribúciófüggetlen csomagok), **GNOME 40+**, **KDE Plasma 6**.
7. **Jövő:** teljesítmény, biztonság, **gaming** (a **Valve Steam Deck** Linux-alapú), **AI-integráció**, adaptív felületek.

---

# 2. rész – UNIX/Linux használat, shell, bash

## A UNIX tulajdonságai
- **Többfelhasználós (multiuser):** privát munkaterület, egyszerre több felhasználó dolgozhat.
- **Többfeladatos (multitask):** több program futhat egy időben.
- **Hálózati támogatás:** kommunikáció, fájlrendszer és grafikus felület is elérhető hálózaton át.
- **Biztonságos:** jelszavas belépés, korlátozható kritikus műveletek, hozzáférési jogok, naplózás.
- Stabil fájlrendszer, sok apró segédprogram, jól programozható, **multiplatform**.

## A UNIX felépítése
- Rétegek: **hardver**, **kernel** (erőforrás-kezelés, programfuttatás, fájlrendszer), **segédprogramok és shell**, **alkalmazások**. A UNIX-ot lényegében a kernel és a segédprogramok/shell alkotja.
- A felhasználók (**user**) **csoportokba** (group) tartoznak.
- A **root** a rendszergazda (superuser), aki **korlátozás nélkül** bármit megtehet, ezért óvatosan kell használni.

## Parancsok használata, segítség
- Általános alak: `PARANCS -opciók --hosszú-opció PARAMÉTEREK`
- A kis- és nagybetű **különbözik** (a parancsnevekben és az opciókban is).
- `-` után egybetűs opció(k) állnak, `--` után egy hosszú opció.
- Segítség: `-h`, `-?`, `--help`, `man PARANCS`, `info PARANCS` (`man man`, `info info`).
- **man billentyűk** (a `less`/`more` lapozó jeleníti meg): `SPACE`/`PgDn` előre, `b`/`PgUp` vissza, `g` az elejére, `G` a végére, `/` keresés, `n` következő találat, `q` kilépés, `h` súgó.
- **info billentyűk:** `?` súgó, `n`/`p` következő/előző téma, `u` egy szinttel feljebb, `l` vissza a legutóbbi témára, `q` kilépés.

## Terminálok
- 6 szöveges **virtuális terminál**: `ALT+F1…F6` (grafikus módból `CTRL+ALT+F1…F6`). A grafikus felület alapesetben a **7.** terminál (`ALT+F7`).
- Kilépés: `exit` vagy `CTRL+D`. Minden bejelentkezésből külön ki kell lépni.
- Terminálemulátorok: **xterm** (nem javasolt), **Konsole** (KDE), **gnome-terminal**.
- A **prompt** általában `$`-re végződik, és a felhasználót, a gépnevet és az aktuális könyvtárat mutatja.

## Állományrendszer
- **Linuxban minden állomány**, még a külső eszközök is.
- Típusok: **közönséges** (bájtsorozat) és **speciális**: könyvtár (directory), eszköz (device), szimbolikus lánc (symlink), nevesített cső (FIFO), socket.
- **Hierarchikus fastruktúra.** Az alkönyvtárat tartalmazó könyvtár a **szülő**.
- **Fájl tulajdonságai:** méret, típus, név (legfeljebb **255** karakter, kis- és nagybetűérzékeny), **ponttal kezdődő név = rejtett**, tulajdonos (`chown`), csoport (`chgrp`), 3 dátum (létrehozás, hozzáférés, módosítás), jogok (`chmod`, `umask`).

### Hozzáférési jogok
| Jog | Fájlnál | Könyvtárnál |
|---|---|---|
| **r** (read, 4) | olvasható | tartalma listázható |
| **w** (write, 2) | módosítható | lehet benne fájlt létrehozni és törölni |
| **x** (execute, 1) | futtatható | be lehet lépni, a tartalma elérhető |

- Három felhasználói kör: **u** (tulajdonos), **g** (csoport), **o** (többiek). **a** = mindhárom (ugo).
- `chmod` **szimbolikus** alakja: `u+x`, `go-w`, `a=r`. A `+` engedélyez, a `-` tilt, az `=` pontosan ezt állítja be. Az `X` feltételes végrehajtási jog (csak könyvtárra vagy eleve futtatható fájlra).
- `chmod` **numerikus** alakja: 3 számjegy (u, g, o), mindegyik a 4 + 2 + 1 összege. Pl. `chmod 755` = `rwxr-xr-x`, `chmod 644` = `rw-r--r--`.
- `-R`: rekurzív módosítás.

### Elérési utak
- `/` a gyökérkönyvtár, `~` a saját könyvtár, `~felhasználó` egy másik felhasználóé, `.` az aktuális, `..` a szülő könyvtár.
- **Abszolút** út: `/`-rel (vagy `~`-mal) kezdődik. Minden más **relatív**.

### Fontos rendszerkönyvtárak (`man 7 hier`)
| Könyvtár | Tartalom |
|---|---|
| `/boot` | a rendszerindításhoz szükséges fájlok |
| `/bin`, `/sbin`, `/usr/bin`, `/usr/sbin` | futtatható programok |
| `/dev` | eszközállományok |
| `/etc` | beállítások, adminisztrációs fájlok |
| `/home` | a felhasználók könyvtárai |
| `/lib` | függvénykönyvtárak |
| `/mnt` | felcsatolt külső fájlrendszerek |
| `/opt`, `/var` | vegyes adatok és programok |
| `/tmp` | ideiglenes fájlok |
| `/usr` | a felhasználók közös adatai és programjai |

### Fizikai szerveződés
- **Boot block** (0. blokk): a UNIX-ot betöltő rövid program.
- **Superblock** (1. blokk): a fájlrendszer adatai.
- **Inode-tábla.** Az **inode** egy fájl minden fontos adatát tárolja: méret, típus, tulajdonos, jogok, 3 dátum, lemezblokkok, láncszám. Egyedi sorszáma van, és **a fájl valójában az inode**.
- A könyvtár egy speciális fájl, amely **név és inode-szám párokat** tartalmaz.

## Parancsok fájlokra és könyvtárakra

| Művelet | Fájl | Könyvtár |
|---|---|---|
| Váltás | – | `cd` |
| Létrehozás | `cat > fájl`, `touch`, `echo 'x' > fájl`, szerkesztők | `mkdir` |
| Másolás | `cp` | `cp -r` |
| Átnevezés, mozgatás | `mv` | `mv` |
| Törlés | `rm` (`-f` kérdés nélkül, végleges!) | `rmdir` (üres), `rm -r` |
| Megjelenítés | `cat`, `less`, `more`, `od`/`xd` (oktális/hexa) | `ls` |
| Egyéb | `file` (típus), `touch`, `basename`, `dirname` | `du`, `pwd` |

- Szövegszerkesztők: pico, joe, nano, **vim**, xedit, nedit, xemacs. Fájlkezelő: **mc** (Midnight Commander).
- `touch`: üres fájlt hoz létre, vagy a dátumot az aktuálisra állítja.
- `du`: foglalt hely 512 bájtos blokkokban (`-k`: KB-ban). `pwd`: az aktuális könyvtár abszolút útja.
- `basename /a/b/c.txt` → `c.txt`, `dirname /a/b/c.txt` → `/a/b` (egyik sem ellenőrzi, hogy az út létezik-e).

### Az `ls` parancs
- `-a` rejtett fájlokkal is, `-l` hosszú lista, `-1` egy oszlopban, `-C` több oszlopban, `-d` a könyvtárat magát listázza (nem a tartalmát), `-R` rekurzív, `-r` fordított sorrend.
- Ha a kimenet csőbe vagy fájlba megy, automatikusan egyoszlopos.
- **`ls -l` oszlopai:**
  1. típus és jogok
  2. láncszám (könyvtárnál az alkönyvtárak száma)
  3. tulajdonos
  4. csoport
  5. méret bájtban
  6–8. módosítás dátuma
  9. név (symlinknél `lánc -> eredeti`)
- A lista előtt egy `total N` sor áll (KB-ban).
- **A 10 karakteres jogszó** első karaktere a típus: `-` közönséges, `d` könyvtár, `l` symlink, `c` karakteres eszköz, `b` blokkos eszköz, `p` FIFO, `s` socket. Utána `rwx` hármasok jönnek: tulajdonos, csoport, többiek.

### Fájlnévminták (glob, „joker-karakterek”)
- `*` tetszőleges szöveg (az üres is), `?` pontosan egy karakter, `[abc]` a halmaz egy eleme, `[a-z]` tartomány, `[^abc]` a halmazon kívüli karakter.
- A rejtett fájlok kezdő pontját mindig ki kell írni (`.*`).
- Példák: `*/` minden nem rejtett alkönyvtár, `*.jpg` a jpg fájlok, `*.*` a pontot tartalmazó nevek.
- **TAB**: névkiegészítés (dupla TAB: a lehetőségek listája).

### Eszközök
- **Blokkos eszköz:** floppy, merevlemez, CD-ROM, pendrive. **Karakteres eszköz:** terminál, nyomtató, egér, hangkártya.
- `/dev/null` („szemetesláda”), `/dev/stdin`, `/dev/stdout`, `/dev/stderr`, `/dev/tty`.
- Parancsok: `tty`, `tset`, `stty`, `chvt N`, `mount`/`umount` (felcsatolás és leválasztás), `df` (szabad hely), `mknod`.

### Láncolás (link) – `ln EREDETI LÁNC`
| | **Merev lánc (hard link)** – `ln` | **Szimbolikus lánc (soft link)** – `ln -s` |
|---|---|---|
| Mire mutat? | Ugyanarra az **inode**-ra | Az eredeti fájl **nevére** |
| Láncszám | Eggyel nő | Nem változik |
| Az eredeti törlése után | A lánc tovább él | A lánc **érvénytelenné** válik |
| Könyvtárra, más fájlrendszerre | **Nem** használható | Használható |
| `ls -l` | Közönséges fájlnak látszik | `l` típus, `lánc -> eredeti` |

## Be- és kimenetek, átirányítás, cső
- Minden programnak van **stdin** (alapból billentyűzet), **stdout** (képernyő) és **stderr** (képernyő). A bemenet végét `CTRL+D` jelzi.

| Jelölés | Jelentés |
|---|---|
| `< fájl` | stdin a fájlból |
| `> fájl` | stdout a fájlba (felülírja) |
| `>> fájl` | stdout a fájl végéhez fűzve |
| `2> fájl` | stderr a fájlba |
| `&> fájl` | stdout és stderr ugyanabba a fájlba |
| `2>&1` | a stderr oda megy, ahová a stdout |
| `1>&2` | a stdout oda megy, ahová a stderr |

- Több átirányítás **balról jobbra** hajtódik végre.
- **Cső (pipe):** `prog1 | prog2`. Az első stdout-ja a második stdin-je lesz, köztes fájl nélkül. A cső az átirányítások előtt jön létre.
- `tee fájl`: a csővezeték „megcsapolása” (kiírja a képernyőre és a fájlba is).

## Felhasználói információk
- `who` (bejelentkezettek), `who am i`, `whoami`, `w` (részletesebb), `groups`, `finger` (`chfn` a módosításához).
- **`/etc/passwd`** (7 mező, `:`-tal elválasztva): azonosító, kódolt jelszó, (UID, GID), teljes név, saját könyvtár, shell. Leírás: `man 5 passwd`.
- **`/etc/group`**: a csoportok listája.
- `login`, `rlogin` (távoli), `passwd` (jelszó, másét csak a root állíthatja), `gpasswd`, `newgrp`.

## Segédprogramok és hasznos parancsok
- Kommunikáció: `write`, `talk`, `news`, `mail`, `sendmail`, `pine`.
- Hálózat: `ping`, `traceroute`, `telnet`, `ssh`, `ftp`, `sftp`.
- Matematika: `expr`, `bc`, `awk`, `factor`, `seq`.
- Nyomtatás: `lpr`, `pr`. Keresés szövegben: `grep`, `awk`. Fájlkeresés: `locate`, `find`. Rendszerinfó: `uname`, `arch`.
- Archiválás és tömörítés: `tar`, `zip`/`unzip`, `gzip`/`gunzip`, `bzip2`/`bunzip2`.
- `date` (a beállítás csak rootként), `sleep N`, `echo` (`-e` escape-ek: `\n`, `\t`, `\\`; `-n` sortörés nélkül), `printf`, `clear`.

## Szűrők
- **Szűrő (filter):** program, amely a bemenetét átalakítja, és az eredményt kiírja. Gyakran csővezetékben használjuk.
- `wc`: sorok, szavak és bájtok száma (`-l`, `-w`, `-c`). Több fájlnál a végén `total` sor is van.
- `sort`: rendezés. `-n` numerikus, `-r` csökkenő, `-u` egyedi sorok, `-f` kis- és nagybetű egyenértékű, `-b` a vezető szóközök figyelmen kívül.
- `head` / `tail`: az első/utolsó 10 sor (`-n N`, `-c N`; `tail -n +N` az N. sortól kezdve).
- `tac` (fordított sorrend), `cmp`, `diff` (összehasonlítás), `cut` (kivágás), `tr` (karaktercsere és -törlés), `uniq` (egymás utáni ismétlődések kiszűrése), `col -b` (man kimenet fájlba mentéséhez).
- `dos2unix` / `unix2dos`: sortörés-konverzió. UNIX: **LF (10)**, DOS: **CR+LF (13+10)**.

## A shell
- **Shell (héj, burok):** a kernel és a felhasználó közötti közvetítő, **parancsértelmező**.
- Fajtái: `/bin/sh` **Bourne Shell** (a legősibb), `/bin/csh` **C Shell**, `/bin/ksh` **Korn Shell**, `/bin/bash` **Bourne Again SHell**.
- Shellváltás: `chsh`. Kilépés: `exit` vagy `CTRL+D`.
- **Feladatai:** parancssorkezelés, jobkezelés, átirányítás, cső, alias, mintaillesztés, névkiegészítés, **scriptek**, vezérlési szerkezetek, környezet és környezeti változók (`~/.profile` minden bejelentkezéskor lefut).
- **Futtatókörnyezet:** átirányítások, aktuális könyvtár, környezeti változók.
- Az **alshell (subshell)** örökli a szülő környezetét, de **nem módosíthatja** azt.
- **A bash két módja:**
  - **interaktív:** prompt, parancselőzmények a FEL/LE nyilakkal
  - **script (nem interaktív):** a parancsokat fájlból olvassa

### Speciális karakterek és quoting
- Speciális karakterek: `| < > >> ~ ? * << ( ) (( )) [ ] { } || & && $ # \ ` ' " ! ; ;;` és a szóköz, tabulátor, sortörés.
- `\x`: a következő karaktert közönségesként kezeli. Sor végén: a parancs a következő sorban folytatódik.
- `'…'`: **minden** karakter közönséges, még a `\` is.
- `"…"`: csak a `$`, a `` ` `` és a `\` marad speciális, és **nincs szavakra bontás** (egy szó lesz).
- `#`: megjegyzés a sor végéig.
- **Szavakra bontás:** a szóköz és a tab szóhatároló.
- Ha a parancs nevében nincs `/`, a shell a **PATH**-ban keresi.

### Kilépési státusz és parancslisták
- A **0 a siker**, a nem nulla hibát jelez. Értéke a `$?`-ben van. `exit N` kilép, `! PARANCS` tagadja a státuszt.

| Szerkezet | Jelentés |
|---|---|
| `p1 \| p2` | csővezeték (a státusz az utolsó parancsé) |
| `p &` | futtatás a háttérben |
| `p1 ; p2` | egymás után |
| `p1 && p2` | p2 csak akkor fut, ha p1 sikeres (ÉS) |
| `p1 \|\| p2` | p2 csak akkor fut, ha p1 sikertelen (VAGY) |
| `{ lista; }` | csoport az **aktuális** shellben |
| `( lista )` | csoport **alshellben** |
| `` `parancs` `` vagy `$(parancs)` | **parancsbehelyettesítés** (a parancs kimenete kerül a helyére) |

### Változók és környezet
- `NÉV=ÉRTÉK` (az `=` körül **nincs szóköz**). Az érték mindig szöveg. Behelyettesítés: `$NÉV` vagy `${NÉV}`.
- `unset`, `set`/`printenv` (listázás), `read NÉV` (beolvasás), `export NÉV` (az alshell is örökli).
- Fontos változók: **HOME**, **LANG**, **MAIL**, **PATH** (`:`-tal elválasztva, a `.` **nincs** benne), **PS1**/**PS2** (promptok), **SHELL**, **TERM** (pl. vt100), **USER**.

### Shell scriptek
- Első sor: `#!/bin/bash` (**sha-bang**, parancsértelmező fejléc).
- Futtatás:
  - `bash script` (alshellben)
  - `chmod +x script` után `./script` (ez az ajánlott; a `./` kell, mert a PATH nem tartalmazza a `.`-ot)
  - `. ./script` vagy `source ./script` (az aktuális shellben fut)
- **Paraméterek:** `$1…$9`, `${10}`. `shift` léptet.
- **Speciális paraméterek:** `$*` (az összes paraméter), `$#` (a paraméterek száma), `$0` (a script neve), `$?` (az utolsó kilépési státusz), `$$` (PID).
- Indirekció: `${!NÉV}`. `${PAR:-x}` alapértelmezett érték, `${PAR:+x}` alternatív érték, `${NÉV:=x}` alapérték beállítása.

### Feltételek: `test KIF` vagy `[ KIF ]`
- Logikai műveletek: `!` (tagadás), `-a` (ÉS), `-o` (VAGY), `( )`.
- Fájlvizsgálat: `-e`/`-a` létezik, `-f` közönséges fájl, `-d` könyvtár, `-h` symlink, `-r`/`-w`/`-x` olvasható/írható/futtatható.
- Szövegek: `-z` üres, `-n` nem üres, `==`, `!=`.
- Számok: `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge`.

### Aritmetika
- `expr 3 + 4`: szóközökkel, csak egész számokkal, `+ - * / %`. A shell speciális karaktereire vigyázni kell (pl. `\*`).
- `$(( KIF ))`: C-szerű operátorok (`++`, `**` hatvány, `&&`, `?:` stb.), `$` nélküli változókkal is. **Ez az ajánlott.**

### Vezérlési szerkezetek
```bash
for NEV in alma korte szilva; do echo "$NEV"; done
for ((i=1; i<=10; i++)); do echo $i; done
while [ $n -gt 0 ]; do n=$((n-1)); done     # amíg a feltétel igaz
until [ $n -eq 0 ]; do ...; done            # amíg a feltétel hamis
if [ -f "$f" ]; then ...; elif ...; then ...; else ...; fi
case "$x" in
  a*|b*) echo "a vagy b";;
  *)     echo "egyéb";;
esac
```
- `break` és `continue` a legbelső ciklusra vonatkozik. A `case`-ben **nem kell `break`** (csak az első illeszkedő ág fut le), de a `;;` kötelező.

## Reguláris kifejezések (regex)
- **Nem azonos** a fájlnévmintákkal: a glob létező fájlnevekre illeszkedik, a regex egy szöveg részére. Ugyanazoknak a karaktereknek itt más a jelentése.
- Mindig a **legkorábban kezdődő, ezen belül a leghosszabb** részre illeszkedik. Kis- és nagybetűérzékeny. A parancssorban `'…'` közé érdemes tenni.
- Nem „mindenható”: pl. nincs olyan regex, amely pontosan az N db „a” után N db „b” alakú szövegekre illeszkedik.
- **Atomok:** `.` bármely karakter, `[halmaz]`, `[a-z]`, `[^halmaz]`, `^` a sor eleje, `$` a sor vége, `\x` escape, `(KIF)` csoport.
- **Ismétlés:** `*` (0 vagy több), `+` (legalább 1), `?` (0 vagy 1), `{n}`, `{n,}`, `{n,m}`.
- **Összefűzés:** egymás mellé írás. **Alternáció:** `|`.
- **Erősség:** iteráció > konkatenáció > alternáció.

### grep
- `grep 'REGEX' fájl`
- Opciók: `-E` kiterjesztett regex (= `egrep`, **ajánlott**), `-F` fix szöveg (= `fgrep`), `-i` kis- és nagybetű mindegy, `-v` a nem illeszkedő sorok, `-c` darabszám, `-n` sorszámmal, `-o` csak az illeszkedő rész, `-w` egész szó, `-r`/`-R` rekurzív, `-e` (ha a minta `-`-szal kezdődik), `-f fájl`.
- `-E` nélkül **alap (basic) regex**: ott a `( ) { } | ? +` közönséges karakter, és `\(` `\)` stb. a speciális.

## awk
- `awk 'PROGRAM' fájl` vagy `awk -f progfájl`. A GNU változat a **gawk**. Script fejléc: `#!/bin/awk -f`.
- A program **szabályokból** áll: `MINTA { AKCIÓ }`. A bemenet **rekordokra** (sorokra) és **mezőkre** (szavakra) bomlik.
- Ha nincs minta, minden sorra lefut. Ha nincs akció, az `{print}`. A `{}` az üres akció.
- **Minták:** `/regex/`, `$2 ~ /regex/`, `!~`, relációk, `&&`, `||`, `!`, tartomány `M1,M2`, **BEGIN** (a feldolgozás előtt egyszer), **END** (utána egyszer).
- **Változók:** nem kell deklarálni, a típus dinamikus. Konverzió: szöveg + 0 → szám, szám "" → szöveg. Asszociatív tömbök: `t[index]`, `in`, `delete`.
- **Beépített változók:**

| Változó | Jelentés |
|---|---|
| `NR` | rekord sorszáma összesen |
| `FNR` | rekord sorszáma az aktuális fájlban |
| `NF` | mezők száma (`$NF` az utolsó mező) |
| `FS` / `OFS` | bemeneti / kimeneti mezőhatároló (alapból szóköz) |
| `RS` / `ORS` | bemeneti / kimeneti rekordhatároló (alapból sortörés) |
| `FILENAME` | az aktuális fájl neve |
| `IGNORECASE` | ha nem nulla, nincs kis- és nagybetű-különbség |

- `$0` az egész rekord, `$1…` a mezők, `$(2*3)` a 6. mező.
- **Függvények:** `sin`, `cos`, `sqrt`, `exp`, `log`, `int`, `length`, `index`, `substr`, `split`, `tolower`, `toupper`.
- **Utasítások:** `if`/`else`, `while`, `do…while`, `for`, `for (i in tömb)`, `break`, `continue`, `next`, `exit`, `print`, `printf`, `getline nev < "-"` (beolvasás).
- Hamis érték az **üres sztring és a 0**, minden más igaz.
- Példa (az első oszlop maximuma és minimuma):
```awk
NR == 1 { m = $1; p = $1 }
$1 >= m { m = $1 }
$1 <= p { p = $1 }
END     { print "Max = " m, " Min = " p }
```

## Processzek és munkafolyamatok
- **Processz:** futó programpéldány saját adatterülettel, egyedi **PID**-del.
- **Job (munkafolyamat):** a shellből indított processz(ek). A csővezeték elemei egy jobot alkotnak.
- **Állapotok:**
  - **előtér**: pontosan 1 lehet, csak ez olvashat a billentyűzetről
  - **háttér**: ha a terminált próbálja elérni, felfüggesztődik
  - **felfüggesztett (stopped)**
- A **gyerekprocessz** egy processz által indított processz (pl. minden alshell). Ha a szülő nem állítja le, **zombi** processz keletkezhet.
- Parancsok: `ps`, `jobs`, `%N` (hivatkozás jobra), `CTRL+Z` (felfüggesztés), `fg %N`, `bg %N`, `parancs &`, `CTRL+C` (leállítás), `kill PID` / `kill %N`.
- A root bármely processzt leállíthatja, a többi felhasználó csak a sajátjait.

### Szignálok (`man 7 signal`)
| Szignál | Szám | Jelentés |
|---|---|---|
| SIGINT | 2 | leállítás (mint a CTRL+C) |
| SIGKILL | **9** | **erőszakos** leállítás, nem hagyható figyelmen kívül |
| SIGTERM | 15 | leállítás (a `kill` **alapértelmezése**) |
| SIGCONT | 18 | folytatás a háttérben (mint a `bg`) |
| SIGSTOP | 19 | felfüggesztés (mint a CTRL+Z), nem hagyható figyelmen kívül |

- `kill -SZIGNÁL AZON` (az `-1` azonosító minden processzt jelent), `killall -SZIGNÁL parancsnév`.
- **Processzfelügyelet:** `chroot`, `env`, `nice`/`renice` (prioritás), `nohup` (kijelentkezés után is fut), `su`, `sudo`, `at` (egyszeri időzítés), `cron`/`crontab` (ismétlődő), `fuser`, `time`.

---

# 3. rész – Windows- és kiberbiztonság

*Előadó: **Németh Richárd**.*

**Ajánlott irodalom:**
- Bányász P. (2019): *Social engineering and social media*
- Deák V. (2017): *Számítógép-alapú social engineering támadási technikái*
- Kelemen R. és Németh R. (2019): *Vulnerabilities of the Cyberspace Due to Its Social Nature*
- Kovács László (2018): *A kibertér védelme*
- Kevin Mitnick és W. L. Simon: *A megtévesztés művészete* (2003), *A behatolás művészete* (2006)
- Shu, Kai et al. (2020): *Disinformation, Misinformation, and Fake News in Social Media*

## Információelméleti alapok
- **Adat, információ, tudás:** nem szinonimák.
  - **Adat:** a valóságot tükrözi, még nem értelmezett, de értelmezhető. Tények formalizált ábrázolása. Pl. súly, ár, egy hallgató neve.
  - **Információ:** feldolgozott, szervezett, strukturált adat, amely **csökkenti a bizonytalanságot** és a döntések alapja. Pl. órarend, diagram, jegyátlag.
  - **Tudás:** kontextusba helyezett, hasznosított információ („amikor hasznát vesszük”). Pl. térképolvasás, sakk.
- **Adatfajták:** karakteres, valós szám, szöveges, intervallum, strukturált számsor (irányítószám, telefonszám), multimédia (kép, hang, mozgókép).
- **Adatminőség jellemzői:** tartalom, pontosság, időszerűség, megújíthatóság, összeillőség, épség, megbízhatóság, ár.
- **Az adat értéke:** az előállítás költsége, a pótlás költsége, az eladási ár, az elvesztés okozta kár (elmaradt haszon, kártérítés, hírnév, bizalom).
- **Adatminőségi hibák:** hiányzó adat, ködös definíció, helytelen érték.
- **Adatforrás:**
  - **elsődleges (primer):** célzott gyűjtés, pl. kérdőív, interjú, kísérlet
  - **másodlagos (szekunder):** korábban gyűjtött adat. Külső (KSH, sajtó) vagy belső (eladási adatok, adatbank)
- **Big Data:** komplex technológiai környezet hatalmas adatmennyiség feldolgozására.
  - **3V + 1:** volume (méret), velocity (gyorsaság), variety (változatosság) + **veracity** (minőség). Továbbiak: value, variability, visualisation.
  - Forrásai: emberi tevékenység, üzleti folyamatok, gépek (logok, IoT, szenzorok).
  - Előnyei: olcsó tárolás, gyors és valós idejű feldolgozás.
  - Hátrányai: zavaros fogalom, szakértelmet igényel, strukturálatlan adat, adatvédelmi gondok, magas költség.
  - Felhasználás: bankszektor, oktatás (Neptun, Moodle), sport, gyártás, e-kereskedelem, közlekedés.
- **IoT (Dolgok internete):** internethez vagy felhőhöz kötött eszközök, szenzorok, adatgyűjtésre és -továbbításra.
- **Információmenedzsment:** információ létrehozása, rendezése, frissítése, visszanyerése. Explicit, másolható, IT-eszközökre épül.
- **Tudásmenedzsment:** a tudás létrehozása, megosztása, felhasználása. Hallgatólagos, nehezen másolható, az emberi tényezőre épül.
- **Digitális:** bináris (0/1) tárolás és feldolgozás.
  - **Digitizáció:** digitális adatok képzése
  - **Digitalizáció:** digitális folyamatok és termékek kialakítása
  - **Digitális transzformáció:** új üzleti modellek digitális technológiával
- **Ipar 4.0:** adatalapú ökoszisztémák.

## A kibertér
- **Kibernetika:** a görög *kübernétész* (kormányos) szóból. **Norbert Wiener, 1946**: *Kibernetika vagy szabályozás és hírközlés élőlényekben és gépekben*.
- **„Kibertér” szó:** **William Gibson, 1984**, *Neurománc* (Neuromancer) című regény: „kollektív hallucináció”, mátrix.
- A köztudatba filmek vitték be: ***Johnny Mnemonic* (1995)**, valamint egy 2000 körüli film (a dián „?”).
- **Kibertér ≠ Internet.**
  - **Internet:** IP protokollal kommunikáló számítógépek hálózata.
  - **Kibertér:** az információk teljes digitális világa (számítógép, internet, okostelefon, TV, IoT).
- A **NATO 2016**-ban az „**ötödik hadszíntérnek**” nyilvánította (vö. információs hadviselés).
- **Definíciók:** az **USA Védelmi Minisztériuma** szerint IT-infrastruktúrák összefüggő globális hálózata. A **Magyar Honvédség** „kiberkörnyezet”-definíciója is szerepel.
- **Térjellemzők:** megváltoztatja a hely, tér és távolság fogalmát. **Mészáros Rezső**: „új földrajzi tér”. **Jakobi Ákos**: „az új komputerizált világ sajátos, elvont tere”.
- **Komplexitás:**
  - **Dodge és Kitchin**: radikálisan megváltoztatja a társadalmat
  - **Manuel Castells**: „A hálózathoz tartozás a létezés fokmérője”
  - **A. Escobar**: a kibertér és a hagyományos tér kölcsönhatása
  - **Kelemen és Németh**: milliós információáradat percenként
  - Mindebből az következik, hogy a kibertér **sebezhető**.
- **Biztonságkritikus jellemzők** (**Susanne C. Nielsen**, West Point/NSA):
  1. ember alkotta
  2. dinamikus
  3. könnyű belépni
  4. gyors
  5. gyorsan nő
  6. nincsenek földrajzi határai
  7. formálja a gondolkodást
- **Kialakulása:** katonai projekt, a Pentagon **ARPA** (Advanced Research Projects Agency) programja. Cél a **decentralizált, biztonságos hálózat**, a hadsereg, a légierő és a haditengerészet összekötése. Később egyetemek csatlakoztak (**UCLA, Stanford, Santa Barbara, Utah**). A 90-es évektől: **WWW**.
- **Veszélyek:** adatlopás, rendszerfeltörés, cyberbullying, kiberterrorizmus, kritikus infrastruktúrák elleni támadás. Példák: **Észtország elleni kibertámadás (2007)**, orosz–grúz konfliktus, zsarolóvírusok.

## Az IT-biztonság alapjai
- **CIA-elv:**
  - **C**onfidentiality (**bizalmasság**): hozzáférési szintek
  - **I**ntegrity (**sértetlenség**): teljesség és pontosság
  - **A**vailability (**rendelkezésre állás**): elérhető, amikor kell
- **Az IT-biztonság 4 alapelve:**
  1. **A leggyengébb láncszem az ember.**
  2. Nincs tökéletes biztonság.
  3. Nagyobb biztonság nagyobb költséggel jár, a cél a kockázattal arányos biztonság.
  4. A túl szigorú szabályozás rontja a munka hatékonyságát.
- **Fenyegetések:** fizikai (hiba, katasztrófa), szándékos támadás (hackelés, kémkedés), emberi gyengeség (hanyagság, tudáshiány).
- **A kibertér szereplői:** felhasználók, fejlesztők („építők”), IT-biztonsági szakemberek, támadók, illegális csoportok, államok.

## Jelszavak és jelszóhelyettesítők
- A jelszó az **elsődleges védelmi vonal**: hozzáférés-ellenőrzés, adatvédelem, támadások elleni védelem, szabályozási követelmény, nyomon követhetőség.
- **Jelszavak elleni támadások:** adathalászat, szigonyozás (spear phishing), brute force, keylogger, malware, Wi-Fi-lehallgatás, hash-visszafejtés, **credential stuffing** (kiszivárgott jelszavak kipróbálása), vállszörfözés, SQLi, IDOR.
- **SQL Injection:** a bemeneten keresztül manipulált SQL-lekérdezés.
  - Minták: `' or '1'='1'`, `DROP TABLE users`, Blind SQLi, UNION-alapú injection. Automatizálható (pl. sqlmap).
  - Védekezés: **paraméterezett lekérdezések**, ORM, input-validáció és whitelist, **least privilege**.
- **IDOR (Insecure Direct Object Reference):** az alkalmazás nem ellenőrzi, hogy a kérőnek joga van-e az objektumhoz (pl. `?id=100` átírása `101`-re).
  - A „véletlen” ID-k önmagukban nem védenek (security by obscurity).
  - Védekezés: authorizáció ellenőrzése minden kérésnél, least privilege, indirekt ID + ACL, rövid életű tokenek.
- **A jó jelszó:**
  - hosszú, többféle karaktertípusból áll, rendszeresen cserélik (pl. háromhavonta)
  - nincs leírva, nincs benne személyes adat vagy szótári szó, nincs több helyen használva
  - jó gyakorlat: egy vers vagy idézet kezdőbetűi, a magánhangzók számokra cserélve
- **2024 leggyakoribb jelszavai:** `123456`, `Password`, `123456789`, `12345678`, `12345`, `1234567`, `admin`, `123123`, `qwerty`, `abc123`.
- **Jelszókezelők** (egy mesterjelszóval): Dashlane, 1Password, RoboForm, NordPass, Keeper, Norton PM, LastPass, Avira PM, Sticky Password, **Bitwarden** (nyílt forráskódú).
- **MFA (többfaktoros hitelesítés):** 3 tényezőből legalább 2:
  1. **tudás** (jelszó, PIN)
  2. **birtoklás** (telefon, token, kártya)
  3. **biometria** (ujjlenyomat, arc)
  - Példa: pénzfelvételnél a kártya (birtoklás) és a PIN (tudás).
- **Többlépcsős hitelesítés (multistep):** ugyanazt a tényezőt több lépésben ellenőrzik (pl. kód e-mailben vagy SMS-ben). Példa: **Google Authenticator** (időalapú egyszeri jelszó).
- **Biometria:**
  - Előnyei: nehezen hamisítható, kényelmes.
  - Hátrányai: téves találatok, elvesztés esetén nem cserélhető, drága, függ a környezettől.
  - Felhasználás: Face ID/Touch ID, beléptetés, bankok, repülőterek.
- **Egyéb:** belépőkártya (**RFID**, **NFC**), **RSA SecurID hard token** (ugrókód; drága, könnyű elveszíteni), **szoft token** (telefonos app), USB hardverkulcs, smartkártya, NFC-gyűrű, **SSO** (egy belépés több rendszerhez), **OTP** (egyszeri jelszó), viselkedésalapú hitelesítés (gépelési sebesség, pulzus), QR-kód.

## Vállalati információbiztonság
- **Kiemelten védendő hardver:** tárolók, szerverek, nyomtatók, aktív hálózati eszközök, végpontok, mobil eszközök. Okok: adatvédelem, rendelkezésre állás, DoS elleni védelem, lopás.
- **Biztonságtudatosság:**
  - **vállalati szinten:** tréningek, policy-k (felismerés, megelőzés, incidenskezelés), kampányok, titoktartási szerződések (GDPR), szankciók
  - **egyéni szinten:** alapismeretek, kritikus gondolkodás, egészséges gyanakvás
- **Információbesorolási szintek:**
  - **publikus**: bárkinek
  - **belső**: a cég dolgozóinak
  - **bizalmas**: projekttagoknak, középvezetőknek
  - **titkos**: felsővezetésnek
  - Fájlt nem, csak **linket** szabad küldeni.
- **Fizikai védelem:** őrség, beléptetőrendszer, kamerák, kerítés, szerverszoba (klíma, tűz-, víz- és villámvédelem), **UPS**.
- **Hálózat és munkaállomások:** tűzfal, IDS, vírusirtó, e-mail-szűrés, tartalomszűrés, külső eszközök tiltása.
- **Mobil eszközök:** MAC-szűrés (RADIUS), WPA, VPN, tilos alkalmazást telepíteni, kötelező a patchelés.
- **IoT eszközök:** konfiguráció, erős jelszó, firmware-frissítés.
- **Biztonsági tesztelés:** **penetrációs teszt** (etikus hackerek), sebezhetőségvizsgálat, belső és külső audit.
  - **Fekete doboz:** a tesztelő nem ismeri a rendszert.
  - **Fehér doboz:** minden információt megkap.
  - **Szürke doboz:** a kettő között.
- **Szoftverbiztonság:** az OS, a frissítések és **patch-ek**, **0-day** sebezhetőségek, adatbázis- és felhasználói szoftverek biztonsága. Ide tartozik a kockázatelemzés, a biztonságos fejlesztési életciklus (**SDLC**: statikus és dinamikus kódanalízis), a harmadik féltől származó könyvtárak, API-k és SaaS ellenőrzése, a **patch management** (automatikus frissítés) és a **folyamatos monitorozás** incidenskezelési tervvel.
- **Webes célpontok:** Linux, Apache, PHP, CMS-ek és pluginjeik, MySQL. Gyakori támadások: DoS, XSS, SQL injection.

## Közösségi média és álhírek
- **Közösségi média:** tartalmak készítésére és megosztására szolgáló platformok (Facebook, Instagram, TikTok, Twitter/X, LinkedIn, YouTube, WhatsApp).
- **Az ítéletet befolyásoló tényezők:**
  - **ismétlés**: amit sokszor hallunk, igaznak érezzük
  - **szelektív expozíció**
  - **megerősítési torzítás**: azt hisszük el, ami a meglévő nézeteinket igazolja (Celliers és Hattingh, 2020)
  - **kívánatossági torzítás**
- **Algoritmusok:** **gépi tanulás + rangsorolási jelek**. Mindenki mást lát, ebből lesz a **szűrőbuborék**: intellektuális izoláció, pl. személyre szabott Google-találatok és Facebook-hírfolyam.
  - **Instagram:** kapcsolatok, érdeklődés, relevancia, népszerűség
  - **TikTok:** korábbi interakciók, Discover-viselkedés, hely és nyelv, trendek
  - **Facebook:** kapcsolatok, tartalomtípus, elköteleződés, minőségcímkék
  - **Twitter:** interakciók, helyszín, aktuális népszerűség
- **A hamis információk típusai:**
  - **Téves információ (misinformation):** hamis, de **nincs mögötte megtévesztési szándék** (sajtóhiba, pletyka).
  - **Dezinformáció:** **szándékosan** torzított információ (propaganda), gyakran valódi alapokon.
  - **Fake news (álhír):** eleve megtévesztésre gyártott tartalom érzelmi hatás és befolyásolás céljából. **Papp János Tamás** szerint ide tartoznak a kattintásvadász címek, a politikai félretájékoztatás, a szatíra és az összeesküvés-elméletek. **Walters**: hamisan közzétett tartalom + objektíven hamis állítás + hírjelleg.
  - **Deepfake:** MI-vel manipulált hang, kép vagy videó (arc- és hangcsere).
- **Generációs veszélyeztetettség:** a **Z generáció** (sok közösségimédia-használat) és a **baby boomerek** (gyengébb digitális készség) a leginkább érintettek.
- **Hogyan ismerjük fel az álhírt?**
  - ismeretlen forrás vagy szerző
  - sok nyelvtani hiba
  - extrém állítások
  - nincs hivatkozás
  - régi esemény újként tálalva
- **Gépi felismerés:** szövegbányászat és MI. Lépések: normalizáció, **tokenizálás**, **stemming**, **stop words** eltávolítása. Vizsgálják a nyelvi, stilisztikai és érzelmi jellemzőket és a társadalmi kontextust.

## IT-rendszerek fenyegetettsége
- **Safety (adatvesztés elleni védelem):** hardverhiba (HDD, SSD, USB), külső hatás (villám, víz), szoftverhiba, emberi hiba, szándékos károkozás, **ransomware**.
- **Fizikai sérülékenységek és megoldásuk:**
  - leállás → szerverszoba
  - lopás → őrzés, riasztó
  - katasztrófa → tűzvédelem
  - áramkimaradás → **UPS**
  - illetéktelen belépés → beléptetés
  - kábelsérülés → megfelelő kábelezés
- **Humán sérülékenységek:** social engineering, gyenge jelszavak, a szabályok megszegése, tréningek hiánya, **túlzott jogosultságok**.
  - Megelőzés: oktatás, erős jelszópolitika és 2FA, legkisebb jogosultság elve, szabályzatok felülvizsgálata, szimulációk.
- **Statisztikai források:** Kaspersky Incident Report 2022 (leggyakoribb célpontok: ipar és kormányzat), ESET Threat Report 2020.
  - **Nagyvállalatoknál** főleg DoS, social engineering és kárt okozó alkalmazottak.
  - **Kkv-knál** főleg webes támadás, social engineering és malware.
- **Közvetlen hatások:** anyagi kár, jogi következmények, hírnévromlás, elbocsátott vezetők, termeléskiesés, elveszett ügyfelek, **bevételkiesés**.
- **Trend:** 5 év alatt kb. **+50%** kár (Nasdaq). A cégek a legtöbbet szoftverre költik, kiberbiztonságra alig.

## Kibertámadók
- **Kategóriák:**
  - **államok** (kiberhadviselés, kémkedés)
  - **csoportok** (bűn- és terrorszervezetek, **HPAV** = Hacking-Phreaking-Anarchy-Virus, Anonymous)
  - **egyének**
- **Hackertípusok tudás szerint (növekvő sorrendben):**
  1. **Trollok** (provokáció, zaklatás) és **kiberpredátorok** (főleg gyerekeket céloznak: bizalomszerzés, manipuláció, zsarolás)
  2. **Csalók** (adathalászat, hamis technikai támogatás, „unokás csalás”, társkereső csalás, hamis számla)
  3. **Szkriptkölykök** (kész eszközökkel dolgoznak: DDoS, defacement)
  4. **„Wannabe” hackerek** (tanulnak, fejlődni akarnak)
  5. **Újonc hackerek** (noobs; gyakran etikus hackernek készülnek)
  6. **Kódolók** (exploitot, 0-day-t, malware-t fejlesztenek)
  7. **Crackerek** („*A hacker betör, a cracker feltör*”: licencek feltörése, kalózkodás)
  8. **Valódi hackerek** (profik, nem mindig rosszindulatúak)
  9. **Guruk** (a szakma nagymesterei: **Eugene Kaspersky, Dan Kaminsky, Kevin Mitnick, Linus Torvalds**)
  - Ezeken kívül: **phone phreakerek** (telefonhálózatok; **blue box** ingyenes hívásokhoz: **Steve Jobs**, **Kevin Mitnick**) és **social engineerek**.
- **Motivációk** (**Richard Barber** alapján): kíváncsiság, erődemonstráció, státusz, politika (hacktivizmus), pénz, külső nyomás, ipari kémkedés, kiberhadviselés, zsarolás, csalás.

### „Kalapos” besorolás
| Kalap | Jellemző |
|---|---|
| **Fehér (white hat)** | Etikus hacker, megbízásból dolgozik (pentest) |
| **Szürke (gray hat)** | Megbízás nélkül dolgozik, utólag értesít, „just for fun” |
| **Fekete (black hat)** | Bűnöző: adatlopás, károkozás |
| **Zöld** | Elismerésre vágyik, még kevés a tudása |
| **Lila** | A saját gépén gyakorol |
| **Kék** | Biztonsági szakértő, szoftverhibákat keres (MS BlueHat) |
| **Piros** | Linux-rendszereket céloz (a dia szerint) |
| **Sárga** | Közösségi médiában tevékenykedik |

### Hírhedt hackerek
| Név | Tett |
|---|---|
| **Kevin David Mitnick** | A média kapta fel. Eleinte „telefonbetyár”, később tanácsadó, **2023-ban** halt meg |
| **Ian Murphy** | „Az első hacker, aki lebukott” (az AT&T központi óráját állította át) |
| **Vladimir Levin** | A **Citibank** feltörése, **10 millió $** |
| **Albert Gonzales** | A „világ legnagyobb személyiségtolvaja”, **170 millió** hitelkártya |
| **Kevin Poulsen** | Feltörte az **FBI** szervereit |

### Ismert hackercsoportok
| Csoport | Tett |
|---|---|
| **Fancy Bear** | Feltehetően az orosz **GRU**-hoz köthető. USA-elnökválasztás, politikai műveletek |
| **Lazarus Group** | A „világ legnagyobb bankrablása”, **81 millió $** |
| **SEA – Szír Elektronikus Hadsereg** | BBC, Financial Times, Washington Post, Obama Facebook-oldala |
| **Anonymous** | Hacktivisták: Szcientológia Egyház, PayPal, Mastercard, Oroszország |

### Kibervédelmi összefogás
- Katonaság, hírszerzés, kiberosztagok, EU- és NATO-intézkedések.
- **GDPR**, **Kritikus Infrastruktúra Védelmi Európai Program**, az **Európai Bizottság Zöld Könyve**, **Tallini kézikönyv** (a dia az EU kibervédelmi kézikönyveként említi).

## A kibertámadók eszköztára
- **Kiberbűncselekmények:**
  - IT-fókuszú (hackelés, adatlopás)
  - IT-eszközt használó (online csalás, **nigériai levél**, phishing)
  - kiberterrorizmus, hacktivizmus, ipari és kiberkémkedés, kiberpredátorok
- Nemcsak nagyvállalatok, hanem **kkv-k és magánszemélyek is célpontok**.
- **Két fő ág:** **eszközalapú** (műszaki, jelszavas és malware-es támadások) és **az emberi gyengeségekre épülő** (fizikai behatolás, humán módszerek, social engineering).

### Műszaki támadások
- **Portszkennelés**
- **Jelszófeltörés:** sniffing, brute force, szótáras módszer, **szivárványtáblák**
- **Közbeékelődés (MITM/AITM):** a kommunikáció lehallgatása
- **SQL injection**, **XSS** (cross-site scripting), hamisított URL-ek, **defacement**
- **Aranymosás:** forráskódok átnézése információk után kutatva
- **DoS / DDoS:** túlterhelés (a DDoS **botnettel**)

### Digitális kártevők (malware)
| Típus | Lényeg | Példák |
|---|---|---|
| **Vírus** | Más programokba vagy dokumentumokba másolja magát. A leggyakoribb malware. Fajtái: fájl-, boot-, polimorf és makróvírus | **Jerusalem** (exe), **SCA** (boot), **Melissa** (makró) |
| **Féreg (worm)** | Gazdaprogram és felhasználói beavatkozás nélkül terjed (címlisták, e-mail), nagyon gyorsan | **Morris, ILOVEYOU, Melissa, MyDoom, Jerusalem** |
| **Trójai** | Hasznos programnak álcázza magát, hátsó kaput nyit | **Zeus** (loginlopás: Amazon, Oracle, Cisco), **Flashback** (Mac, Java/botnet), **Stuxnet** (2010, iráni atomlétesítmény) |
| **Zsarolóvírus (ransomware)** | Zárol vagy titkosít, és pénzt követel | Scareware: TheNightMare, zároló: **WinLock (2011)**, bootvírus: **Petya (2016)**, kripto: **WannaCry (2017)**, RaaS: **GandCrab (2018)** |
| **Kémprogram (spyware)** | Titokban adatot gyűjt | adware, **keylogger**, nyomkövető cookie-k, rendszermonitor |
| **PUP** (kéretlen program) | A felhasználó tudta nélkül települ, lassít, nehezen távolítható el | böngésző-eszköztárak, böngésző-eltérítők, ál-optimalizálók |
| **Rootkit** | Mélyen beépül, tartós hozzáférést ad. Bejut trójaival, fertőzött webhelyről vagy USB-ről | kernel, felhasználói, firmware (BIOS/UEFI), **bootkit**, alkalmazás |
| **Hátsó kapu (backdoor)** | Rejtett belépési pont, megkerüli a hitelesítést, távoli hozzáférést ad | – |
| **Spam** | Tömeges kéretlen üzenet, az adatlopás fő eszköze | adathalász levél, Bitcoin-zsarolólevél, hamis számla, **nigériai csalás** |

- **WannaCry (2017):** kb. 20 ezer PC, több mint 150 ország, **5,3 milliárd $** kár.

### Social engineering (SE)
- **Lényege:** az emberi természet gyengeségeinek kihasználása, **pszichológiai manipuláció** bizalmas információk megszerzésére.
- **Módszerek:** identitáslopás, „nevekkel dobálózás” (harmadik félre hivatkozás), segítségkérés („új vagyok”), hamis segítségnyújtás, **reciprocitás** (lekötelezés), automatikus reakciók kiváltása (bűntudat, szimpátia, fenyegetés).
- **Fizikai behatolás:**
  - **piggybacking** (jogosultságlopás, ellopott vagy hamis belépő)
  - **tailgating** (szoros követés egy jogosult csoporttal)
  - **imitáció** (pl. késést imitál, céges ruhát visel)
  - **lockpicking** (roncsolásmentes zárnyitás)
- **Humán alapú, közvetlen kapcsolat nélkül:**
  - **kukabúvárkodás** (dumpster diving)
  - **információgyűjtés** (közösségi média, blogok)
  - **vállszörfözés** (shoulder surfing)
- **Technológiai alapú (Mitnick kategorizálása szerint):**
  - **baiting** (csali): „elhagyott” fertőzött adathordozó, pl. **Stuxnet (2010, Irán)**
  - **phishing** (e-mail), **vishing** (telefon), **smishing** (SMS)
  - **whaling** (vezetők ellen), **spear phishing** (célzott)
  - **pretexting** (vezető megszemélyesítése)
  - **quid pro quo** („valamit valamiért”)
  - **phone phreaking**
- **Miért működik?** Az ember nehezen mond nemet, hiányos a felkészítés („digitális írástudatlanság”), hanyagok a szabályok, rossz a kommunikáció a kollégák között, a környezet monoton, a támadó pedig karizmatikus.
- **Szoftverkalózkodás:** engedély nélkül módosított és megosztott programok. Ingyenes, de hibás lehet, kártevőt hordozhat, és nem frissíthető.

### Egy kibertámadás forgatókönyve
1. Felderítés
2. Szkennelés
3. Kiértékelés
4. Hozzáférés szerzése
5. Jogosultság kiterjesztése (admin)
6. Hátsó kapu nyitása
7. Nyomok eltüntetése

### Gyanús jelek
- lassú gép, sérült vagy manipulált adatok, magas memóriahasználat
- értesítés szokatlan bejelentkezésről
- érvénytelenné vált jelszavak
- furcsa banki tranzakciók
- a nevünkben közzétett posztok
- belépés-megerősítő üzenetek, amelyeket nem mi kértünk

### Védekezés
- **Biztonságtudatosság!**
  - **Egyénileg:** erős jelszó, zárt profil, éberség, egészséges gyanakvás.
  - **Cégnél:** szabályzatok, tréningek, szerepjátékok. Ne bízzunk idegenekben akkor sem, ha „a céghez tartozik” vagy „sok a közös ismerős”.

## OWASP Top 10
| # | Kategória | Lényeg | Megelőzés |
|---|---|---|---|
| 1 | **Broken Access Control** | Hibás vagy hiányzó jogosultság-ellenőrzés (URL-manipuláció, admin felület autentikáció nélkül) | least privilege, szerveroldali ellenőrzés, ACL vagy RBAC |
| 2 | **Cryptographic Failures** | Titkosítatlan adat, elavult algoritmus (**MD5, SHA1**), forráskódba égetett kulcs | **TLS 1.3, AES-256**, HSM vagy Key Vault, NIST/ISO szabványok |
| 3 | **Injection** | SQL, parancs- és XSS-befecskendezés | prepared statement, input-validáció és escaping, **WAF** |
| 4 | **Insecure Design** | A tervezésből hiányzik a biztonság (nincs threat modeling) | secure design patterns, threat modeling, misuse case-ek |
| 5 | **Security Misconfiguration** | Nyitott admin felület, alapértelmezett jelszó, felesleges szolgáltatás, **XXE** | audit, az alapjelszavak tiltása, automatizált konfiguráció (Ansible, Terraform) |
| 6 | **Vulnerable and Outdated Components** | Elavult könyvtár (pl. jQuery, **Log4j**), frissítetlen OS vagy image | dependency scanning (OWASP Dependency-Check), frissítés, **SBOM** |
| 7 | **Identification and Authentication Failures** | Gyenge jelszó, session hijacking, lejárat nélküli token, nincs brute force elleni védelem | **MFA**, session timeout, token rotation, **OWASP ASVS** |
| 8 | **Software and Data Integrity Failures** | Aláíratlan frissítés, CI/CD integritás nélkül, insecure deserialization | digitális aláírás, checksum, integritásellenőrzés |
| 9 | **Security Logging and Monitoring Failures** | Nincs naplózás vagy riasztás, nincs **SIEM** | részletes naplózás, SIEM/SOC, incidensreakció-terv |
| 10 | **Server-Side Request Forgery (SSRF)** | A szerver a támadó által megadott címre küld kérést (belső erőforrások elérése) | a kimenő kérések korlátozása, URL/IP-validáció, proxy- és tűzfalszabályok |

---

# Függelék – Gyors ismétlés vizsgára

**Évszámok:**
- **1946**: Wiener, *Kibernetika*
- **1958**: BESYS
- **1961**: Multics-szövetség
- **1971.10.03.**: az első hivatalos UNIX
- **1972**: C nyelv
- **1983**: GNU (Stallman)
- **1984**: Gibson, *Neurománc* („kibertér”)
- **1989**: SCO UNIX
- **1991**: Linux (Torvalds)
- **1993**: Debian
- **1994**: Linux 1.0.0
- **1995**: Apache, MySQL, *Johnny Mnemonic*
- **1996**: KDE, modulok, GIMP
- **1997**: GNOME
- **1998**: Netscape forráskód
- **2002**: Arch 1.0, blackPanther
- **2004**: Ubuntu
- **2007**: Észtország elleni kibertámadás
- **2010**: Stuxnet
- **2016**: NATO, a kibertér az „ötödik hadszíntér”
- **2017**: WannaCry
- **2021**: a CentOS vége
- **2023**: Mitnick halála, ChatGPT a blackPantherben

**Nevek:**
- **Unix/Linux:** Torvalds, Stallman, Ritchie, Thompson, Tanenbaum, Vinet, Murdock, Lance Davis
- **Kibertér-elmélet:** Wiener, Gibson, Castells, Escobar, Dodge és Kitchin, Nielsen, Mészáros Rezső, Jakobi Ákos, Barber, Papp János Tamás, Walters
- **Hackerek:** Mitnick, Murphy, Levin, Gonzales, Poulsen. **Guruk:** Kaspersky, Kaminsky, Mitnick, Torvalds

**Kulcsparancsok:**
- `ls -l`, `chmod 755`, `ln -s`, `grep -E`, `awk '{print $1}'`, `sort -n`, `wc -l`, `head`/`tail`
- `kill -9`, `CTRL+Z` / `fg` / `bg`, `2>&1`, `|`, `&&` / `||`
- `$?`, `$#`, `$1`, `[ -f x ]`, `$(( ))`

**Rövidítések:**
- **CIA:** bizalmasság, sértetlenség, rendelkezésre állás
- **MFA:** tudás, birtoklás, biometria
- **3V+1:** volume, velocity, variety, veracity
- **KISS:** Keep It Simple, Stupid
- **LAMP:** Linux, Apache, MySQL
- **POSIX:** UNIX-szabvány
- **IDOR**, **SSRF**, **SBOM**, **SIEM**

---

# Megjegyzések a forrásokhoz

- Néhány dián a tartalom **csak képként** szerepel (pl. az Ubuntu 4 szoftverkomponense, a statisztikai diagramok, hackeres filmek és könyvek, a 2000-es film címe), ezek szövege nem nyerhető ki, ezért nem került bele.
- **Pontatlanságok a 01.pdf-ben:** a dia szerint „1961 nyarán megszületett a UNIX”, de ez valójában **1969** (az idővonal is ezt mutatja: Multics 1965–68, majd UNIX). A Multics-szövetség valós dátuma 1964 körül van. A dián szereplő „Ken” **Ken Thompson**, és a *Space Travel* játékot valójában ő írta.
- A GNU indulására a dia két évet is említ: **1983** (bejelentés) és **1985** (a dia szerint „még ugyanebben az évben”, ekkor alakult a Free Software Foundation).
