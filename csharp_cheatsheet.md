# C# --- Základní syntaxe (Cheatsheet)

------------------------------------------------------------------------

## 1. Základní datové typy a proměnné

### Číselné typy

``` csharp
int a = 10;          // celé číslo, zabírá 32 bitů (+- 2 miliardy)
uint b = 67890;      // nezáporné celé číslo (unsigned int), rozsah: 0 až 4 294 967 295
long c = 1300000000; // pro obrovská celá čísla, zabírá 64 bitů (+- 9 triliónů)
double d = 3.14;     // desetinné číslo (vyšší přesnost)
float e = 2.5f;      // desetinné číslo (nutné 'f')
long f = 1000000L;   // velké celé číslo (přípona 'L')
decimal g = 9.99m;   // finanční výpočty (vysoká přesnost, nutné 'm')
```

### Text a znaky

``` csharp
string text = "Ahoj";
char znak = 'A';
```

### Logická hodnota

``` csharp
bool jeHotovo = true; // nebo false
```

### Automatické určení typu

``` csharp
var cislo = 5; // compiler určí typ (int)
```

------------------------------------------------------------------------

## 2. Funkce a metody

### Metoda bez parametrů
**Metoda**: Návratový typ je *void*, tedy nic se nevrací.
``` csharp
void Pozdrav()
{
    Console.WriteLine("Ahoj!");
}
```

### Metoda s parametry

``` csharp
void PozdravJmeno(string jmeno)
{
    Console.WriteLine($"Ahoj {jmeno}");
}
```

### Metoda s návratovou hodnotou

``` csharp
int Secti(int a, int b)
{
    return a + b;
}
```

### Statická metoda
Ze statické metody (např. *Main()*) můžeme volat jen statickou metodu. Proto ve třídě *Program* píšeme statické metody.

``` csharp
static int Nasob(int a, int b)
{
    return a * b;
}
```

------------------------------------------------------------------------

## 3. Pole, List a Slovník

### Pole (Array)

-   pevná neměnná velikost - nutno určit při zakládání
-   rychlé, s indexy

``` csharp
int[] cisla = new int[4]; // vytvoří se pole o 4 nulových prvcích
```

nebo přímo definováním položek:

``` csharp
int[] cisla = { 1, 2, 3, 4 };
```
Délku pole získáme pomocí *Length*.
``` csharp
int delkaPole = cisla.Length;
```

Obsahuje seznam daný prvek?
``` csharp
bool jeTam = cisla.Contains(10);
```

Získání indexu dané položky (např. čísla 4):
``` csharp
int index = Array.IndexOf(cisla, 4);
```

#### Dvojrozměrné pole
``` csharp
// Pevná mřížka, všechny řádky musí mít stejnou délku.
        
// Inicializace: [řádky, sloupce]
int[,] matrix = new int[2, 3] { 
    { 1, 2, 3 }, 
    { 4, 5, 6 } 
};

// Přístup k prvku (řádek 0, sloupec 1)
int valueFromMatrix = matrix[0, 1]; // vrátí 2

// Změna hodnoty
matrix[1, 2] = 10;

// --- VÝPIS 2D POLE ---

// GetLength(0) vrací počet řádků, GetLength(1) počet sloupců
for (int i = 0; i < matrix.GetLength(0); i++)
{
    for (int j = 0; j < matrix.GetLength(1); j++)
    {
        Console.Write(matrix[i, j] + "\t");
    }
    Console.WriteLine(); // Nový řádek po každém řádku pole
}
```

### List

-   dynamická velikost (může růst)
-   namespace: `System.Collections.Generic` - generická kolekce

``` csharp
List<int> seznam = new List<int>();

seznam.Add(10);
seznam.Add(20);
seznam.Remove(10);
```

Počet prvků v seznamu získáme pomocí *Count*.
``` csharp
int pocetPrvku = seznam.Count;
```

Obsahuje seznam daný prvek?
``` csharp
bool jeTam = seznam.Contains(10);
```

Získání indexu dané položky (např. čísla 10):
``` csharp
int index = seznam.IndexOf(10);
```

