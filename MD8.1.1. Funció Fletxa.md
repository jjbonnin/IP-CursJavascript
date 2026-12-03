# MD8.1.1. Funció Fletxa

# 🗂️ MD8.1.1. Funció Fletxa aplicada a diccionaris

Les funcions fletxa ens seran útils per consultar, transformar i ordenar diccionaris.

Primer, recordem la transformació cap a funció fletxa:

### 🔹 Funció tradicional

#### function (a) {

#### return a + 100;

#### }

### 🔹 Fletxa pas a pas

#### // 1.Eliminam function

#### (a) => {

#### return a + 100;

#### }

#### // 2.Eliminam les claus

#### (a) => a + 100

#### // 3. Eliminam els parèntesi (ja que només tenim un paràmetre)

#### a => a + 100

## 🧠 Aplicació directa en diccionaris

### 📌 1. Recórrer un diccionari

Un diccionari en JS no és iterable directament, però podem obtenir:

les claus → Object.keys(d)

els valors → Object.values(d)

les parelles → Object.entries(d)

Exemple

#### const notes = { anna: 8, joan: 6, pau: 9 };

#### Object.entries(notes).forEach(([alumne, nota]) => {

#### console.log(`${alumne} té un ${nota}`);

#### });

### 📌 2. Ordenar un diccionari pel valor

⚠️ Nota important: Els objectes no mantenen l’ordre de forma fiable. Per tant, ordenam l’array de parelles, no l’objecte.

### 🔹 Ordenar pel valor (creixent)

#### const notes = { anna: 8, joan: 6, pau: 9 };

#### const ordenat = Object.entries(notes)

#### .sort((a, b) => a[1] - b[1]); // funció fletxa!

#### console.log(ordenat);

#### /*

#### [

#### ['joan', 6],

#### ['anna', 8],

#### ['pau', 9]

#### ]

#### */

### 🔹 Ordenar pel valor (decreixent)

#### const ordenatDesc = Object.entries(notes)

#### .sort((a, b) => b[1] - a[1]);

#### console.log(ordenatDesc);

### 📌 3. Transformar valors d’un diccionari

#### Exemple: sumar 1 punt a totes les notes.

#### const notes = { anna: 8, joan: 6, pau: 9 };

#### const notesMod = Object.fromEntries(

#### Object.entries(notes).map(([clau, valor]) => [clau, valor + 1])

#### );

#### console.log(notesMod);

#### // { anna: 9, joan: 7, pau: 10 }

Hem usat una funció fletxa dins map.

### 📌 4. Filtrar valors d’un diccionari

Exemple: només alumnes amb nota ≥ 8.

#### const notes = { anna: 8, joan: 6, pau: 9 };

#### const aprovats = Object.fromEntries(

#### Object.entries(notes).filter(([clau, valor]) => valor >= 8)

#### );

#### console.log(aprovats);

#### // { anna: 8, pau: 9 }

## 📝 MD8.3 Resum

🤗 En aquest mòdul hem après:

### 🔸 Diccionaris en JavaScript = objectes

const dicc = { clau: valor };

### 🔸 Com recórrer-los

Object.keys()

Object.values()

Object.entries()

### 🔸 Funcions fletxa aplicades a diccionaris

Ordenació

Transformació (map)

Filtrat (filter)

### 🔸 L’objecte NO manté l’ordre → cal treballar amb arrays
