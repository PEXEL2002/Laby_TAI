# Podstawy JavaScript

Materiał do nauki obejmujący kluczowe zagadnienia z podstaw języka JavaScript.

## 1. Wprowadzenie do JavaScript i składnia

### Rola JavaScript na stronie internetowej
Tworzenie stron opiera się na trzech filarach:
* **HTML** – struktura i treść strony (szkielet).
* **CSS** – wygląd, układ i stylizacja.
* **JavaScript (JS)** – interaktywność, logika, reagowanie na działania użytkownika, obliczenia oraz dynamiczna modyfikacja strony.

### Sposoby dołączania skryptów (`<script>`)
1. **Skrypt zewnętrzny (zalecany):** Kod znajduje się w osobnym pliku z rozszerzeniem `.js`, podpiętym w HTML za pomocą znacznika `<script>`.
   * W sekcji `<head>` z atrybutem `defer` (skrypt pobierze się w tle i uruchomi dopiero po wczytaniu całego HTML):
     ```html
     <script src="skrypt.js" defer></script>
     ```
   * Na samym końcu sekcji `<body>` (tuż przed `</body>`):
     ```html
     <script src="skrypt.js"></script>
     ```
2. **Skrypt wewnętrzny:** Kod wpisany bezpośrednio w dokumencie HTML wewnątrz znaczników `<script> ... </script>`.

### Konsola i `console.log()`
* **Konsola deweloperska** (otwierana w przeglądarce klawiszem `F12` lub `Ctrl + Shift + I` $\rightarrow$ zakładka *Console*) służy do testowania kodu i sprawdzania błędów.
* **`console.log()`** – instrukcja wypisująca dowolną wartość lub komunikat w konsoli przeglądarki.
  ```javascript
  console.log("Witaj świecie!");
  console.log(2 + 2);
  ```

### Komentarze i podstawowe zasady składni
* **Wielkość liter ma znaczenie (case-sensitive):** `zmienna`, `Zmienna` i `ZMIENNA` to trzy różne nazwy.
* **Średniki (`;`):** Zaleca się stawianie ich na końcu każdej instrukcji.
* **Komentarze** (ignorowane przez przeglądarkę, służą do opisywania kodu):
  ```javascript
  // To jest komentarz jednoliniowy

  /*
     To jest komentarz
     wieloliniowy
  */
  ```

---

## 2. Zmienne i typy danych

### Deklarowanie zmiennych: `let`, `const` i `var`
* **`let`** – zmienna blokowa, której wartość **można zmieniać** w trakcie działania programu.
* **`const`** – stała blokowa (ang. *constant*), której wartości **nie można nadpisać** po utworzeniu (musi mieć od razu przypisaną wartość). Używamy jej domyślnie.
* **`var`** – przestarzały sposób deklarowania zmiennych (posiada zasięg funkcyjny, może powodować błędy – w nowoczesnym JS unikamy jej używania).

```javascript
const rokUrodzenia = 2008; // stała - nie można zmienić
let wiek = 17;             // zmienna - można zmienić
wiek = 18;                 // poprawna zmiana wartości
```

### Podstawowe typy danych (prymitywne)
1. **`string`** – tekst zapisany w cudzysłowie (`"..."`, `'...'` lub backtickach `` `...` ``).
2. **`number`** – liczby (zarówno całkowite, jak i zmiennoprzecinkowe z kropką, np. `10`, `3.14`, `-5`).
3. **`boolean`** – typ logiczny przyjmujący tylko dwie wartości: `true` (prawda) lub `false` (fałsz).
4. **`undefined`** – zmienna została zadeklarowana, ale nie przypisano jej jeszcze żadnej wartości.
5. **`null`** – celowy brak wartości (pusta wartość ustawiona przez programistę).

### Sprawdzanie i konwersja typów
* **Operator `typeof`** sprawdza, jakiego typu jest dana wartość lub zmienna:
  ```javascript
  let imie = "Ala";
  let punkty = 50;
  let zaliczone = true;
  let brakDanych;

  console.log(typeof imie);       // "string"
  console.log(typeof punkty);     // "number"
  console.log(typeof zaliczone);  // "boolean"
  console.log(typeof brakDanych); // "undefined"
  ```

* **Konwersja typów:**
  * Na liczbę: `Number("123")` $\rightarrow$ `123`
  * Na tekst: `String(123)` $\rightarrow$ `"123"`
  * Na wartość logiczną: `Boolean(1)` $\rightarrow$ `true`, `Boolean(0)` $\rightarrow$ `false`, `Boolean("")` $\rightarrow$ `false`

---

## 3. Operatory i pobieranie danych od użytkownika

