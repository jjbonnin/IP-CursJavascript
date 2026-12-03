# MD6.3 Amplicació de coneixements (II)

# 🧩 MD6.3 Ampliació de coneixements (II) — Llistes (Arrays) en JavaScript

En aquesta secció veurem alguns mètodes útils per treballar amb arrays a JavaScript.Aquests mètodes ens permeten afegir, eliminar, ordenar o invertir elements fàcilment.

### 👉 Afegir elements a una llista amb .push()

## Exemple 1

// Variables

let fruitesEstiu = ["meló", "albercoc"];

// Execució

// Aquí mostra només els dos valors inicials

console.log(fruitesEstiu);

// Afegim "nectarina" a la nostra llista

fruitesEstiu.push("nectarina");

console.log(fruitesEstiu);

Resultat:

["meló", "albercoc"]

["meló", "albercoc", "nectarina"]

### 👉 Afegim elements a una llista niada

## Exemple 2

// Variables

let llistaNumerada = [1, 2, 3, [100, 200]];

// Execució

// Aquí mostra només els valors de la subllista

console.log(llistaNumerada[3]);

// Afegim el número "300" dins la subllista

llistaNumerada[3].push(300);

console.log(llistaNumerada);

Resultat:

[100, 200]

[1, 2, 3, [100, 200, 300]]

### 👉 Ordenar elements d’una llista amb .sort()

## Exemple 3: Ordre numéric

// Variables

let llistaNumerada = [1, 200, 33, 2, 4];

// Execució

console.log(llistaNumerada.sort((a, b) => a - b));

Resultat:

[1, 2, 4, 33, 200]

## Exemple 4: ordenar una llista alfabèticament

// Variables

let noms = ["Antonio", "Carlos", "Bea"];

// Execució

console.log(noms.sort());

Resultat:

["Antonio", "Bea", "Carlos"]

### 👉 Eliminar elements d’una llista amb .splice()

## Exemple 5:

// Variables

let material = ["llapis", "gomes", "bolígrafs", "quaderns"];

// Execució

// Elimina permanentment "quaderns" (índex 3)

material.splice(3, 1);

console.log(material);

Resultat:

["llapis", "gomes", "bolígrafs"]

🟢 Nota:En JavaScript no existeix la paraula clau del per eliminar elements d’un array, sinó el mètode .splice(posició, quantitat).

### 👉 Invertir l’ordre d’una llista amb .reverse()

## Exemple 6:

// Variables

let llista = [1001, 4, 1002, 2, 1003, 1004];

// Execució

llista.reverse();

console.log(llista);

Resultat:

[1004, 1003, 2, 1002, 4, 1001]

### 🧩 Mètodes principals de la classe Array (llistes a JavaScript)

En JavaScript, els arrays (llistes) disposen de molts mètodes útils per afegir, eliminar, ordenar, transformar o recórrer elements.

### 🔹 1️⃣ Afegir i eliminar elements

#### ➕ .push(element)

Afegeix un element al final de la llista.

let fruites = ["poma", "pera"];

fruites.push("plàtan");

console.log(fruites);

Resultat: ["poma", "pera", "plàtan"]

#### 🔹 .pop()

Elimina l’últim element i el retorna.

let fruites = ["poma", "pera", "plàtan"];

let eliminat = fruites.pop();

console.log(fruites);   // ["poma", "pera"]

console.log(eliminat);  // "plàtan"

#### 🔹 .unshift(element)

Afegeix un element al principi de la llista.

let nombres = [2, 3, 4];

nombres.unshift(1);

console.log(nombres);

Resultat: [1, 2, 3, 4]

#### 🔹 .shift()

Elimina el primer element de la llista.

let nombres = [1, 2, 3];

nombres.shift();

console.log(nombres);

Resultat: [2, 3]

#### 🔹 .splice(posició, quantitat, nousElements...)

Permet afegir o eliminar elements a una posició concreta.

let animals = ["gat", "ca", "peix", “cranc”];

console.log(animals);

animals.splice(1, 2, "ocell"); // substitueix "ca" i “peix” per "ocell"

console.log(animals);

animals = ["gat", "ca", "peix", “cranc”];

animals.splice(2, 1, "ocell"); // substitueix "peix" per "ocell"

console.log(animals);

Resultat: ["gat", "ocell", "peix"]

### 🔹 2️⃣ Buscar i comprovar elements

