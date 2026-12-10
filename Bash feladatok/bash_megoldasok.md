# Bash gyakorló feladatok: megoldás és magyarázat

## 0. Alapok, amik minden feladatban kellenek

Egy script egy szövegfájl, benne parancsok. Létrehozás és futtatás:

    nano f01.sh          # vagy vim
    chmod +x f01.sh      # futtatási jog (elég egyszer)
    ./f01.sh             # futtatás (vagy: bash f01.sh)

- `#!/bin/bash` az első sorban (shebang): megmondja, mivel kell futtatni.
- Értékadásnál **nincs szóköz**: `NEV="Anna"`. A `NEV = "Anna"` hibás, mert a Bash a `NEV`-et parancsnak nézi.
- Kiolvasás `$`-ral: `$NEV`. A változót **tedd idézőjelbe** (`"$fajl"`), különben a szóközös név több darabra esik.
- `"..."` behelyettesíti a változókat, `'...'` mindent szó szerint hagy.
- A `[` valójában egy parancs, ezért **kell szóköz** mindkét oldalán: `[ -f "$f" ]`.
- `read -r -p "Kérdés: " x`: a `-p` kiírja a kérdést, a `-r` miatt a `\` sima karakter marad.
- `exit 0` = siker, `exit 1` (vagy más nem nulla) = hiba. A `>&2` a hibaüzenetet a hibakimenetre küldi.

---

# I. rész: Alapvető készségek

### 1. Hello, világ!
```bash
#!/bin/bash
echo 'Hello, világ!'
```
Az `echo` kiírja a szöveget. Azért aposztróf, mert interaktív terminálban a `!` idézőjelen belül előzmény-behelyettesítést indíthat.

### 2. Változó és üdvözlés
```bash
#!/bin/bash
NEV="Anna"
echo "Üdvözöllek, $NEV!"
```
Idézőjel kell, hogy a `$NEV` helyére az érték kerüljön. Ha betű követné a nevet, így határold el: `${NEV}`.

### 3. Dátum és idő
```bash
#!/bin/bash
date
echo "Most: $(date '+%Y-%m-%d %H:%M:%S')"
```
A `$(parancs)` a parancs kimenetét beilleszti a szövegbe. A `+...` a formátum: `%Y` év, `%m` hónap, `%d` nap, `%H:%M:%S` idő.

### 4. Név bekérése
```bash
#!/bin/bash
read -r -p "Felhasználónév: " nev
echo "Szia, $nev! Örülök, hogy itt vagy."
```
A `read` egy sort olvas a billentyűzetről a `nev` változóba.

### 5. Két szám összege
```bash
#!/bin/bash
read -r -p "Első szám: " a
read -r -p "Második szám: " b
echo "Összeg: $((a + b))"
```
A `$(( ))` egész számos aritmetika, benne nem kell `$` a változók elé. Tizedes törtet nem kezel (arra pl. `bc` való). A vezető nullás számot (`08`) nyolcas számrendszerbelinek veszi, és hibát ad.

### 6. Első parancssori argumentum
```bash
#!/bin/bash
echo "Az első argumentum: $1"
```
Futtatás: `./f06.sh alma`. A `$1` az első, `$2` a második argumentum, `$0` a script neve, `$#` a darabszám, `"$@"` az összes.

---

# II. rész: Fájl- és könyvtárkezelés

### 7. Üres fájl
```bash
#!/bin/bash
touch ures.txt
```
Ha a fájl nem létezik, létrehozza üresen. Ha létezik, csak az időbélyegét frissíti, a tartalma megmarad.

### 8. Új könyvtár
```bash
#!/bin/bash
mkdir -p uj_mappa
```
A `-p` miatt nem hiba, ha már létezik, és a hiányzó szülőmappákat is létrehozza (`a/b/c`).

### 9. Könyvtár listázása
```bash
#!/bin/bash
ls -la
```
`-l`: részletes lista (jogok, méret, dátum), `-a`: a rejtett (ponttal kezdődő) fájlok is.