#### Dvojrozměrný list
``` csharp
// Dynamické, každý "řádek" může mít jiný počet prvků.

// Inicializace
List<List<int>> dynamicList = new List<List<int>>();

// Přidání "řádků"
dynamicList.Add(new List<int> { 10, 20 });
dynamicList.Add(new List<int> { 30, 40, 50, 60 }); // Delší řádek

// Přístup k prvku (seznam na indexu 1, prvek na indexu 2)
int valueFromList = dynamicList[1][2]; // vrátí 50

// Přidání prvku do konkrétního seznamu za běhu
dynamicList[0].Add(25);

// --- VÝPIS LISTU SEZNAMŮ (List<List<int>>) ---

// Používáme foreach, který je pro Listy velmi elegantní
foreach (var row in dynamicList)
{
    foreach (var item in row)
    {
        Console.Write(item + "\t");
    }
    Console.WriteLine(); // Nový řádek po vypsání jednoho vnitřního seznamu
}
```

### Slovník (Dictionary)

-   ukládá dvojice **klíč → hodnota**
- indexujeme podle **klíče**

``` csharp
Dictionary<string, int> veky = new Dictionary<string, int>();

veky.Add("Jan", 25);
veky["Petr"] = 30;
```

Přístup:

``` csharp
int vek = veky["Jan"];
```

Počet prvků ve slovníku:
``` csharp
int pocetPrvku = veky.Count;
```

Výpis slovníku (klíčů i hodnot):
``` csharp
foreach (var element in veky)
{
    Console.WriteLine($"Key: {element.Key}, Value: {element.Value}");
}
```

------------------------------------------------------------------------

## 4. Třídy, objekty a OOP v C#

> **Třída (`class`)** je šablona (nákres), podle které vytváříme konkrétní **objekty (instance)** pomocí `new`.
> Každá třída sdružuje **data** (atributy a vlastnosti) a **chování** (metody).

### 4.1 Základní anatomie třídy a vytvoření objektu

``` csharp
class Osoba
{
    // 1. Atributy (fields) – vnitřní proměnné objektu (obvykle private)
    private string _jmeno;

    // 2. Vlastnosti (properties) – řízený přístup k datům zvenčí
    public int Vek { get; set; }

    // 3. Konstruktor – spustí se automaticky při vytvoření objektu (new Osoba(...))
    public Osoba(string jmeno, int vek)
    {
        _jmeno = jmeno;
        Vek = vek;
    }

    // 4. Metody – co objekt umí dělat
    public void PredstavSe()
    {
        Console.WriteLine($"Jmenuji se {_jmeno} a je mi {Vek} let.");
    }
}

// Vytvoření objektu (instance) a použití:
Osoba o = new Osoba("Karel", 30);
o.Vek = 31;
o.PredstavSe();
```

---

### 4.2 Modifikátory přístupu (Access Modifiers)

Určují, **odkud** je třída, atribut, vlastnost nebo metoda viditelná a přístupná (princip **zapouzdření / encapsulation**).

| Klíčové slovo | Uvnitř třídy | Potomek (stejný projekt) | Jiná třída (stejný projekt) | Potomek (jiný projekt) | Kdekoli jinde | Kdy použít |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`public`** | ✅ | ✅ | ✅ | ✅ | ✅ | Veřejné rozhraní třídy (metody, vlastnosti pro ostatní) |
| **`private`** | ✅ | ❌ | ❌ | ❌ | ❌ | Vnitřní stav a pomocné metody (**výchozí pro členy třídy!**) |
| **`protected`** | ✅ | ✅ | ❌ | ✅ | ❌ | Data/metody určené pro tuto třídu a její potomky |
| **`internal`** | ✅ | ✅ | ✅ | ❌ | ❌ | Cokoliv dostupné jen v rámci aktuálního projektu/assembly (**výchozí pro `class`!**) |
| **`protected internal`** | ✅ | ✅ | ✅ | ✅ | ❌ | Dostupnost v celém aktuálním projektu **NEBO** pro potomky v jiném projektu |
| **`private protected`** | ✅ | ✅ | ❌ | ❌ | ❌ | Dostupnost jen v této třídě a potomcích **v rámci stejného projektu** |

> **Důležitá výchozí pravidla v C#:**
> - Pokud u třídy nenapíšeš nic (`class Auto`), je automaticky **`internal`**.
> - Pokud u atributu/metody uvnitř třídy nenapíšeš nic (`int x;`), je automaticky **`private`**.

