# MD3 Tipus de dades. Cadenes de text

# ❓Tipus de dades podem tractar a JavaScript?

Els tipus de dades ens ajuden a conèixer millor la informació que volem tractar dins els nostres programes. Començam amb una classificació senzilla:

En JavaScript, els tipus de dades es divideixen en dues grans categories: 🧩 Tipus primitius i 📦 tipus no primitius (o de referència).

Tots ells serveixen per representar la informació dins d’un programa. Vegem-los un per un 👇

## 🧩 Tipus primitius (bàsics)

Aquests emmagatzemen un únic valor i no tenen mètodes propis modificables (són immutables).

| Tipus | Nom | Descripció | Exemple |
| --- | --- | --- | --- |
| string | Cadena de text | Text entre cometes simples, dobles o inverses | "Hola", 'Adéu', `Hola ${nom}` |
| number | Nombre | Nombres enters o decimals | 10, 3.14 |
| bigint | Nombre gran | Per nombres molt grans (afegint una n al final) | 123456789012345678901234567890n |
| boolean | Booleà | Només pot ser true o false | let actiu = true; |
| undefined | No definit | Valor per defecte d’una variable declarada sense assignar | let x; // undefined |
| null | Valor nul | Indica absència intencionada de valor | let usuari = null; |
| symbol | Símbol únic | Identificador únic i immutable, útil en objectes avançats | let id = Symbol("id"); |

## 📦 Tipus no primitius (de referència)

Aquests emmagatzemen col·leccions de valors o estructures més complexes. En comptes de guardar directament el valor, guarden una referència a la memòria on es troba.

| Tipus | Nom | Descripció | Exemple |
| --- | --- | --- | --- |
| object | Objecte | Conjunt de parelles clau : valor | { nom: "Anna", edat: 25 } |
| array | Matriu o llista | Col·lecció ordenada de valors | ["vermell", "verd", "blau"] |
| function | Funció | Bloc de codi reutilitzable | function saluda() { console.log("Hola!"); } |
| map | Mapa | Conjunt de parelles clau : valor amb claus de qualsevol tipus | let mapa = new Map(); |
| set | Conjunt | Col·lecció de valors únics | let colors = new Set(["vermell", "verd"]); |
| date | Data | Representa dates i hores | new Date() |
| regexp | Expressió regular | Patrons per buscar text | /hola/i |

### 🔤 De text

1️⃣ Cadenes de text 👉 (string)

Són conjunts de caràcters entre cometes simples (' ') o dobles (" ").També podem emprar cometes inverses (`) per crear templates literals, que permeten inserir variables fàcilment.

#### let nom = "Maria";

#### let missatge = `Hola, ${nom}!`;  // Template literal

#### console.log(missatge);

Resultat:

#### Hola, Maria!

### 🔢 Dades numèriques

2️⃣ Nombres enters 👉 (number)3️⃣ Nombres reals (o decimals) 👉 (number)

En JavaScript no hi ha distinció entre enters i reals: tots són del tipus number.

#### let enter = 25;

#### let real = 3.14;

#### console.log(enter, real);

Resultat:

#### 25 3.14

4️⃣ Nombres grans o precisos 👉 (BigInt)S’utilitzen per treballar amb nombres molt grans que superen el límit del tipus number.

#### let gran = 1234567890123456789012345678901234567890n;

#### console.log(gran);

Resultat:

### ⚙️ Dades booleanes

5️⃣ Booleans 👉 (boolean)

Només poden tenir dos valors: true (cert) o false (fals).

#### let encès = true;

#### let apagat = false;

#### console.log(encès, apagat);

Resultat:

#### true false

### 📚 Col·leccions o seqüències

6️⃣ Llistes 👉 (Array)Estructures que poden contenir diversos valors dins una mateixa variable.

#### let colors = ["vermell", "verd", "blau"];

#### console.log(colors[0]); // vermell

7️⃣ Objectes 👉 (Object) Agrupen informació en parelles clau : valor.

#### let persona = { nom: "Joan", edat: 25, ciutat: "Palma" };

#### console.log(persona.nom); // Joan

8️⃣ Mapes i 9️⃣ conjunts 👉 (Map, Set) Altres tipus d’estructures útils per emmagatzemar dades sense duplicats (Set) o amb claus personalitzades (Map).

8️⃣ Mapes 👉 Map

Un Mapa serveix per emmagatzemar dades en parelles clau–valor.

A diferència dels objectes, les claus poden ser de qualsevol tipus (no només cadenes o símbols).

#### // Crear un nou mapa

#### let alumnes = new Map();

#### // Afegim elements

#### alumnes.set("Joan", 8);

#### alumnes.set("Maria", 9.5);

#### alumnes.set("Pere", 7);

#### // Accedim a un valor a partir de la seva clau

#### console.log(alumnes.get("Maria")); // 9.5

#### // Comprovam si una clau existeix

#### console.log(alumnes.has("Pere")); // true

#### // Recorrem totes les claus i valors

#### alumnes.forEach((nota, nom) => {

#### console.log(`${nom} té un ${nota}`);

#### });

Resultat:

#### arduino

#### Copiar código

#### 9.5

#### true

#### Joan té un 8

#### Maria té un 9.5

#### Pere té un 7

9️⃣ conjunts 👉 Set

Un Conjunt és com una llista, però no permet valors duplicats.

És útil per guardar elements únics, com noms o identificadors.

#### // Crear un conjunt

#### let colors = new Set();

#### // Afegim elements

#### colors.add("vermell");

#### colors.add("verd");

#### colors.add("blau");

#### colors.add("vermell"); // Es repeteix, no s’afegirà

#### console.log(colors); // Set(3) {'vermell', 'verd', 'blau'}

#### // Comprovam si un element existeix

#### console.log(colors.has("verd")); // true

#### // Eliminam un element

#### colors.delete("blau");

#### // Recorrem el conjunt

#### colors.forEach(color => console.log(color));

Resultat:

#### javascript

#### Copiar código

#### Set(3) {'vermell', 'verd', 'blau'}

#### true

#### vermell

#### verd