### 10. Fájl tartalmának kiírása
```bash
#!/bin/bash
read -r -p "Fájlnév: " f
cat -- "$f"
```
A `--` jelzi, hogy innen nincs több kapcsoló, így egy `-`-lal kezdődő fájlnév sem okoz gondot.

### 11. Létezik-e a fájl?
```bash
#!/bin/bash
read -r -p "Fájlnév: " f
if [ -f "$f" ]; then
    echo "A fájl létezik."
else
    echo "Nincs ilyen fájl."
fi
```
A `-f` akkor igaz, ha az útvonal létezik **és** sima fájl (mappára hamis). Az `if` blokkot `fi` zárja.

### 12. Mappa-e?
```bash
#!/bin/bash
read -r -p "Mappanév: " d
if [ -d "$d" ]; then
    echo "Ez egy mappa."
else
    echo "Ez nem mappa (vagy nem létezik)."
fi
```
Ugyanaz, mint az előző, csak `-d` (directory).

### 13. Másolás
```bash
#!/bin/bash
read -r -p "Forrásfájl: " forras
read -r -p "Célfájl: " cel
if [ -f "$forras" ]; then
    cp -i -- "$forras" "$cel"
else
    echo "Nincs ilyen forrásfájl." >&2
    exit 1
fi
```
`cp forrás cél`. A `-i` rákérdez, mielőtt felülírna valamit.

### 14. Átnevezés
```bash
#!/bin/bash
read -r -p "Régi név: " regi
read -r -p "Új név: " uj
if [ -e "$regi" ]; then
    mv -i -- "$regi" "$uj"
else
    echo "Nincs ilyen fájl." >&2
    exit 1
fi
```
Linuxon az átnevezés is `mv` (áthelyezés ugyanabban a mappában). A `-e` bármilyen létező dologra igaz.

### 15. Törlés
```bash
#!/bin/bash
read -r -p "Törlendő fájl: " f
if [ -f "$f" ]; then
    rm -i -- "$f"
else
    echo "Nincs ilyen fájl." >&2
    exit 1
fi
```
Az `rm` végleges, nincs lomtár, ezért érdemes a `-i` (megerősítés: `y` vagy `i`, a nyelvi beállítástól függően).

---

# III. rész: Feltételek és logika

Számokat így hasonlítunk: `-eq` egyenlő, `-ne` nem egyenlő, `-gt` nagyobb, `-lt` kisebb, `-ge` / `-le` legalább / legfeljebb. A `[ ]`-ben a `>` átirányítást jelentene, ezért nem használható.

### 16. Pozitív, negatív vagy nulla
```bash
#!/bin/bash
read -r -p "Szám: " n
if [ "$n" -gt 0 ]; then
    echo "Pozitív"
elif [ "$n" -lt 0 ]; then
    echo "Negatív"
else
    echo "Nulla"
fi
```
Három eset, ezért `if / elif / else`. Ha nem pozitív és nem negatív, csak nulla lehet. Nem szám bemenetre a `[` hibát ír ki (ellenőrzés: lásd a végén a ráadást).

### 17. Melyik a nagyobb?
```bash
#!/bin/bash
read -r -p "Első szám: " a
read -r -p "Második szám: " b
if [ "$a" -gt "$b" ]; then
    echo "$a a nagyobb"
elif [ "$b" -gt "$a" ]; then
    echo "$b a nagyobb"
else
    echo "Egyenlők"
fi
```
Az egyenlőséget se felejtsd el, tipikus hiba kihagyni.

### 18. Pontosan egy argumentum
```bash
#!/bin/bash
if [ $# -ne 1 ]; then
    echo "Használat: $0 <argumentum>" >&2
    exit 1
fi
echo "Rendben, az argumentum: $1"
```
Először a hibás esetet kezeljük és kilépünk, utána jöhet a rendes működés.