``` csharp
class BankovniUcet
{
    public string Majitel;          // viditelné odkudkoli
    private decimal _zustatek;      // viditelné JEN uvnitř BankovniUcet
    protected string _typUctu;      // viditelné v BankovniUcet a v jejích potomcích (např. SporiciUcet)
    internal int InterniKod;        // viditelné kdekoli v tomto projektu

    public BankovniUcet(string majitel, decimal vklad)
    {
        Majitel = majitel;
        _zustatek = vklad;
        _typUctu = "Běžný";
    }

    public void Vloz(decimal castka)
    {
        if (castka > 0) _zustatek += castka; // uvnitř třídy k _zustatek můžeme
    }
}

// Použití z jiné třídy (např. z Program.Main):
BankovniUcet ucet = new BankovniUcet("Petr", 1000);
ucet.Majitel = "Pavel";     // ✅ OK (public)
ucet.Vloz(500);             // ✅ OK (public)
ucet.InterniKod = 42;       // ✅ OK (stejný projekt, internal)
// ucet._zustatek = 999999; // ❌ CHYBA KOMPILÁTORU (private)
// ucet._typUctu = "VIP";   // ❌ CHYBA KOMPILÁTORU (protected – nejsme potomek)
```

---

### 4.3 Atributy (Fields) vs Vlastnosti (Properties: `get`, `set`, `init`)

**Atribut (field)** je obyčejná proměnná ve třídě (konvence: `_camelCase` pro `private`).
**Vlastnost (property)** vypadá zvenčí jako proměnná, ale ve skutečnosti skrývá metody `get` (čtení) a `set`/`init` (zápis) – umožňuje kontrolovat a chránit data (konvence: `PascalCase`).

``` csharp
class Student
{
    // 1. Auto-property: čtení i zápis odkudkoli
    public string Jmeno { get; set; }

    // 2. Veřejné čtení, zápis JEN uvnitř třídy (velmi časté!)
    public int PocetBodu { get; private set; }

    // 3. Pouze pro čtení (read-only): nastavit lze jen zde nebo v konstruktoru
    public int Id { get; }

    // 4. Init-only (C# 9+): lze nastavit v konstruktoru nebo při { ... }, pak už nejde měnit
    public string RodneCislo { get; init; }

    // 5. Výrazová (vypočítaná) vlastnost – nemá vlastní úložiště, jen get
    public bool Prospel => PocetBodu >= 50;

    // 6. Plná vlastnost s privátním polem a validací (klíčové slovo 'value')
    private int _vek;
    public int Vek
    {
        get { return _vek; }
        set
        {
            if (value < 0) _vek = 0;        // 'value' = hodnota, kterou uživatel přiřazuje
            else if (value > 130) _vek = 130;
            else _vek = value;
        }
    }

    public Student(int id, string jmeno)
    {
        Id = id;            // ✅ v konstruktoru můžeme nastavit { get; }
        Jmeno = jmeno;
        PocetBodu = 0;
    }

    public void PridejBody(int body)
    {
        if (body > 0) PocetBodu += body; // ✅ uvnitř třídy funguje private set
    }
}

// Použití:
Student s = new Student(1, "Anna") { RodneCislo = "055101/1234" };
s.Vek = -5;                 // nastaví se na 0 díky validaci v set
// s.PocetBodu = 100;       // ❌ CHYBA: private set
// s.Id = 2;                // ❌ CHYBA: nemá set
// s.RodneCislo = "jiné";   // ❌ CHYBA: init jde nastavit jen při vytváření objektu
```

---

### 4.4 Konstruktory, `this` a řetězení konstruktorů

- **Konstruktor** má **stejný název jako třída** a **nemá návratový typ** (ani `void`).
- Pokud nenapíšeme žádný konstruktor, C# vytvoří prázdný bezparametrický konstruktor automaticky. Jakmile napíšeme vlastní konstruktor s parametry, ten výchozí zmizí (musíme ho případně dopsat ručně).
- **`this`** je odkaz na **aktuální instanci** (samotný objekt). Používá se pro rozlišení atributu a parametru se stejným jménem, nebo pro volání jiného konstruktoru téže třídy (`: this(...)`).

``` csharp
class Obdelnik
{
    public double Sirka { get; set; }
    public double Vyska { get; set; }

    // Konstruktor 1 (hlavní)
    public Obdelnik(double sirka, double vyska)
    {
        // pokud by se parametry jmenovaly stejně jako atributy, použili bychom this.sirka = sirka;
        Sirka = sirka;
        Vyska = vyska;
    }

    // Konstruktor 2 (přetížení – čtverec): řetězíme pomocí : this(...)
    public Obdelnik(double strana) : this(strana, strana)
    {
    }

    // Konstruktor 3 (bezparametrický): deleguje na konstruktor 1
    public Obdelnik() : this(1, 1)
    {
    }

    public Obdelnik VratSebe() => this; // vrací odkaz na tento konkrétní objekt
}

// Různé způsoby vytvoření objektu:
Obdelnik o1 = new Obdelnik(4, 5);
Obdelnik o2 = new Obdelnik(3); // čtverec 3x3
Obdelnik o3 = new Obdelnik { Sirka = 10, Vyska = 2 }; // Object Initializer (vyžaduje bezparametrický konstruktor)
```

