# MD7.1 Tuples

# 🟦 MD7.1 — Tuples amb OBJECTES

En JavaScript no existeixen les tuples com a tipus propi, però podem simular-les perfectament utilitzant OBJECTES IMMUTABLES.

Aquest sistema ens permet:

Guardar un conjunt de valors.

Mantenir l’ordre lògic.

Evitar qualsevol modificació posterior (com passa amb les tuples reals).

Per aconseguir-ho, utilitzarem Object.freeze(), que bloqueja qualsevol canvi.

## 🔵 Exercici1: Crear un objecte modificable

Aquest seria l’equivalent d’una llista que sí es pot modificar:

#### let fruita = {

#### 0: "meló",

#### 1: "síndria",

#### 2: "albercoc",

#### length: 3

#### };

#### // Modificam

#### fruita[1] = "préssec";

#### fruita[3] = "papaia";

#### fruita.length = 4;

#### console.log(fruita);

Resultat:

{0: "meló", 1: "préssec", 2: "albercoc", 3: "papaia", length: 4}

## 🔵 2) Crear una tupla utilitzant OBJECTES IMMUTABLES

Per simular una tupla, congelam l’objecte:

#### const tupla1 = Object.freeze({

#### 0: "Ana",

#### 1: "Raquel",

#### 2: "Pau",

#### length: 3

#### });

#### // Intent d’afegir

#### tupla1[3] = "Berta";  // ❌ Ignorat

#### // Intent de modificar

#### tupla1[0] = "Berta";  // ❌ Ignorat

#### console.log(tupla1);

Resultat:

#### {0: "Ana", 1: "Raquel", 2: "Pau", length: 3}

# ⚠️ Tuples d’un sol element

Simplement fem:

#### const ciutat = Object.freeze({

#### 0: "Madrid",

#### length: 1

#### });

# 🟦 3) Exemples de tuples definides amb objectes

#### const ossos = Object.freeze({

#### 0: "cúbit",

#### 1: "radi",

#### 2: "húmer",

#### length: 3

#### });

#### const nombres = Object.freeze({

#### 0: -1,

#### 1: -2,

#### 2: -3,

#### length: 3

#### });

### 🟦 4) Funcions útils per treballar amb tuples-objecte

## 🔹 length

Igual que en arrays, indica la mida.

#### const marCantabric = Object.freeze({

#### 0: "Astúries",

#### 1: "Cantàbria",

#### 2: "Biscaia",

#### length: 3

#### });

#### console.log(marCantabric.length);

Resultat:

#### 3

## 🔹 Comptar aparicions (equivalent a count())

#### const tupla1 = Object.freeze({

#### 0: 1, 1: 2, 2: 3, 3: 4, 4: 5,

#### 5: 6, 6: 5, 7: 7, 8: 8, 9: 9,

#### length: 10

#### });

#### let comptar = 0;

#### for (let i = 0; i < tupla1.length; i++) {

#### if (tupla1[i] === 5) comptar++;

#### }

#### console.log(comptar);

Resultat:

#### 2

### 🔹 indexOf manual (equivalent a index())

#### const tuplaAliments = Object.freeze({

#### 0: "Pernil",

#### 1: "Formatge",

#### 2: "Mantega",

#### length: 3

#### });

#### let index = -1;

#### for (let i = 0; i < tuplaAliments.length; i++) {

#### if (tuplaAliments[i] === "Mantega") {

#### index = i;

#### break;

#### }

#### }

#### console.log(index);

Resultat:

2