### 19. Írási jog
```bash
#!/bin/bash
read -r -p "Fájlnév: " f
if [ -w "$f" ]; then
    echo "Van írási jogod."
else
    echo "Nincs írási jogod (vagy nem létezik a fájl)."
fi
```
`-r` olvasás, `-w` írás, `-x` futtatás. Kipróbálás: `chmod -w fajl` (rootként ilyenkor is írható).

### 20. Fájl, mappa vagy nem létezik
```bash
#!/bin/bash
read -r -p "Elérési út: " p
if [ -f "$p" ]; then
    echo "Fájl"
elif [ -d "$p" ]; then
    echo "Mappa"
elif [ -e "$p" ]; then
    echo "Létezik, de más típusú (pl. eszközfájl)"
else
    echo "Nem létezik"
fi
```
A `-e` ág azért kell, mert pl. a `/dev/null` se nem sima fájl, se nem mappa, mégis létezik.

---

# IV. rész: Ciklusok

### 21. 1-től 10-ig
```bash
#!/bin/bash
for i in {1..10}; do
    echo "$i"
done
```
A `{1..10}` kifejtődik `1 2 ... 10`-re. Változó határral nem működik (`{1..$n}`), akkor: `for ((i=1; i<=n; i++))`.

### 22. Tömb bejárása
```bash
#!/bin/bash
gyumolcsok=("alma" "körte" "szilva")
for gy in "${gyumolcsok[@]}"; do
    echo "$gy"
done
```
A `"${tomb[@]}"` az összes elem, mindegyik külön szóként. A sima `$tomb` csak az első elemet adná.

### 23. Fájlok egy könyvtárban
```bash
#!/bin/bash
dir="${1:-.}"
for f in "$dir"/*; do
    [ -f "$f" ] && basename -- "$f"
done
exit 0
```
`${1:-.}`: ha nincs argumentum, az aktuális mappa. A `*` glob adja a neveket (ne `ls` kimenetén ciklizálj, a szóközös nevek szétesnek). A `[ -f ] &&` kiszűri a mappákat. A záró `exit 0` azért van, hogy egy utolsó mappa ne adjon hibakódot.

### 24. Visszaszámlálás
```bash
#!/bin/bash
i=5
while [ "$i" -ge 1 ]; do
    echo "$i"
    i=$((i - 1))
done
echo 'START!'
```
A `while` addig fut, amíg a feltétel igaz. A csökkentés nélkül végtelen ciklus lenne (megállítás: Ctrl+C).

### 25. Ping ötször
```bash
#!/bin/bash
read -r -p "IP cím: " ip
for i in {1..5}; do
    echo "--- $i. próba ---"
    ping -c 1 -- "$ip"
done
```
Linuxon a `ping` magától nem áll le, ezért `-c 1` (egy csomag), és a ciklus ismétli ötször. Ciklus nélkül elég lenne: `ping -c 5 IP`.

---

# V. rész: Kombinált és szövegkezelő feladatok

### 26. .txt fájlok száma
```bash
#!/bin/bash
db=$(ls | grep -c '\.txt$')
echo "$db darab .txt fájl van itt."
```
Figyelem, a feladatban megadott `grep -c .txt` **pontatlan**: a grep regexet vár, ahol a `.` bármilyen karakter, így az `atxt.log` is beleszámít. A `\.` valódi pontot jelent, a `$` pedig a név végét. A `-c` a találó sorokat számolja.

Még robusztusabb, `ls` nélkül:

    shopt -s nullglob      # ha nincs találat, üres lista legyen
    fajlok=(*.txt)
    echo "${#fajlok[@]}"

### 27. Sorok száma
```bash
#!/bin/bash
read -r -p "Fájlnév: " f
if [ -f "$f" ]; then
    echo "Sorok száma: $(wc -l < "$f")"
else
    echo "Nincs ilyen fájl." >&2
    exit 1
fi
```
A `<` miatt a `wc` csak a számot írja ki, a fájlnevet nem. Valójában az újsor karaktereket számolja, tehát a le nem zárt utolsó sor kimarad.