---

### 4.5 `static`, `const` a `readonly`

- **`static`**: člen patří **samotné třídě**, ne jednotlivým objektům. Sdílejí ho všechny instance.
  - Volá se přes název třídy: `Math.Sqrt(9)`, `Trida.Metoda()`, nikoli přes objekt.
  - Uvnitř `static` metody **neexistuje `this`** a **nelze přímo přistupovat k nestatickým** atributům/metodám objektu.
  - **`static class`** (statická třída, např. `Console`, `Math`) nemůže být vytvořena pomocí `new` a může obsahovat jen statické členy.
- **Statický konstruktor (`static Trida()`)**: nemá modifikátor přístupu ani parametry; spustí se automaticky **jen jednou** před prvním použitím třídy.

``` csharp
class Hrac
{
    // Sdílené počítadlo napříč všemi hráči (patří třídě Hrac)
    public static int PocetHracu { get; private set; } = 0;

    // Konstanta: musí být známá už při kompilaci (je automaticky static)
    public const int MaxLevel = 100;

    // Readonly: lze nastavit jen při deklaraci nebo v konstruktoru (pro každý objekt jiné)
    public readonly int Id;

    public string Prezdivka { get; set; }

    public Hrac(string prezdivka)
    {
        PocetHracu++;
        Id = PocetHracu;   // ✅ v konstruktoru lze nastavit readonly
        Prezdivka = prezdivka;
    }

    public static void VypisStatistiku()
    {
        Console.WriteLine($"Celkem hráčů: {PocetHracu}, max level: {MaxLevel}");
        // Console.WriteLine(Prezdivka); // ❌ CHYBA: statická metoda nezná konkrétní instanci
    }
}

// Použití:
Hrac h1 = new Hrac("Alex");
Hrac h2 = new Hrac("Bára");
Hrac.VypisStatistiku();     // volá se přes název třídy -> Celkem hráčů: 2
```

**Srovnání `const` vs `readonly` vs `static readonly`:**

| Vlastnost | `const` | `readonly` | `static readonly` |
| :--- | :--- | :--- | :--- |
| Kdy se nastavuje? | Při **kompilaci** (musí být literál/výraz) | Při deklaraci nebo v **konstruktoru** | Při deklaraci nebo ve **statickém konstruktoru** |
| Je společné pro všechny instance? | Ano (automaticky `static`) | Ne (každý objekt má vlastní kopii) | Ano |
| Podporuje objekty (`new ...`), pole? | ❌ Ne (jen základní typy a `string`) | ✅ Ano (libovolný typ) | ✅ Ano (libovolný typ) |

---

### 4.6 Dědičnost (`:`), `base` a polymorfismus (`virtual`, `override`, `new`, `sealed`)

- **Dědičnost** umožňuje vytvořit novou třídu (potomka), která převezme vlastnosti a metody existující třídy (předka / rodiče) a přidá nové nebo změní stávající.
- V C# může třída dědit **pouze z jedné** rodičovské třídy (**jednoduchá dědičnost**).
- **`base`**: odkazuje na předka – `: base(...)` volá konstruktor předka, `base.Metoda()` volá původní metodu předka.
- **`virtual` + `override`**: umožňuje **polymorfismus** – když máme proměnnou typu předka (např. `Bojovnik b = new Mag(...);`), zavolá se přepsaná metoda potomka.
- **`new`** před metodou v potomkovi původní metodu jen **skryje** (nefunguje polymorfně přes proměnnou typu předka – používej jen výjimečně).
- **`sealed`**:
  - `sealed class TajnaTrida` → z této třídy už **nikdo nemůže dědit**.
  - `public sealed override void Metoda()` → další potomci už tuto metodu nemohou znovu přepsat (`override`).

