# MD6.1 Llistes

# MD6.1 Llistes

### 6️⃣ Llistes (Arrays)

# Les llistes a JavaScript (anomenades arrays) representen un conjunt ordenat de valors que s’emmagatzemen en memòria com un únic objecte per poder ser processats posteriorment.

# Els elements d’una llista van entre claudàtors [ ] i se separen amb comes.

# ❗Una de les característiques més importants dels arrays és que el seu contingut pot ser modificat després d’haver estat creat, és a dir, no són immutables.

## 🔹 Exemples de llistes:

let llista1 = [1, 2, 3, 4];

let llista2 = ["Joan", "Marc", "Robert"];

let llista3 = [“192.168.0.10”, "Mordor", [“8.8.8.8”, “8.8.4.4”]];

## 🔹 Exemple 1: extreure un element concret

# Recorda que els índexs comencen en 0, és a dir:

#### el primer element és [0],

#### el segon és [1],

#### el tercer és [2], etc.

let algunsNombresNaturals = [101, 102, 103, 104, 105];

console.log(algunsNombresNaturals[2]);

# Resultat:

103

### 💡 Observa:

#### Els elements es poden llegir indicant-ne la posició entre claudàtors.

#### Si intentes accedir a una posició que no existeix, JavaScript retornarà undefined.

console.log(algunsNombresNaturals[10]); // undefined

console.log(algunsNombresNaturals[-1]); // undefined