#### 🔍 .indexOf(element)

Retorna la posició del primer element trobat (o -1 si no existeix).

let fruites = ["poma", "pera", "plàtan"];

console.log(fruites.indexOf("pera"));   // 1

console.log(fruites.indexOf("maduixa")); // -1

#### 🔍 .includes(element)

Comprova si un element existeix dins la llista.

let fruites = ["poma", "pera"];

console.log(fruites.includes("pera"));   // true

console.log(fruites.includes("plàtan")); // false

### 🔹 3️⃣ Ordenar i invertir

#### 🔀 .sort()

Ordena els elements alfabèticament o segons una funció personalitzada.

let numeros = [10, 2, 30];

numeros.sort((a, b) => a - b); // ordre numèric

console.log(numeros);

Resultat: [2, 10, 30]

#### 🔁 .reverse()

Inverteix l’ordre dels elements.

let numeros = [1, 2, 3];

numeros.reverse();

console.log(numeros);

Resultat: [3, 2, 1]

### 🔹 4️⃣ Recórrer i transformar llistes

#### 🔄 .forEach(funció)

Executa una funció per a cada element de la llista.

let fruites = ["poma", "pera", "plàtan"];

fruites.forEach(fruita => console.log("M'agrada la", fruita));

Resultat:

M'agrada la poma

M'agrada la pera

M'agrada la plàtan

#### 🔄 .map(funció)

Crea una nova llista transformant cada element.

let nombres = [1, 2, 3];

let quadrats = nombres.map(x => x * x);

console.log(quadrats);

Resultat: [1, 4, 9]

#### 🔄 .filter(funció)

Crea una nova llista amb els elements que compleixen una condició.

let nombres = [1, 2, 3, 4, 5];

let parells = nombres.filter(n => n % 2 === 0);

console.log(parells);

Resultat: [2, 4]

#### 🔄 .reduce(funció, valorInicial)

Redueix la llista a un únic valor (ex: suma total).

let nombres = [1, 2, 3, 4, 6];

let suma = nombres.reduce((acc, n) => acc + 2*n, 0);

console.log(suma);

Resultat: 10

### 🔹 5️⃣ Crear o unir llistes

#### 🧩 .concat()

Uneix dues o més llistes.

let a = [1, 2];

let b = [3, 4];

let d = [5, 6];

let c = a.concat(b);

console.log(c);

console.log(a);

c = c.concat(d);

console.log(c);

Resultat: [1, 2, 3, 4]

[1,2]

[1, 2, 3, 4, 5, 6]

#### 🧩 .join(separador)

Crea un text (string) amb els elements de la llista separats per un caràcter.

let paraules = ["Hola", "món"];

console.log(paraules.join(" "));

Resultat: "Hola món"

#### 🧩 .slice(inici, final)

Crea una còpia parcial de la llista sense modificar l’original.

let nombres = [10, 20, 30, 40, 50, 55, 77];

console.log(nombres.slice(5, 6));

Resultat: [20, 30]

### 🔹 6️⃣ Altres útils

#### .length

Indica quants elements hi ha dins la llista.

let colors = ["vermell", "blau", "groc"];

console.log(colors.length);

Resultat: 3

#### .at(posició)

Accedeix a un element per la seva posició (accepta índexs negatius).

let nombres = [100, 200, 300];

console.log(nombres.at(-1)); // últim element

Resultat: 300

### 📘 Resum general

| Acció | Mètode | Exemple |
| --- | --- | --- |
| Afegir al final | push() | arr.push("nou") |
| Eliminar últim | pop() | arr.pop() |
| Afegir al principi | unshift() | arr.unshift("nou") |
| Eliminar primer | shift() | arr.shift() |
| Eliminar o substituir | splice() | arr.splice(1, 1) |
| Copiar part | slice() | arr.slice(0, 2) |
| Unir arrays | concat() | a.concat(b) |
| Ordenar | sort() | arr.sort() |
| Invertir | reverse() | arr.reverse() |
| Recorre tots | forEach() | arr.forEach(x => ...) |
| Crear nova llista | map() | arr.map(x => x * 2) |
| Filtrar | filter() | arr.filter(x => x > 0) |
| Reduir a un valor | reduce() | arr.reduce((a,b)=>a+b) |
| Saber si conté un element | includes() | arr.includes("x") |
| Posició d’un element | indexOf() | arr.indexOf("x") |