``` csharp
class Bojovnik
{
    protected string _jmeno;    // protected -> potomek Mag k tomu má přímý přístup
    public int Utok { get; protected set; }

    public Bojovnik(string jmeno, int utok)
    {
        _jmeno = jmeno;
        Utok = utok;
    }

    // 'virtual' povoluje potomkům tuto metodu přepsat pomocí 'override'
    public virtual void Zautoc()
    {
        Console.WriteLine($"{_jmeno} útočí mečem za {Utok} HP.");
    }

    // Přepis metody ToString() zděděné ze základní třídy 'object' (hezký výpis objektu)
    public override string ToString()
    {
        return $"Bojovník {_jmeno} (Útok: {Utok})";
    }
}

class Mag : Bojovnik    // Mag dědí z Bojovnik
{
    public int Mana { get; private set; }

    // ': base(...)' předá parametry konstruktoru předka (Bojovnik)
    public Mag(string jmeno, int utok, int mana) : base(jmeno, utok)
    {
        Mana = mana;
    }

    // 'override' přepíše virtuální metodu předka (polymorfismus)
    public override void Zautoc()
    {
        if (Mana >= 10)
        {
            Mana -= 10;
            Console.WriteLine($"{_jmeno} sesílá kouzlo za {Utok * 2} HP!");
        }
        else
        {
            base.Zautoc(); // zavolá původní metodu Zautoc() z Bojovnik
        }
    }
}

// Polymorfismus v praxi:
List<Bojovnik> druzina = new List<Bojovnik>
{
    new Bojovnik("Aragorn", 15),
    new Mag("Gandalf", 12, 50)
};

foreach (Bojovnik b in druzina)
{
    b.Zautoc(); // pro Aragorna zavolá Bojovnik.Zautoc(), pro Gandalfa Mag.Zautoc()!
}
Console.WriteLine(druzina[0]); // automaticky zavolá ToString()
```

---

### 4.7 `abstract` třídy vs `interface` (rozhraní)

- **`abstract class`**: neúplná šablona pro potomky. **Nelze** z ní vytvořit objekt (`new Zvire()` nejde). Může mít konstruktor, atributy i běžné hotové metody, ale i **`abstract` metody** bez těla (ty **musí** potomek doplnit přes `override`).
- **`interface`**: čistý **kontrakt** („co třída umí“). Třída může implementovat **více rozhraní najednou** (konvence názvu začíná velkým `I`, např. `IPlavajici`).

``` csharp
// Abstraktní třída (společný základ)
abstract class Zvire
{
    public string Jmeno { get; set; }

    protected Zvire(string jmeno) => Jmeno = jmeno;

    public void Spi() => Console.WriteLine($"{Jmeno} spí."); // hotová metoda
    public abstract void VydejZvuk(); // abstraktní metoda – potomek ji MUSÍ implementovat
}

// Rozhraní (schopnosti / kontrakty)
interface IPlavajici
{
    void Plav();
}

interface ILetajici
{
    void Let();
}

// Kachna dědí z jedné třídy (Zvire), ale implementuje dvě rozhraní
class Kachna : Zvire, IPlavajici, ILetajici
{
    public Kachna(string jmeno) : base(jmeno) { }

    public override void VydejZvuk() => Console.WriteLine("Kvák!");
    public void Plav() => Console.WriteLine($"{Jmeno} plave na rybníku.");
    public void Let() => Console.WriteLine($"{Jmeno} letí.");
}
```

**Srovnání `abstract class` vs `interface`:**

| Vlastnost | `abstract class` | `interface` |
| :--- | :--- | :--- |
| Lze udělat `new`? | ❌ Ne | ❌ Ne |
| Kolik jich může třída zdědit/implementovat? | Pouze **1** | **Libovolně mnoho** |
| Může obsahovat datové atributy (fields) a konstruktor? | ✅ Ano | ❌ Ne (jen hlavičky metod/vlastností) |
| Klíčové slovo v potomkovi | `override` | Bez `override` (jen napíšeme `public` implementaci) |
| Kdy použít? | Společný základ „je to druh něčeho“ (`Pes` je `Zvire`) | Schopnost / kontrakt „umí něco“ (`IComparable`, `IDisposable`) |

---

### 4.8 Další související typy v C# (`struct`, `enum`, `record`, generika `<T>`)

