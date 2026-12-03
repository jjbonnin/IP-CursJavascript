# MD4.1 Nombres enters

# 🧮 Nombres enters (int)

Els nombres enters a JavaScript serveixen per fer operacions bàsiques com sumes, restes, multiplicacions o divisions. No s’utilitzen per representar decimals o fraccions.

#### Exemples de nombres enters: 1, 3, -15, 250...

## 🧩 Exemple 1

Realitzam una suma de dos nombres enters

// Variables

let a = 1234;

let b = 23;

// Execució

console.log(a + b);

Resultat:

1257

## ⚠️ Atenció

Encara que les variables siguin de tipus nombre enter, en fer una divisió, el resultat pot contenir part decimal.

## 🧩 Exemple 2

Dividim 25 entre 2

let x = 25;

let y = 2;

console.log(x / y);

console.log(typeof (x / y));

Resultat:

12.5

'number'

💡 En JavaScript, no hi ha una distinció explícita entre enters (int) i decimals (float): tots dos són del mateix tipus → number.

Per això:

typeof 25     // 'number'

typeof 12.5   // 'number'
