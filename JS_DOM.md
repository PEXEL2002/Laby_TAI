# DOM – sterowanie dokumentem HTML

Materiał do lekcji: **Model DOM, wyszukiwanie elementów za pomocą `getElementById()` i `querySelector()`, odczytywanie i zmiana `textContent`, `innerHTML`, `value` oraz wybranych stylów.**

---

## 1. Czym jest model DOM?

**DOM** (*Document Object Model* – Obiektowy Model Dokumentu) to sposób, w jaki przeglądarka widzi stronę internetową. Kiedy wczytuje ona kod HTML, buduje w pamięci jego reprezentację w postaci **drzewa obiektów**.

```text
document (korzeń całego drzewa)
 └── <html>
      ├── <head>
      │    └── <title>Moja strona</title>
      └── <body>
           ├── <h1 id="naglowek">Witaj</h1>
           └── <input id="imie" type="text">
```

* Każdy znacznik HTML staje się w JavaScripcie osobnym **obiektem**, który możemy odczytać i zmodyfikować.
* Dostęp do całego dokumentu zawsze zaczynamy od głównego obiektu: **`document`**.

### Ważna zasada: Kolejność ładowania skryptu
Skrypt JS musi zostać wykonany **dopiero po wczytaniu elementów HTML**, którymi ma sterować. W przeciwnym razie JS nie znajdzie elementów na stronie (zwróci `null`).

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <title>Lekcja DOM</title>
    <!-- Opcja 1: atrybut defer w sekcji head (zalecane) -->
    <script src="skrypt.js" defer></script>
</head>
<body>
    <h1 id="tytul">Przykładowy tekst</h1>

    <!-- Opcja 2: skrypt na samym końcu sekcji body -->
    <!-- <script src="skrypt.js"></script> -->
</body>
</html>
```

---

## 2. Wyszukiwanie elementów w DOM

Aby odczytać lub zmienić element na stronie, najpierw musimy go **wyszukać i zapisać do zmiennej**.

### Metoda 1: `document.getElementById('id')`
* Szuka elementu **wyłącznie po atrybucie `id`**.
* **Uwaga:** Podajemy samą nazwę ID, **bez znaku `#`**!

```javascript
// HTML: <h1 id="main-header">Tytuł strony</h1>

const naglowek = document.getElementById('main-header');
console.log(naglowek); // Zwraca obiekt elementu <h1>
```

### Metoda 2: `document.querySelector('selektor')`
* Przyjmuje dowolny **selektor CSS** (`#id`, `.klasa`, `znacznik`, `div > p`).
* Zwraca **pierwszy** element na stronie pasujący do wzorca (lub `null`, jeśli nic nie znajdzie).

```javascript
// Szukanie po ID (tutaj znak # jest obowiązkowy!)
const naglowek = document.querySelector('#main-header');

// Szukanie po klasie (złapie pierwszy element z tą klasą)
const opis = document.querySelector('.tekst-opisu');

// Szukanie po nazwie znacznika
const pierwszyPrzycisk = document.querySelector('button');
```

### Szybkie porównanie

| Cecha | `getElementById()` | `querySelector()` |
| :--- | :--- | :--- |
| **Po czym szuka?** | Tylko po `id` | Po dowolnym selektorze CSS |
| **Składnia dla ID** | `getElementById('box')` | `querySelector('#box')` |
| **Co jeśli nie znajdzie?** | Zwraca `null` | Zwraca `null` |

---

## 3. Odczytywanie i zmiana treści: `textContent` vs `innerHTML`

### `textContent` (czysty tekst)
Operuje wyłącznie na **zwykłym tekście** wewnątrz znacznika.

```html
<p id="komunikat">Stara treść akapitu</p>
```

```javascript
const akapit = document.querySelector('#komunikat');

// 1. ODCZYT zawartości
console.log(akapit.textContent); // Wynik: "Stara treść akapitu"

// 2. ZMIANA zawartości
akapit.textContent = 'Nowa treść ustawiona przez JS!';
```
*Jeśli spróbujesz wstawić przez `textContent` tagi HTML (np. `<b>tekst</b>`), przeglądarka wyświetli je dosłownie jako zwykły tekst, a nie pogrubienie.*

