# MD3.2. Ampliació de coneixements

# 🧩 Ampliació de coneixements

👉 En JavaScript, també tenim moltes funcions i mètodes integrats que ens permeten treballar amb cadenes de text d’una manera senzilla. No cal instal·lar res addicional, ja que formen part del llenguatge base.

### 🧮 .length

Per saber la longitud d’una cadena, podem fer servir la propietat .length:

#### console.log("Hi havia una vegada, en una ciutat llunyana...".length);

Resultat:

#### 46

## 🟡 Atenció: Els espais també compten com a caràcters!

### ✂️ .split()

👉 Serveix per dividir una cadena a partir d’un caràcter concret (per exemple, una coma ,):

#### console.log("sumes,restes,multiplicacions,divisions".split(','));

Resultat:

#### ["sumes", "restes", "multiplicacions", "divisions"]

### 🔁 .replace(a, b)

👉 Substitueix un fragment del text per un altre:

#### console.log("Manuel".replace("uel", "olo"));

Resultat:

#### Manolo

## ⚠️ En JavaScript, .replace() només canvia la primera coincidència per defecte.

Si vols substituir totes, pots usar una expressió regular amb la bandera g (global):

#### console.log("hola hola".replace(/hola/g, "adeu"));

Resultat:

#### adeu adeu

### 🔠 .toLowerCase() i .toUpperCase()

👉 Converteix tot el text a minúscules o majúscules:

#### console.log("RAMON LLULL".toLowerCase());

#### console.log("ramon llull".toUpperCase());

Resultat:

#### ramon llull

#### RAMON LLULL

### 🔍 .indexOf()

👉 Cerca la posició on es troba una paraula dins el text:

#### console.log("En quina posició d'aquest text es troba la paraula final".indexOf("final"));

Resultat:

#### 51

💡 Recorda que es compten tots els caràcters (inclosos els espais) i que la numeració comença per 0.

### ✂️ Subcadena: .slice(inici, fi)

👉 Per extreure una part del text (una subcadena):

#### console.log("M'agrada aprendre Javascript".slice(18, 28));

Resultat:

#### Javascript

En JavaScript, .slice(inici, fi) retorna els caràcters des de la posició inici fins a fi - 1.

### 🔁 Comptar repeticions amb .split()

Python té .count(), però en JavaScript podem aconseguir el mateix d’aquesta manera:

#### const text = `A la classe, atendre a les explicacions és fonamental per a aprenendre. Per això, la mestra demana atenció en començar la lliçó. Durant la lectura, és important que els alumnes prestin atenció a les paraules difícils per entendre millor el contingut. Al final de la classe, es dedica un temps a revisar quina atenció ha prestat cada alumne a la lliçó impartida per assegurar que tots han entès els conceptes. Mantenir l'atenció és clau perquè els estudiants comprenguin i retinguin la informació, i per això la mestra valora molt l'atenció activa de tots els seus alumnes.`;

#### const repeticio = "atenció";

#### // Comptem quantes vegades apareix la paraula "atenció"

#### const comptador = text.split(repeticio).length - 1;

#### console.log(comptador);

Resultat:

#### 5