### 28. Keresés fájlban
```bash
#!/bin/bash
read -r -p "Fájlnév: " f
read -r -p "Keresett szó: " szo
grep -- "$szo" "$f" || echo "Nincs találat."
```
A `||` utáni rész akkor fut, ha az előző parancs sikertelen (a `grep` találat nélkül 1-et ad, hiányzó fájlnál 2-t). Hasznos kapcsolók: `-i` kis/nagybetű mindegy, `-n` sorszám, `-w` csak egész szó, `-F` nem regexként keres.

### 29. Könyvtár tömörítése
```bash
#!/bin/bash
read -r -p "Könyvtár: " d
if [ ! -d "$d" ]; then
    echo "Nincs ilyen könyvtár." >&2
    exit 1
fi
nev=$(basename -- "$(realpath -- "$d")")
tar -czf "$nev.tar.gz" -C "$d" .
echo "Kész: $nev.tar.gz"
```
`-c` létrehoz, `-z` gzip, `-f` fájlnév. A `-C "$d" .` belép a mappába, és a **tartalmát** csomagolja. A `!` tagadás. Ne a tömörítendő mappán belülről futtasd, mert az archívum önmagát is megpróbálná becsomagolni. Ellenőrzés: `tar -tzf nev.tar.gz`.

### 30. Függvény
```bash
#!/bin/bash
udvozlet() {
    echo 'Jó munkát!'
}

udvozlet
```
Először definiálni kell, utána hívható. Híváskor **nincs zárójel**. A függvény a saját argumentumait `$1`, `$2` néven látja.

---

# Pattern Matching (mintaillesztés)

## Glob és regex: ne keverd!

| Jelentés | Glob (fájlnév, `==`, `case`) | Regex (`=~`, `grep -E`) |
|---|---|---|
| bármennyi karakter | `*` | `.*` |
| pontosan egy karakter | `?` | `.` |
| egy a halmazból | `[abc]` | `[abc]` |
| tagadott halmaz | `[!abc]` | `[^abc]` |
| eleje / vége | automatikus (az egész szövegre illik) | `^` / `$` |

Az alábbi feladatok mind glob mintával megoldhatók. Kipróbálás:

    s="almafa"
    if [[ $s == alma*fa ]]; then echo illik; else echo nem; fi

A `==` jobb oldalán a mintát **ne** tedd idézőjelbe, különben sima szövegként hasonlít. Ugyanez `case`-szel:

    case $s in
        alma*fa) echo illik ;;
        *)       echo nem ;;
    esac

A PDF első oldalán a `^ v [0-9]+ \. $` magyarázat már **regex**. Példa verziószámra (`v2.15`):

    [[ $s =~ ^v[0-9]+\.[0-9]+$ ]] && echo illik

A `+` jelentése: az előző elemből legalább egy.

## 1. Alapfeladatok

| # | Minta | Illik | Nem illik |
|---|---|---|---|
| 1 | `alma` | `alma` | `almafa` |
| 2 | `a*` | `alma` | `banán` |
| 3 | `*b` | `dob` | `bor` |
| 4 | `kutya*` | `kutyaház` | `nagykutya` |
| 5 | `*linux` | `archlinux` | `linuxos` |
| 6 | `alma*fa` | `almafa` | `alma` |
| 7 | `a*z` | `az` | `abc` |
| 8 | `teszt*` | `teszt1` | `atteszt` |
| 9 | `k*` | `k` | `ok` |
| 10 | `hello` | `hello` | `hello!` |

A glob mindig a **teljes** szöveget vizsgálja. Ami előtt vagy után bármi állhat, oda `*` kell. A `*` nulla karaktert is jelenthet, ezért az `a*z` illik az `az`-ra.

## 2. Kérdőjeles feladatok

