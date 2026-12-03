# MD8.1 Diccionaris

# MD8.1 Diccionaris (JavaScript)

8️⃣ Diccionaris

Els diccionaris en JavaScript són objectes que emmagatzemen informació en parells clau → valor.

Claus: poden ser cadenes de text o números

Valors: poden ser qualsevol tipus de dada

S’escriuen entre {} i cada parell està separat per comes ,

## Exemple 1 — Mostrar tot el diccionari

#### const primeraParticipant = {

#### nom: "Regina",

#### llinatge1: "Santorini",

#### llinatge2: "de la Cierva"

#### };

#### console.log(primeraParticipant);

Resultat:

#### { nom: "Regina", llinatge1: "Santorini", llinatge2: "de la Cierva" }

## Exemple 2 — Accedir a un valor concret

#### const primeraParticipant = {

#### nom: "Regina",

#### llinatge1: "Santorini",

#### llinatge2: "de la Cierva"

#### };

#### console.log(primeraParticipant["llinatge1"]); // Santorini

Resultat:

#### Santorini

## Exemple 3 — Mostrar tots els valors amb un bucle

#### const primeraParticipant = {

#### nom: "Regina",

#### llinatge1: "Santorini",

#### llinatge2: "de la Cierva"

#### };

#### for (let clau in primeraParticipant) {

#### console.log(primeraParticipant[clau]);

#### }

Resultat:

#### Regina

#### Santorini

#### de la Cierva

## Exemple 4 — Afegir un nou camp

#### let primeraParticipant = {

#### nom: "Regina",

#### llinatge1: "Santorini",

#### llinatge2: "de la Cierva"

#### };

#### primeraParticipant.localitat = "Cangas del Narcea";

#### console.log(primeraParticipant);

#### // Mostrar valors per separat

#### for (let clau in primeraParticipant) {

#### console.log(primeraParticipant[clau]);

#### }

Resultat:

#### { nom: "Regina", llinatge1: "Santorini", llinatge2: "de la Cierva", localitat: "Cangas del Narcea" }

#### Regina

#### Santorini

#### de la Cierva

#### Cangas del Narcea

## Exemple 5 — Eliminar un element

#### let primeraParticipant = {

#### nom: "Regina",

#### llinatge1: "Santorini",

#### llinatge2: "de la Cierva"

#### };

#### delete primeraParticipant.nom;

#### console.log(primeraParticipant);

Resultat:

#### { llinatge1: "Santorini", llinatge2: "de la Cierva", localitat: "Cangas del Narcea" }

## Exemple 6 — Modificar un element

#### let primeraParticipant = {

#### nom: "Regina",

#### llinatge1: "Santorini",

#### llinatge2: "de la Cierva"

#### };

#### primeraParticipant.localitat = "Cangas del Narcea";

#### primeraParticipant.nom = "Maria Angustias";

#### console.log(primeraParticipant);

#### for (let clau in primeraParticipant) {

#### console.log(primeraParticipant[clau]);

#### }

Resultat:

#### Maria Angustias

#### Santorini

#### de la Cierva

#### Cangas del Narcea

## Exemple 7 — Ordenar els valors per caracter

#### const dicc1 = {1: "A", 2: "B", 3: "Z", 4: "M"};

#### // Obtenir valors ordenats

#### const dicc1Ordenat = Object.values(dicc1).sort();

#### console.log(dicc1);

#### console.log(dicc1Ordenat);

Resultat:

#### {1: "A", 2: "B", 3: "Z", 4: "M"}

#### ["A", "B", "M", "Z"]

## Exemple 8 — Ordenar els valors per valor

#### const dicc1 = {p1: 1, p2: 2, p3: 100, p4: 12};

#### // Convertim a array de parells i ordenem segons el valor

#### const diccOrdenatArray = Object.entries(dicc1).sort((a, b) => a[1] - b[1]);

#### console.log(diccOrdenatArray);

#### /*

#### [

#### ['1', 1],

#### ['2', 2],

#### ['4', 12],

#### ['3', 100]

#### ]

#### */

Resultat:

#### Array [Array ["p1", 1], Array ["p2", 2], Array ["p4", 12], Array ["p3", 100]]

### 🔹 Nota sobre la funció FLETXA

## Veg. MD8.1.1 Funció Fletxa
