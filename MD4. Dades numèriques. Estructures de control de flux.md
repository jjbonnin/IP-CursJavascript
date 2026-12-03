# MD4. Dades numèriques. Estructures de control de flux

# ❓ Quins tipus de dades podem tractar a JavaScript?

Els tipus de dades ens ajuden a conèixer millor la informació que volem tractar dins els nostres programes. A JavaScript també hi ha diferents tipus bàsics:

### 🔤 De text

#### 1️⃣ Cadenes de text 👉 string S’utilitzen per representar text.

#### let nom = "Anna";

### 🔢 Dades numèriques

#### 2️⃣ Nombres 👉 number JavaScript no diferencia entre enters i reals (coma flotant), tots són del mateix tipus:

#### let edat = 25;        // enter

#### let preu = 12.99;     // real (coma flotant)

#### 3️⃣ BigInt 👉 bigint Per representar nombres molt grans (més grans que Number.MAX_SAFE_INTEGER):

#### let gran = 123456789012345678901234567890n;

### ⚙️ Dades booleanes

#### 4️⃣ Booleans 👉 boolean Només poden tenir dos valors: true o false.

#### let esMajorEdat = true;

### 🧩 Estructures de dades (col·leccions)

#### 5️⃣ Arrays (llistes) 👉 Array S’utilitzen per emmagatzemar diversos valors en una sola variable.

#### let colors = ["vermell", "verd", "blau"];

#### 6️⃣ Objectes (diccionaris) 👉 Object Serveixen per guardar dades en parelles clau: valor.

#### let persona = { nom: "Joan", edat: 30 };

#### 📘 En aquest mòdul aprendrem què són els nombres, com funcionen els 2️⃣enters, els 2️⃣reals (coma flotant) i els 3️⃣grans (BigInt), i algunes de les seves possibilitats.
