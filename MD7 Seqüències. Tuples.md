# MD7 Seqüències. Tuples

# MD7 Seqüències. Tuples

## ❓ Quins tipus de dades podem tractar a JavaScript?

Els tipus de dades ens ajuden a conèixer millor la informació amb què treballam dins els nostres programes. Aquí tens una classificació senzilla:

### 🔠 De text

1️⃣ Cadenes de text 👉 (string) Representen textos:

#### let nom = "Joan";

### 🔢 Dades numèriques

2️⃣ Nombres 👉 (number) Inclou tant enters com decimals:

#### let edat = 16;

#### let preu = 12.50;

3️⃣ BigInt 👉 (bigint) Per números molt grossos:

#### let gran = 129384712398471239847123n;

### 🔁 Dades Booleanes

4️⃣ Booleans 👉 (boolean)

#### let activat = true;

### 📦 Seqüències i estructures

5️⃣ Arrays (llistes) 👉 (Array) Un conjunt ordenat i modificable d’elements:

let llista = [10, 20, 30];

6️⃣ Objectes 👉 (object) Conjunt de propietats clau → valor:

#### let alumne = { nom: "Maria", edat: 14 };

### 7️⃣ Tuples (versió JavaScript)

JavaScript no té un tipus "tuple" incorporat com a estructura estricta i immutable. Però sí podem obtenir el mateix comportament amb diverses alternatives.

## 🟦 Opció 1: Arrays emprats com a tuples

Una “tuple” és un conjunt d’elements ordenats amb significat propi. En JavaScript, la manera més comuna de simular-les és amb un array on cada posició té un significat fix.

### Exemple:

#### const coordenada = [42.5, 2.1];

#### // [latitud, longitud]

### Accés:

#### let lat = coordenada[0];

#### let long = coordenada[1];

## 🟩 Opció 2: Objectes amb camps fixos (alternativa recomanada)

Més llegible i menys confús que les posicions numèriques.

### Exemple:

#### const coordenada = {

#### latitud: 42.5,

#### longitud: 2.1

#### };

### Accés:

#### console.log(coordenada.latitud);

## 🟨 Opció 3: Arrays protegits amb Object.freeze()

Per simular tuples “immutables”:

const persona = Object.freeze(["Pau", 15]);

// No es pot modificar

Si intentes canviar-ho:

persona[0] = "Marc"; // No fa res

# 📘 Resum del MD7

En aquest mòdul has après que:

✔️ JavaScript no té tuples natives, però…✔️ Es poden simular amb arrays, objectes, o arrays congelats.✔️ Les tuples són útils quan els elements tenen un significat fix i ordre determinat.
