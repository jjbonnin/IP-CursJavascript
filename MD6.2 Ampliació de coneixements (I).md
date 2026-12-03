# MD6.2 Ampliació de coneixements (I)

# 🧩 MD6.2 Ampliació de coneixements (I)

En JavaScript, les llistes s’anomenen arrays.Es defineixen amb claudàtors [ ] i poden contenir qualsevol tipus de dada: nombres, textos, booleans o altres arrays.

### 👉 Descobrir quin tipus de dades conté una llista

// Variables

let llistaNombres = [1, 2, 3, 4, 5];

let llistaMixta = ["Blanca", "Mateu", 33, true];

// Execució

console.log(typeof llistaNombres);     // "object" → és un array

console.log(typeof llistaMixta[1]);    // "string"

console.log(typeof llistaMixta[2]);    // "number"

console.log(typeof llistaMixta[3]);    // "boolean"

// Comprovació més exacta

console.log(Array.isArray(llistaNombres)); // true

Resultat:

object

string

number

boolean

true

### 👉 Extraure valors d’una llista niada

## Exemple 1: Traiem tots els valors de la subllista.

// Variables

let abecedari = ["a", "b", ["C", "D"], "e", "f"];

// Execució

console.log(abecedari[2]);

Resultat:

["C", "D"]

Exemple 2: Traiem un únic valor d’una llista niada.

// Variables

let treballadors = ["Miquel", ["Roser", "Ana"], "Josep", "Manel"];

// Execució

console.log(treballadors[1][0]);

Resultat:

Roser

### 👉 Accedir a l’últim valor d’una llista niada

## Exemple 2: Traiem l’últim valor d’una subllista.

// Variables

let nombres = [1200, [2200, 3200, 4200], 5200, 6200];

// Execució

console.log(nombres[1][nombres[1].length - 1]); // Mètode tradicional

console.log(nombres[1].at(-1));                 // Mètode modern

Resultat:

4200

4200

### 👉 Accedir a una posició concreta dins d’una cadena de text

## Exemple 3: Traiem una lletra específica d’una paraula dins la llista.

// Variables

let arbres = ["taronjer", "perera", "pomera", ["ametller", "garrofer"]];

// Execució

console.log(arbres[1][2]);  // Extreu la lletra "r" de "perera"

Resultat:

r

### 💡 Resum general

| Concepte | JavaScript | Exemple |
| --- | --- | --- |
| Llista | Array | [1, 2, 3] |
| Llista niada | ["a", ["b", "c"]] | Accés amb doble índex |
| Tipus d’element | typeof x | typeof "hola" → "string" |
| Comprovar si és llista | Array.isArray(x) | Retorna true o false |
| Últim element | x.at(-1) | Retorna l’últim valor |
| Accés a lletra | "text"[2] | Retorna 'x' |