- **`class` vs `struct` vs `record`**:
  - **`class`**: **referenční typ** – proměnná drží jen odkaz (adresu) do paměti (halda / heap). Změna přes druhou proměnnou změní tentýž objekt. Podporuje dědičnost.
  - **`struct`**: **hodnotový typ** – při přiřazení se zkopírují všechna data (vhodné pro malé struktury jako `Bod2D`, `Barva`). Nepodporuje dědičnost z jiné třídy/struktury.
  - **`record`**: speciální typ pro přenos dat (od C# 9), umí stručný zápis a porovnává objekty **podle hodnot** (`==` porovná obsah, ne jen adresu).
- **`enum`**: výčet pojmenovaných konstant (zvyšuje čitelnost kódu místo „magických čísel“).
- **Generická třída (`<T>`)**: třída parametrizovaná typem `T` (podobně jako `List<T>`).

``` csharp
enum StavObjednavky { Nova, Zaplacena, Odeslana, Dorucena }

struct Bod
{
    public double X { get; set; }
    public double Y { get; set; }
    public Bod(double x, double y) { X = x; Y = y; }
}

record Polozka(string Nazev, decimal Cena); // stručný neměnný datový typ

class Krabice<T> // generická třída pro libovolný typ T
{
    public T Obsah { get; set; }
}

// Použití:
StavObjednavky stav = StavObjednavky.Zaplacena;
Krabice<int> ciselnaKrabice = new Krabice<int> { Obsah = 42 };
```

---

### 4.9 Rychlý tahák všech OOP klíčových slov

| Klíčové slovo | Význam jednou větou |
| :--- | :--- |
| `class` / `new` | Definice šablony (referenční typ) / vytvoření nové instance objektu v paměti. |
| `public` / `private` | Přístupný odkudkoli / přístupný jen uvnitř této třídy (výchozí pro členy). |
| `protected` / `internal` | Přístupný v třídě a jejích potomcích / přístupný v celém aktuálním projektu (výchozí pro třídu). |
| `get` / `set` / `init` / `value` | Čtení vlastnosti / zápis vlastnosti / zápis jen při inicializaci / přiřazovaná hodnota v `set`. |
| `this` / `base` | Odkaz na aktuální objekt (nebo jiný konstruktor) / odkaz na předka (nebo jeho konstruktor). |
| `static` | Patří celé třídě, ne konkrétnímu objektu (volá se přes `NazevTridy.Clen`). |
| `const` / `readonly` | Konstanta známá při kompilaci / hodnota nastavitelná nejpozději v konstruktoru. |
| `virtual` / `override` | Metodu předka lze přepsat / metoda potomka přepisuje virtuální nebo abstraktní metodu předka. |
| `abstract` / `interface` | Neúplná třída nebo metoda bez implementace / čistý kontrakt metod a vlastností. |
| `sealed` | Zákaz dědění ze třídy nebo dalšího přepisování (`override`) metody. |
| `struct` / `enum` / `record` | Hodnotový typ / pojmenovaný výčet konstant / datový typ porovnávaný podle hodnoty. |

------------------------------------------------------------------------

## 5. Podmínky

### if / else if / else

``` csharp
int vek = 18;

if (vek < 18)
{
    Console.WriteLine("Nezletilý");
}
else if (vek == 18)
{
    Console.WriteLine("Právě plnoletý");
}
else
{
    Console.WriteLine("Dospělý");
}
```

### switch

``` csharp
int den = 2;

switch (den)
{
    case 1:
        Console.WriteLine("Pondělí");
        break;
    case 2:
        Console.WriteLine("Úterý");
        break;
    default:
        Console.WriteLine("Jiný den");
        break;
}
```

------------------------------------------------------------------------

## 6. Cykly

### while
- dokud platí podmínka
``` csharp
int i = 0;

while (i < 5)
{
    Console.WriteLine(i);
    i++;
}
```

### for
- když známe počet opakování
- *i* se nazývá iterační proměnná, jeden průchod je iterace
``` csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}
```

### foreach
- vhodné pro procházení listů, slovníků, ...
``` csharp
List<int> cisla = new List<int> { 1, 2, 3 };

foreach (int cislo in cisla)
{
    Console.WriteLine(cislo);
}
```

------------------------------------------------------------------------

## 7. Čtení a výpis z/do konzole (`Console`)

### Výpis do konzole

``` csharp
Console.WriteLine("Vypíše text a odřádkuje");
Console.Write("Vypíše text bez odřádkování");

string jmeno = "Eva";
double cena = 123.456;
Console.WriteLine($"Ahoj {jmeno}, cena je {cena:F2} Kč."); // :F2 = 2 desetinná místa
```

### Načtení jednoho řádku a bezpečný převod na číslo

``` csharp
string vstup = Console.ReadLine(); // přečte řádek jako string (vrací null na konci vstupu / EOF)

// Rychlý převod (pokud uživatel zadá text místo čísla, program spadne na výjimku):
int cislo = int.Parse(Console.ReadLine());
double desetinne = double.Parse(Console.ReadLine());
// nebo: int cislo = Convert.ToInt32(Console.ReadLine());

// Bezpečný převod pomocí TryParse (nespadne, opakuje dotaz při chybě):
int vek;
while (!int.TryParse(Console.ReadLine(), out vek))
{
    Console.WriteLine("Neplatné číslo, zadejte znovu:");
}
```

### Čtení jednoho znaku nebo klávesy

``` csharp
int kodZnaku = Console.Read(); // přečte 1 znak ze vstupního proudu jako ASCII/Unicode int (-1 = konec)
char znak = (char)kodZnaku;

ConsoleKeyInfo klavesa = Console.ReadKey();     // čeká na stisk klávesy a vypíše ji
ConsoleKeyInfo skryta = Console.ReadKey(true);  // true = stisknutou klávesu nezobrazí v konzoli
```

### Načtení řady čísel oddělených mezerami na jednom řádku

``` csharp
// RemoveEmptyEntries zabrání chybě při více mezerách za sebou nebo mezeře na konci řádku
string[] casti = Console.ReadLine().Trim().Split(' ', StringSplitOptions.RemoveEmptyEntries);
int[] cisla = new int[casti.Length];

for (int i = 0; i < casti.Length; i++)
{
    cisla[i] = int.Parse(casti[i]);
}
```

Zkrácený zápis (pole i `List`):

``` csharp
int[] cisla = Array.ConvertAll(
    Console.ReadLine().Trim().Split(' ', StringSplitOptions.RemoveEmptyEntries),
    int.Parse
);

// Do Listu (např. při dělení čárkou nebo středníkem):
List<int> seznamCisel = new List<int>(
    Array.ConvertAll(Console.ReadLine().Split(';'), int.Parse)
);
```

### Čtení neznámého počtu řádků z konzole

``` csharp
// 1. Dokud nepřijde konec vstupu (EOF – např. přesměrovaný soubor nebo Ctrl+Z / Ctrl+D):
string radek;
while ((radek = Console.ReadLine()) != null)
{
    Console.WriteLine($"Načteno: {radek}");
}

// 2. Dokud uživatel nezadá prázdný řádek:
string vstupRadek;
while (!string.IsNullOrWhiteSpace(vstupRadek = Console.ReadLine()))
{
    Console.WriteLine($"Zadáno: {vstupRadek}");
}
```

------------------------------------------------------------------------

## 8. Čtení a zápis souborů (`StreamReader` a `StreamWriter`)

> Pro práci se soubory a proudy přidej na začátek souboru:
> ``` csharp
> using System.IO;
> using System.Text; // volitelně pro Encoding.UTF8
> ```

### Proč vždy používat blok `using`

`StreamReader` i `StreamWriter` drží soubor otevřený v operačním systému. Příkaz `using` zaručí, že se proud na konci bloku **automaticky zavře a uvolní** (zavolá `Dispose()`), i když uvnitř dojde k chybě.

``` csharp
// 1. Klasický blok using (zavře se na konci složených závorek):
using (StreamReader sr = new StreamReader("data.txt"))
{
    // práce se souborem
}

// 2. Moderní zkrácený using (C# 8+, zavře se na konci aktuální metody/bloku):
using StreamReader sr2 = new StreamReader("data.txt");
```

### Cesty k souborům

- Program spuštěný z IDE obvykle běží ve složce `bin/Debug/netX.0/`, takže soubor v kořenu projektu bývá o 3 složky výš:
  - `"../../../data.txt"` (dopředná lomítka fungují na Windows, Linuxu i macOS)
  - `@"..\..\..\data.txt"` (`@` před uvozovkami = verbatim řetězec, zpětná lomítka se nemusí zdvojovat)
- Absolutní cesta: `@"C:\Skola\data.txt"`

### Čtení ze souboru pomocí `StreamReader`

**Vzor 1 – čtení po řádcích pomocí `EndOfStream`:**

``` csharp
using (StreamReader sr = new StreamReader("vstup.txt", Encoding.UTF8))
{
    while (!sr.EndOfStream) // dokud nejsme na konci proudu
    {
        string radek = sr.ReadLine();
        Console.WriteLine(radek);
    }
}
```

**Vzor 2 – čtení po řádcích kontrolou `!= null`:**

``` csharp
using (StreamReader sr = new StreamReader("vstup.txt", Encoding.UTF8))
{
    string radek;
    while ((radek = sr.ReadLine()) != null) // ReadLine() vrátí null na konci souboru
    {
        Console.WriteLine(radek);
    }
}
```

**Další metody `StreamReader` (celý soubor najednou nebo po znacích):**

``` csharp
using (StreamReader sr = new StreamReader("vstup.txt", Encoding.UTF8))
{
    string celyObsah = sr.ReadToEnd(); // načte celý zbývající text najednou do jednoho stringu
}

using (StreamReader sr = new StreamReader("vstup.txt", Encoding.UTF8))
{
    // sr.Peek() zjistí další znak bez posunu, sr.Read() ho přečte (-1 = konec souboru)
    while (sr.Peek() != -1)
    {
        char znak = (char)sr.Read();
        Console.Write(znak);
    }
}
```

**Praktický příklad – čtení čísel ze souboru:**

``` csharp
List<int> cisla = new List<int>();
using (StreamReader sr = new StreamReader("cisla.txt"))
{
    while (!sr.EndOfStream)
    {
        string radek = sr.ReadLine();
        if (string.IsNullOrWhiteSpace(radek)) continue; // přeskočení prázdných řádků

        // Pokud je na každém řádku jedno číslo:
        // cisla.Add(int.Parse(radek.Trim()));

        // Pokud je na řádku více čísel oddělených mezerou:
        string[] casti = radek.Trim().Split(' ', StringSplitOptions.RemoveEmptyEntries);
        foreach (string cast in casti)
        {
            cisla.Add(int.Parse(cast));
        }
    }
}
```

**Praktický příklad – čtení CSV souboru (např. `Id;Jmeno;Znamka`) do objektů:**

``` csharp
List<Student> studenti = new List<Student>();
using (StreamReader sr = new StreamReader("studenti.csv", Encoding.UTF8))
{
    sr.ReadLine(); // volitelné: přeskočí první řádek, pokud obsahuje hlavičku

    while (!sr.EndOfStream)
    {
        string radek = sr.ReadLine();
        if (string.IsNullOrWhiteSpace(radek)) continue;

        string[] sloupce = radek.Split(';'); // případně ','
        int id = int.Parse(sloupce[0]);
        string jmeno = sloupce[1];
        int body = int.Parse(sloupce[2]);

        Student s = new Student(id, jmeno);
        s.PridejBody(body);
        studenti.Add(s);
    }
}
```

### Zápis do souboru pomocí `StreamWriter`

``` csharp
// 1. Vytvoření nového souboru nebo PŘEPSÁNÍ existujícího:
using (StreamWriter sw = new StreamWriter("vystup.txt", append: false, Encoding.UTF8))
{
    sw.WriteLine("První řádek v souboru");
    sw.Write("Bez odřádkování ");
    sw.WriteLine(42);
    // sw.Flush(); // zapíše data z vyrovnávací paměti na disk okamžitě (using to na konci udělá sám)
}

// 2. PŘIPSÁNÍ na konec existujícího souboru (append: true):
using (StreamWriter sw = new StreamWriter("vystup.txt", append: true, Encoding.UTF8))
{
    sw.WriteLine("Tento řádek se přidá na konec.");
}
```

### Bezpečná práce se soubory a ošetření chyb

``` csharp
string cesta = "data.txt";

if (!File.Exists(cesta))
{
    Console.WriteLine("Soubor neexistuje!");
    return;
}

try
{
    using (StreamReader sr = new StreamReader(cesta, Encoding.UTF8))
    {
        Console.WriteLine(sr.ReadToEnd());
    }
}
catch (FileNotFoundException)
{
    Console.WriteLine("Soubor nebyl nalezen.");
}
catch (IOException ex)
{
    Console.WriteLine($"Chyba při čtení/zápisu souboru: {ex.Message}");
}
```

> **Tip:** Pro malé soubory existují i jednořádkové zkratky (`File.ReadAllLines(cesta)`, `File.ReadAllText(cesta)`, `File.WriteAllLines(cesta, pole)`), ale **`StreamReader` a `StreamWriter`** jsou obecnější, šetří paměť u velkých souborů a umožňují číst i zapisovat postupně řádek po řádku.

------------------------------------------------------------------------

## 9. Rychlé tipy

-   `;` ukončuje příkaz
-   `{ }` označují blok kódu – omezují existenci proměnných
-   C# je **silně typovaný jazyk**
-   `using System;` je potřeba pro `Console`, `using System.IO;` pro `StreamReader` / `StreamWriter` / `File`
-   Výchozí viditelnost: třída je **`internal`**, její členy (atributy, metody) jsou **`private`**
-   `StreamReader` a `StreamWriter` otevírej vždy v bloku **`using (...)`**, aby se soubor spolehlivě zavřel

------------------------------------------------------------------------