### Operatory arytmetyczne i przypisania
* **Arytmetyczne:**
  * `+` dodawanie (uwaga: dla tekstów działa jak łączenie, tzw. konkatenacja)
  * `-` odejmowanie
  * `*` mnożenie
  * `/` dzielenie
  * `%` modulo (reszta z dzielenia, np. `10 % 3` daje `1` – przydatne do sprawdzania parzystości: `x % 2 === 0`)
  * `**` potęgowanie (np. `2 ** 3` daje `8`)
  * `++` inkrementacja (zwiększenie o 1), `--` dekrementacja (zmniejszenie o 1)
* **Przypisania:**
  * `=` przypisanie wartości (`x = 5`)
  * `+=`, `-=`, `*=`, `/=` skrócony zapis operacji (np. `x += 3` oznacza `x = x + 3`)

### Operatory porównania i logiczne
* **Porównania** (zawsze zwracają `true` lub `false`):
  * `===` równe (sprawdza wartość **oraz** typ – **zalecane**)
  * `!==` różne (sprawdza wartość **oraz** typ)
  * `==` równe (sprawdza tylko wartość, konwertuje typy – unikamy)
  * `!=` różne (sprawdza tylko wartość)
  * `>`, `<`, `>=`, `<=` większe, mniejsze, większe lub równe, mniejsze lub równe
* **Logiczne:**
  * `&&` (**I** / AND) – prawda tylko wtedy, gdy **oba** warunki są prawdziwe.
  * `||` (**LUB** / OR) – prawda, gdy **przynajmniej jeden** warunek jest prawdziwy.
  * `!` (**NIE** / NOT) – zaprzeczenie (odwraca wartość logiczną, np. `!true` to `false`).

### Pobieranie danych: `prompt()` i konwersja na liczby
Funkcja **`prompt()`** wyświetla okno dialogowe z polem tekstowym. **Ważne:** `prompt()` **zawsze zwraca tekst (`string`)**, nawet jeśli użytkownik wpisze cyfry.

Aby wykonać na nich obliczenia matematyczne, należy zamienić tekst na liczbę:
* **`Number(tekst)`** – zamienia cały tekst na liczbę (całkowitą lub ułamkową). Jeśli tekst zawiera litery, zwraca `NaN` (*Not a Number*).
* **`parseInt(tekst)`** – wyciąga z początku tekstu **liczbę całkowitą** (ucina część po kropce, np. `parseInt("15.9px")` $\rightarrow$ `15`).
* **`parseFloat(tekst)`** – wyciąga z początku tekstu **liczbę zmiennoprzecinkową** (np. `parseFloat("15.9px")` $\rightarrow$ `15.9`).

```javascript
// Przykład prostych obliczeń:
const a = Number(prompt("Podaj pierwszą liczbę:"));
const b = Number(prompt("Podaj drugą liczbę:"));
const suma = a + b;

console.log("Suma wynosi: " + suma);
```

---

## 4. Instrukcje warunkowe

### Instrukcja `if`, `else if`, `else`
Pozwala wykonać określony blok kodu w zależności od spełnienia warunku.

```javascript
const punkty = 75;

if (punkty >= 90) {
    console.log("Ocena: 5");
} else if (punkty >= 70) {
    console.log("Ocena: 4");
} else if (punkty >= 50) {
    console.log("Ocena: 3");
} else {
    console.log("Ocena: 2 (niezaliczony)");
}
```

### Porównania ścisłe (`===`) i operatory logiczne w warunkach
Zawsze stosuj porównanie ścisłe `===`, aby uniknąć błędów z typami danych (np. `"5" === 5` to `false`, podczas gdy `"5" == 5` to `true`).

```javascript
const wiek = 20;
const maBilet = true;

// Operator && (oba warunki muszą być spełnione)
if (wiek >= 18 && maBilet === true) {
    console.log("Możesz wejść na seans.");
}

// Operator || (wystarczy jeden warunek)
const dzien = "sobota";
if (dzien === "sobota" || dzien === "niedziela") {
    console.log("Jest weekend!");
}
```

### Instrukcja `switch`
Stosowana, gdy porównujemy jedną zmienną z wieloma konkretnymi wartościami (działa na zasadzie ścisłego porównania `===`).
* **`break`** – przerywa działanie `switch` po znalezieniu pasującego przypadku (brak `break` spowoduje wykonanie kolejnych przypadków).
* **`default`** – wykonuje się, gdy żaden `case` nie pasuje (odpowiednik `else`).

```javascript
const ocena = 4;

switch (ocena) {
    case 5:
        console.log("Bardzo dobry");
        break;
    case 4:
        console.log("Dobry");
        break;
    case 3:
        console.log("Dostateczny");
        break;
    default:
        console.log("Inna ocena");
}
```