| # | Minta | Illik | Nem illik |
|---|---|---|---|
| 11 | `a?` | `ab` | `abc` |
| 12 | `???` | `abc` | `ab` |
| 13 | `a??` | `abc` | `ab` |
| 14 | `file?` | `file2` | `file12` |
| 15 | `????` | `alma` | `körte` |

Minden `?` pontosan egy karakter, se több, se kevesebb.

- **11:** a feladat szövege kétértelmű. Ha az `ab`-ra kell illeszkednie, akkor `a?`. Ha a tanár az `a` és a `b` közé gondolt egy karaktert (`axb`), akkor `a?b`, de az az `ab`-ra nem illik.
- **14:** a `file?` a `file9`-re is illik. Ha csak a kettő kell: `file[12]`.
- Az ékezetes betű UTF-8 locale mellett számít egy karakternek (`C` locale-ban kettőnek).

## 3. Karakterhalmazok

| # | Minta | Illik | Nem illik |
|---|---|---|---|
| 16 | `[ab]alma` | `balma` | `calma` |
| 17 | `file[1-3]` | `file3` | `file4` |
| 18 | `a[0-9]` | `a7` | `ab` |
| 19 | `[[:lower:]][0-9]` | `k5` | `K5` |
| 20 | `[aeiou]*` | `eper` | `körte` |

A `[...]` **egyetlen** karaktert jelent a felsoroltak közül. A `-` tartományt ad meg. A `[[:lower:]]` (kisbetű) a `[a-z]`-nél megbízhatóbb, mert nem függ a rendezési sorrendtől, és UTF-8 alatt az ékezeteseket is ismeri.

- **16, 18:** ha a megadott rész után még bármi állhat, tegyél a végére `*`-ot (`a[0-9]*`).

## 4. Tagadás és vegyes feladatok

| # | Minta | Illik | Nem illik |
|---|---|---|---|
| 21 | `a[!0-9]` | `ab` | `a1` |
| 22 | `b[!a]*` | `bor` | `banán` |
| 23 | `*[0-9]` | `file7` | `7file` |
| 24 | `teszt?` | `teszt1` | `teszt` |
| 25 | `a*z` | `abcz` | `abc` |
| 26 | `[[:upper:]]*` | `Anna` | `anna` |
| 27 | `[0-9]*` | `1alma` | `alma1` |
| 28 | `abc??` | `abcde` | `abcd` |
| 29 | `[[:lower:]][0-9][0-9]` | `x42` | `x4` |

- A `[!...]` egy olyan karakter, ami **nincs** a halmazban. Karakternek viszont lennie kell.
- **22:** a feladat így, ahogy le van írva, értelmetlen (ami `b`-vel kezdődik, az eleve nem `a`-val). Valószínűleg azt akarja, hogy a **második** betű ne `a` legyen, erre való a `b[!a]*`.
- **25:** ugyanaz, mint a 7-es.
- **27:** a `[0-9]*` globban "egy számjegy, aztán bármi". Regexben ugyanez mást jelentene ("nulla vagy több számjegy").

### 30. x-szel kezdődik VAGY y-ra végződik
```bash
#!/bin/bash
s="$1"
case $s in
    x*|*y) echo "illik" ;;
    *)     echo "nem illik" ;;
esac
```
Egy sima glob nem tud "vagy"-ot két külön mintára. A `case`-ben a `|` ezt megoldja. `[[ ]]`-vel: `[[ $s == x* || $s == *y ]]`.

---

## Ráadás: számbevitel ellenőrzése mintával

Az 5., 16. és 17. feladat elejére beteheted a `read` után (az `n` helyére a saját változód):

    if [[ ! $n =~ ^-?[0-9]+$ ]]; then
        echo "Ez nem egész szám!" >&2
        exit 1
    fi

`^` eleje, `-?` opcionális mínusz, `[0-9]+` legalább egy számjegy, `$` vége.
