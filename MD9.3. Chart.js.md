# MD9.3. Chart.js

# MD9.3. Chart.js

Chart.js és una llibreria JavaScript per crear gràfics interactius en el navegador.És útil per:

Visualitzar dades d’una manera clara

Comparar valors amb gràfics de barres, línies, pastís…

Integrar visualitzacions amb dades carregades des de CSV, APIs o arrays

Nota: Per utilitzar-la al navegador, només cal incloure el CDN i un <canvas> en l’HTML.

### 9.3.1. Preparar el canvas i importar Chart.js

index.html

#### <!DOCTYPE html>

#### <html lang="ca">

#### <head>

#### <meta charset="UTF-8">

#### <title>Pràctica Chart.js</title>

#### <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

#### </head>

#### <body>

#### <h1>Exemple Chart.js</h1>

#### <canvas id="myChart" width="400" height="200"></canvas>

#### <script src="./main.js"></script>

#### </body>

#### </html>

### 9.3.2. Crear un gràfic senzill

main.js

#### // Dades per al gràfic

#### const dades = {

#### labels: ['Anna', 'Pere', 'Maria', 'Joan'],

#### valors: [8, 5, 9, 4]

#### };

#### // Mostrar dades amb console.log

#### console.log("Resultat: Labels del gràfic:", dades.labels);

#### console.log("Resultat: Valors del gràfic:", dades.valors);

#### // Configurar el canvas

#### const ctx = document.getElementById('myChart').getContext('2d');

#### const myChart = new Chart(ctx, {

#### type: 'bar', // Tipus: barres

#### data: {

#### labels: dades.labels,

#### datasets: [{

#### label: 'Notes alumnes',

#### data: dades.valors,

#### backgroundColor: 'rgba(75, 192, 192, 0.5)'

#### }]

#### }

#### });

Sortida a la consola:

#### Resultat: Labels del gràfic: ["Anna", "Pere", "Maria", "Joan"]

#### Resultat: Valors del gràfic: [8, 5, 9, 4]

Sortida visual: gràfic de barres amb les quatre notes.

![Imatge](assets/MD9.3. Chart.js_imatge_01.png)

### Exemple de gràfic

#### index.html

#### <!DOCTYPE html>

#### <html lang="ca">

#### <head>

#### <meta charset="UTF-8">

#### <title>Prova Chart.js</title>

#### <!-- Importar Chart.js des de CDN -->

#### <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

#### </head>

#### <body>

#### <div style="width: 600px; height: 400px;">

#### <canvas id="meuGrafic"></canvas>

#### </div>

#### <script>

#### // Codi per crear el gràfic

#### const ctx = document.getElementById('meuGrafic').getContext('2d');

#### const meuGrafic = new Chart(ctx, {

#### type: 'bar', // Tipus de gràfic: bar, line, pie, etc.

#### data: {

#### labels: ['Gener', 'Febrer', 'Març'],

#### datasets: [{

#### label: 'Vendes',

#### data: [10, 20, 15],

#### backgroundColor: ['red', 'blue', 'green']

#### }]

#### }

#### });

#### </script>

#### </body>

#### </html>

### 9.3.3. Altres tipus de gràfics

Modificam el nostre html per mostrar els nous gràfics.index.html

#### <!DOCTYPE html>

#### <html lang="ca">

#### <head>

#### <meta charset="UTF-8">

#### <title>Múltiples Gràfics Chart.js</title>

#### <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

#### <style>

#### .grafic-container { width: 400px; margin: 20px; display: inline-block; vertical-align: top; }

#### </style>

#### </head>

#### <body>

#### <h1>Panell de Control d'Alumnes</h1>

#### <div class="grafic-container">

#### <h3>Gràfic de Barres</h3>

#### <canvas id="myChart"></canvas>

#### </div>

#### <div class="grafic-container">

#### <h3>Gràfic de Línies</h3>

#### <canvas id=" canvasLinies"></canvas>

#### </div>

#### <div class="grafic-container">

#### <h3>Gràfic de Pastís</h3>

#### <canvas id="canvasPastis"></canvas>

#### </div>

#### <script src="./main.js"></script>

#### <script src="./main2.js"></script>

#### <script src="./main3.js"></script>

#### </body>

#### </html>

### 📌 3.1 Gràfic de línies

main2.js

#### {

#### const dades = {

#### labels: ['Anna', 'Pere', 'Maria', 'Joan'],

#### valors: [8, 5, 9, 4]

#### };

#### console.log("Resultat: Labels del gràfic (Línies):", dades.labels);

#### console.log("Resultat: Valors del gràfic (Línies):", dades.valors);

#### const ctx = document.getElementById('canvasLinies').getContext('2d');

#### new Chart(ctx, {

#### type: 'line',

#### data: {

#### labels: dades.labels,

#### datasets: [{

#### label: 'Notes alumnes',

#### data: dades.valors,

#### borderColor: 'rgba(255, 99, 132, 0.7)',

#### fill: false

#### }]

#### }

#### });

#### }

![Imatge](assets/MD9.3. Chart.js_imatge_02.png)

### 📌 3.2 Gràfic de pastís

main3.js

#### {

#### const dades = {

#### labels: ['Anna', 'Pere', 'Maria', 'Joan'],

#### valors: [8, 5, 9, 4]

#### };

#### console.log("Resultat: Labels del gràfic (Pastís):", dades.labels);

#### console.log("Resultat: Valors del gràfic (Pastís):", dades.valors);

#### const ctx = document.getElementById('canvasPastis').getContext('2d');

#### new Chart(ctx, {

#### type: 'pie',

#### data: {

#### labels: dades.labels,

#### datasets: [{

#### data: dades.valors,

#### backgroundColor: [

#### 'rgba(255, 99, 132, 0.5)',

#### 'rgba(54, 162, 235, 0.5)',

#### 'rgba(255, 206, 86, 0.5)',

#### 'rgba(75, 192, 192, 0.5)'

#### ]

#### }]

#### }

#### });

#### }

![Imatge](assets/MD9.3. Chart.js_imatge_03.png)

Fixat bé, quins canvis hem fet a main2.js i main3.js  per que mostri els tres gràfics?

Saps perquè?

### El problema: L'abast Global

Quan tu poses <script src="main.js"> i després <script src="main2.js">, el navegador els llegeix com si fossin un sol fitxer gegant.

Si a main.js escrius const dades = ..., aquesta variable puja al "Terrat" (l'espai global). Quan el navegador arriba a main2.js i veu una altra vegada const dades = ..., es col·lapsa:

❌ Error: "dades" ja ha estat declarada.

Com que és una constant, JavaScript no et permet tornar-la a crear amb el mateix nom en el mateix espai.

### La solució: L'abast de Bloc { }

Des de l'arribada de l'estàndard ES6 (l'any 2015), si utilitzes const o let dins d'unes claus { }, crees un món a part.

Dins les claus: La variable només existeix allà dins. És com una habitació privada.

Fora de les claus: Ningú sap que la variable dades existeix.

Per això, si poses cada gràfic dins de { }, pots repetir els noms de les variables (dades, ctx, myChart) en cada fitxer sense que es "barallin".

### 3. Com queda el teu codi

main2.js

#### { // <--- Comença la "caixa" de main.js

#### const dades = [8, 5];

#### console.log(dades); // Funciona

#### } // <--- Es tanca la caixa. La variable "dades" d'aquí dins s'esborra de la memòria.

main3.js

#### { // <--- Comença una "caixa" NOVA per a main2.js

#### const dades = [9, 4]; // No hi ha conflicte! És una altra caixa.

#### console.log(dades);

#### }