---

## 5. Pętle

Pętle służą do wielokrotnego powtarzania tego samego fragmentu kodu.

### Pętla `for`
Używana najczęściej, gdy **znamy dokładną liczbę powtórzeń**. Składa się z trzech części:
1. Inicjalizacja licznika (`let i = 1`)
2. Warunek zakończenia (`i <= 5`)
3. Zmiana licznika po każdym obiegu (`i++`)

```javascript
// Wypisze liczby od 1 do 5
for (let i = 1; i <= 5; i++) {
    console.log("Obieg numer: " + i);
}
```

### Pętla `while`
Wykonuje się tak długo, jak długo warunek jest prawdziwy. Warunek sprawdzany jest **przed** każdym obiegiem (jeśli od początku jest fałszywy, pętla nie wykona się ani razu).

```javascript
let licznik = 1;

while (licznik <= 3) {
    console.log("Licznik: " + licznik);
    licznik++; // Pamiętaj o zmianie licznika!
}
```

### Pętla `do...while`
Podobna do `while`, ale warunek sprawdzany jest **po** wykonaniu bloku kodu. Oznacza to, że pętla wykona się **przynajmniej jeden raz**, nawet jeśli warunek jest od początku fałszywy.

```javascript
let haslo;

do {
    haslo = prompt("Podaj tajne hasło:");
} while (haslo !== "tajne123");

console.log("Dostęp przyznany!");
```

### Unikanie pętli nieskończonych
**Pętla nieskończona** powstaje, gdy warunek zakończenia nigdy nie staje się fałszywy (np. zapomnimy o `i++` lub napiszemy zły znak porównania). Powoduje to zawieszenie karty przeglądarki.
* *Błąd:* `for (let i = 1; i > 0; i++)` – `i` zawsze będzie większe od `0`.
* *Błąd:* Brak aktualizacji zmiennej sterującej wewnątrz pętli `while`.

---

## 6. Funkcje

Funkcja to wydzielony, nazwany blok kodu, który wykonuje określone zadanie i można go wielokrotnie wywoływać w różnych miejscach programu.

### Deklarowanie i wywoływanie funkcji
```javascript
// 1. Deklaracja funkcji
function przywitajSie() {
    console.log("Cześć! Miło Cię widzieć.");
}

// 2. Wywołanie funkcji (można wywołać wielokrotnie)
przywitajSie();
przywitajSie();
```

### Parametry i argumenty
* **Parametry** – zmienne wpisane w nawiasach podczas **deklarowania** funkcji (działają jak puste miejsca na dane).
* **Argumenty** – konkretne wartości przekazywane podczas **wywoływania** funkcji.

```javascript
// 'imie' i 'wiek' to PARAMETRY
function przedstawOsobe(imie, wiek) {
    console.log("Mam na imię " + imie + " i mam " + wiek + " lat.");
}

// "Kacper" i 17 to ARGUMENTY
przedstawOsobe("Kacper", 17);
przedstawOsobe("Zuzia", 16);
```

### Instrukcja `return`
Instrukcja **`return`** zwraca wynik działania funkcji do miejsca, z którego została wywołana, oraz **natychmiast kończy** jej wykonywanie.

```javascript
function obliczPoleProstokata(a, b) {
    const pole = a * b;
    return pole; // Zwraca wynik na zewnątrz funkcji
    console.log("Ten tekst nigdy się nie wyświetli!");
}

// Zapisujemy zwrócony wynik do zmiennej
const wynik = obliczPoleProstokata(5, 4);
console.log("Pole wynosi: " + wynik); // Wynik: 20
```

### Zakres zmiennych (Scope) i podział programu
* **Zakres lokalny:** Zmienne utworzone (`let`, `const`) **wewnątrz funkcji** istnieją tylko w niej – nie można ich odczytać poza funkcją.
* **Zakres globalny:** Zmienne utworzone **poza funkcjami** są widoczne w całym skrypcie (również wewnątrz funkcji).

```javascript
const podatek = 0.23; // Zmienna globalna

function obliczBrutto(netto) {
    const kwotaBrutto = netto + (netto * podatek); // Zmienna lokalna
    return kwotaBrutto;
}

console.log(obliczBrutto(100)); // Działa -> 123
// console.log(kwotaBrutto);    // BŁĄD! Zmienna lokalna nie istnieje poza funkcją
```

**Dlaczego dzielimy program na funkcje?**
* Unikamy powtarzania tego samego kodu (zasada *DRY – Don't Repeat Yourself*).
* Kod jest bardziej czytelny, łatwiejszy do zrozumienia i szybszy w naprawianiu błędów.
