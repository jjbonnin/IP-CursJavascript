# MD6.3.1. Funció Fletxa

# MD6.3.1. Funció Fletxa

Una expressió de funció fletxa és una alternativa compacta a una de expresión de funció tradicional, però és limitada i no es pot utilitzar en totes les situacions.

### Prova-ho

Observa, pas a pas, la descomposició d’una “funció tradicional” fins a la “funció fletxa” més simple: Nota: Cada pas al llarg del camí és una “funció fletxa” vàlida.

#### // Funció tradicional

#### function (a){

#### return a + 100;

#### }

#### // Desglossament de la funció fletxa

#### // 1. Elimina la paraula "function" i col·loca la fletxa entre l'argument i la clau d'obertura.

#### (a) => {

#### return a + 100;

#### }

#### // 2. Treu les claus del cos i la paraula "return" — el return és implícit.

#### (a) => a + 100;

#### // 3. Suprimeix els parèntesis dels arguments

#### a => a + 100;

### Funció amb cap argument

#### // Funció tradicional (sense arguments)

#### let a = 4;

#### let b = 2;

#### function (){

#### return a + b + 100;

#### }

#### // Funció tradicional (sense arguments)

#### let a = 4;

#### let b = 2;

#### () => a + b + 100;

### Funció amb un argument

#### // Funció tradicional (un arguments)

#### function (a){

#### return a + 100;

#### }

#### // Función flecha

#### a => a + 100;

### Funció amb dos arguments

#### // Funció tradicional (dos arguments)

#### function (a, b){

#### return a - b;

#### }

#### // Funció fletxa (dos arguments)

#### (a, b) => a - b

#### console.log([1, 3, 120 , 2].sort());

#### // [1, 120, 2, 3] ordenat per caracter

#### console.log([1, 3, 120, 2].sort((a, b) => a - b));

#### // [1, 2, 3, 120] creixent

#### console.log([1, 3, 120, 2].sort((a, b) => b - a));

#### // [120, 3, 2, 1] decreixent

Resultat:

#### Array [1, 120, 2, 3]

#### Array [1, 2, 3, 120]

#### Array [120, 3, 2, 1]
