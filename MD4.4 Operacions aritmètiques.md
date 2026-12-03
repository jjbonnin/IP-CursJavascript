# MD4.4 Operacions aritmètiques

# ➕ MD4.4 Operacions aritmètiques

Una vegada hem vist els tipus de dades numèriques, és moment de conèixer les operacions aritmètiques que podem fer en JavaScript.

Els principals operadors són:

| Operació | Símbol | Exemple | Resultat |
| --- | --- | --- | --- |
| Suma | + | 5 + 2 | 7 |
| Resta | - | 9 - 4 | 5 |
| Producte | * | 3 * 4 | 12 |
| Divisió | / | 10 / 2 | 5 |
| Residu (mòdul) | % | 10 % 3 | 1 |
| Exponenciació | ** | 2 ** 3 | 8 |

### 🧩 Exemple 1 – Suma de dos nombres

#### let n1 = 100;

#### let n2 = 200;

#### console.log(n1 + " + " + n2 + " = " + (n1 + n2));

Resultat:

#### 100 + 200 = 300

### 🧩 Exemple 2 – Resta de dos nombres

#### let n1 = 112;

#### let n2 = 9;

#### console.log(n1 + " - " + n2 + " = " + (n1 - n2));

Resultat:

#### 112 - 9 = 103

### 🧩 Exemple 3 – Producte de dos nombres

#### let n1 = 9;

#### let n2 = 9;

#### console.log(n1 + " x " + n2 + " = " + (n1 * n2));

Resultat:

#### 9 x 9 = 81

### 🧩 Exemple 4 – Divisió de dos nombres

#### let n1 = 10;

#### let n2 = 3;

#### console.log(n1 + " / " + n2 + " = " + (n1 / n2));

Resultat:

#### 10 / 3 = 3.3333333333333335

### 🧩 Exemple 5 – Residu d’una divisió (mòdul)

#### let n1 = 10;

#### let n2 = 3;

#### console.log(n1 + " / " + n2 + " Residu = " + (n1 % n2));

Resultat:

#### 10 / 3 Residu = 1

### 🧩 Exemple 6 – Quocient sencer d’una divisió

En JavaScript no existeix un operador directe per obtenir el quocient sencer (com el // d’altres llenguatges).Per aconseguir-ho, podem fer servir la funció Math.floor() que arrodoneix cap avall el resultat d’una divisió.

#### let n1 = 10;

#### let n2 = 3;

#### console.log(n1 + " / " + n2 + " Quocient = " + Math.floor(n1 / n2));

Resultat:

#### 10 / 3 Quocient = 3

### 💡 Nota:

També pots utilitzar Math.trunc(n1 / n2) si només vols eliminar la part decimal sense arrodonir.
