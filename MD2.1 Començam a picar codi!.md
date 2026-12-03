# MD2.1 Començam a picar codi!

# MD2.1 Començam a picar codi!

### Crea el teu entorn de proves

/prova-js/

│

├── index.html

└── script.js

### Codi HTML

<!DOCTYPE html>

<html lang="ca">

<head>

<meta charset="UTF-8" />

<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<title>Prova de JavaScript</title>

</head>

<body>

<h1>Prova de codi JavaScript</h1>

<p id="missatge">Fes clic al botó per executar el codi.</p>

<button id="boto">Executa JS</button>

<!-- Enllaç al fitxer extern -->

<script src="script.js"></script>

</body>

</html>

### Codi [script.js](http://script.js)

#### // Espera a que toT elcontigut de l’HTML s’hagi carregat

#### document.addEventListener('DOMContentLoaded', () => {

#### // Seleccionam el botó pel seu ID

#### const boto = document.getElementById('boto');

#### const missatge = document.getElementById('missatge');

#### // Asignam la funció que s’executara al pulsar el botó

#### boto.addEventListener('click', () => {

#### missatge.textContent = '¡El archivo script.js se ha ejecutado correctamente!';

#### missatge.style.color = 'green';

#### // Aquí poses el codi que vulguis executar

#### console.log('Botón pulsado y script ejecutado.');

#### });

#### });

### ⛏ Començam a picar codi!

Per assignar un valor a una variable (emmagatzemar una dada a la memòria), ho farem emprant paraules o lletres seguides de l’operador =.En programació, aquest operador no vol dir “igual” com a matemàtiques, sinó que assigna un valor (part dreta) a la variable (part esquerra).

## T02.01. Exemple de variable

#### // Exemple de variable. Emmagatzema la ciutat d’origen d’un usuari

#### // "=" : Operador d’assignació

#### // Part esquerra: variable

#### // Part dreta: valor

#### let ciutatOrigen = "París";

### Què hem de tenir en compte a l’hora de definir variables?

En JavaScript podem emprar lletres [A–Z, a–z], nombres [0–9] i el guió baix (_) per crear variables. No podem començar mai amb un nombre ni emprar signes especials.

Usarem noms concrets i descriptius per facilitar la lectura del codi.És recomanable utilitzar lletres minúscules per a les variables (nom, valor, ciutat, numero1, sumatori, x, z, etc.).

⚠️ Atenció: JavaScript és case-sensitive, això vol dir que Eivissa, eivissa i EIVISSA són variables diferents.

### Estils d’escriptura

Hi ha dues maneres habituals d’escriure noms de variables amb diverses paraules:

snake_case: paraules separades per un guió baix Exemples: nom_complet, codi_postal, nou_valor

camelCase (la més habitual en JavaScript): La primera paraula en minúscula i cada paraula següent comença amb majúscula. Exemples: dataNaixement, ciutatOrigen, marcaCotxe

### 🟰 Assignació de valors

Emprarem el signe = per assignar el valor a la variable.És bona pràctica deixar un espai abans i després del signe:

#### let primerNumero = 3;

#### let nom = "Maria";

### 🚫 Noms no vàlids

No podem començar una variable amb un número ni usar paraules reservades del llenguatge (com for, let, if, return, etc.).

#### let alumne5 = "Pere";  // ✅ Vàlid

#### let 5a = "Classe";   // ❌ No vàlid

### 🧩 Múltiples variables en una línia

També podem definir diverses variables alhora:

#### let fruita1 = "meló", fruita2 = "síndria", fruita3 = "pinya";

#### console.log(fruita1, fruita2, fruita3);

Resultat:

meló síndria pinya

### 🔁 Mateix valor per diverses variables

Podem assignar el mateix valor a més d’una variable:

#### let meuCapital = teuCapital = seuCapital = "3500 €";

#### console.log(meuCapital);

#### console.log(teuCapital);

#### console.log(seuCapital);

Resultat:

#### 3500 €

#### 3500 €

#### 3500 €

### 🔄 Reassignar variables

El valor d’una variable es pot modificar. JavaScript llegirà el darrer valor assignat.

## T02.02. Reassignar variables

#### let guanyadorConcurs = "Pau Mestre";

#### guanyadorConcurs = "Alba Torres";

#### console.log(guanyadorConcurs);

Resultat:

#### Alba Torres

### ⛔ Paraules reservades

No es poden utilitzar com a noms de variable les paraules reservades de JavaScript (let, const, for, function, return, etc.).

#### const keywords = [

#### "break", "case", "catch", "class", "const", "continue", "debugger",

#### "default", "delete", "do", "else", "export", "extends", "finally",

#### "for", "function", "if", "import", "in", "instanceof", "let", "new",

#### "return", "super", "switch", "this", "throw", "try", "typeof", "var",

#### "void", "while", "with", "yield", "enum", "await", "implements",

#### "package", "protected", "static", "interface", "private", "public"

#### ];

#### // Mostrar totes les paraules reservades a la consola

#### console.log("Paraules reservades en JavaScript:");

#### keywords.forEach(kw => console.log(kw));

### 🔒 Constants

Si volem que un valor no canviï, utilitzarem const i majúscules:

#### const PI = 3.14159;

### Exemples pràctics

### Exemple 1. Emmagatzematge d’una variable

#### let primerValor = 5;

#### console.log(primerValor);

Resultat:

#### 5

### Exemple 2. Modificació d’una variable

#### let primerValor = 5;

#### primerValor = 100;

#### console.log(primerValor);

Resultat:

#### 100

### Exemple 3. Suma de dues variables

#### let a = 5;

#### let b = 2;

#### let sumatori = a + b;

#### console.log(sumatori);

Resultat:

#### 7

### Exemple 4. Dues variables en una línia

#### let valor1 = 135, valor2 = 409;

#### console.log(valor1);

#### console.log(valor2);

Resultat:

#### 135

#### 409

### Exemple 5. Cadenes de text

let nomComplet = "Josep Maria Grau";

console.log(nomComplet);

Resultat:

Josep Maria Grau

### Exemple 6. Mostrar diverses variables

let alumna1 = "Carla Domínguez";

let alumne2 = "Pedro Gomila";

console.log(alumna1, alumne2);

Resultat:

Carla Domínguez Pedro Gomila

### Exemple 7. Repetició de text

let menjarFavorit = "Pinya";

console.log(menjarFavorit.repeat(3));

Resultat:

PinyaPinyaPinya

### Exemple 8. Canvi de tipus de dada

let primerNombre = 27;

console.log(typeof primerNombre); // number

let canviPrimerNombre = String(primerNombre);

console.log(typeof canviPrimerNombre); // string

// Aquesta operació donarà error:

console.log(canviPrimerNombre + 3); // "273", concatenació de text

### Exemple 9. Entrada de l’usuari

En JavaScript, per demanar informació a l’usuari podem fer servir prompt():

let amic1 = "Joan";

let amic2 = "Carme";

let amic3 = "Marc";

let elMeuNom = prompt("Introdueix el teu nom:");

console.log(

"El meu nom és " + elMeuNom +

" i els noms dels meus amics són: " +

amic1 + ", " + amic2 + ", " + amic3 + "."

);

Resultat (segons l’entrada):

Introdueix el teu nom: Miriam

El meu nom és Miriam i els noms dels meus amics són: Joan, Carme, Marc.