### `innerHTML` (kod HTML)
Odczytuje i modyfikuje **kod HTML** znajdujący się wewnątrz elementu.

```html
<div id="pudlo"><span>Zwykły tekst</span></div>
```

```javascript
const pudlo = document.querySelector('#pudlo');

// 1. ODCZYT (zwraca tekst wraz ze znacznikami)
console.log(pudlo.innerHTML); // Wynik: "<span>Zwykły tekst</span>"

// 2. ZMIANA (przeglądarka zinterpretuje znaczniki HTML!)
pudlo.innerHTML = 'Tekst <strong>pogrubiony</strong> i <em>pochylony</em>.';
```

> **Dobra praktyka:** Używaj `textContent` do zwykłego tekstu (jest bezpieczniejszy i szybszy), a `innerHTML` tylko wtedy, gdy faktycznie wstawiasz znaczniki HTML.

---

## 4. Formularze i właściwość `value`

Elementy formularzy (`<input>`, `<select>`, `<textarea>`) nie mają tekstu między znacznikami otwierającym a zamykającym. Ich zawartość przechowuje właściwość **`value`**.

```html
<input type="text" id="pole-imie" value="Jan">
```

```javascript
const inputImie = document.getElementById('pole-imie');

// 1. ODCZYT tego, co jest wpisane w polu
console.log(inputImie.value); // Wynik: "Jan"

// 2. ZMIANA wartości w polu formularza (np. wpisanie nowej wartości lub wyczyszczenie)
inputImie.value = 'Anna';
```

---

## 5. Zmiana wybranych stylów CSS

Każdy pobrany element DOM posiada obiekt **`.style`**, przez który możemy zmieniać jego wygląd (działa jak atrybut `style="..."` w HTML).

```javascript
const box = document.querySelector('#karta');

// Odczyt stylu wpisanego inline
console.log(box.style.color);

// Zmiana wybranych właściwości CSS
box.style.color = 'white';
box.style.backgroundColor = '#2b5797'; // camelCase zamiast myślnika!
box.style.fontSize = '20px';           // wartości z jednostkami podajemy w cudzysłowie!
box.style.border = '2px solid black';
```

> **Ważna reguła:** Nazwy właściwości CSS zawierające myślnik zapisujemy w JS w formacie **camelCase** (np. `background-color` $\rightarrow$ `backgroundColor`, `margin-top` $\rightarrow$ `marginTop`, `border-radius` $\rightarrow$ `borderRadius`).

---

## 6. Zadanie praktyczne: Generator Wizytówki

### Krok 1: Przygotuj strukturę HTML (`index.html`)
Utwórz plik `index.html`, podepnij do niego swój plik `skrypt.js` (pamiętaj o `defer`) i wklej poniższy kod w sekcji `<body>`:

```html
<input type="text" id="user-input" value="Kacper">
<button id="btn-zmien">Zastosuj</button>

<div id="wizytowka">
    <h2 id="wyswietl-imie">Tutaj pojawi się imię</h2>
    <p id="status">Status: <span>nieaktywny</span></p>
</div>
```

### Krok 2: Napisz kod w JavaScript (`skrypt.js`)
Wykonaj poniższe polecenia (możesz podpiąć je pod kliknięcie przycisku `#btn-zmien` lub przetestować bezpośrednio po załadowaniu strony):

1. Wyszukaj wszystkie potrzebne elementy (`#user-input`, `#wyswietl-imie`, `#status`, `#wizytowka`) i zapisz je do stałych `const`.
2. Pobierz wartość (**`value`**) z pola `#user-input`.
3. Wstaw pobrane imię jako tekst (**`textContent`**) do nagłówka `#wyswietl-imie` (np. w formie `"Cześć, Kacper!"`).
4. Zmień zawartość paragrafu `#status` za pomocą **`innerHTML`**, tak aby słowo *aktywny* było pogrubione (`Status: <b>aktywny</b>`).
5. Zmień wybrane style elementu `#wizytowka` za pomocą **`.style`**:
   * kolor tła (`backgroundColor`),
   * kolor tekstu (`color`),
   * margines wewnętrzny (`padding`),
   * zaokrąglenie rogów (`borderRadius`).
