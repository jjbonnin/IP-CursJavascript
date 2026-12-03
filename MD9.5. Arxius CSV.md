# MD9.5. Arxius CSV

# MD9.5. Arxiu CSV

Un CSV (Comma-Separated Values) és un fitxer de text que conté dades en files i columnes, separades per comes (,) o punts i coma (;).

És molt utilitzat per:

Intercanviar dades entre fulls de càlcul i aplicacions web

Carregar registres en aplicacions de monitorització

Fer processaments de dades amb JavaScript

En navegador, podem llegir un CSV amb la llibreria PapaParse, que permet carregar el fitxer i convertir-lo en un array d’objectes (dataframe).

### 9.5.1. Preparar un CSV

Enunciat: Crea un fitxer alumnes.csv amb dades d’alumnes i les seves notes.

alumnes.csv

#### nom,nota

#### Anna,8

#### Pere,5

#### Maria,9

#### Joan,4

Nota: crear un csv alumnesDecimal.csv amb notes amb part decimal.

### 9.5.2. Carregar CSV amb PapaParse

Enunciat: Carrega el CSV i mostra totes les dades amb console.log.

Index.html

#### <!DOCTYPE html>

#### <html lang="en">

#### <head>

#### <meta charset="UTF-8">

#### <meta name="viewport" content="width=device-width, initial-scale=1.0">

#### <title>Parse CSV with PapaParse</title>

#### <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.3.0/papaparse.min.js"></script>

#### </head>

#### <body>

#### <input type="file" id="fileInput" accept=".csv" />

#### <pre id="output"></pre>

#### <script>

#### document.getElementById('fileInput').addEventListener('change', function(event) {

#### const file = event.target.files[0];

#### if (file) {

#### Papa.parse(file, {

#### header: true,

#### complete: function(results) {

#### document.getElementById('output').innerText = JSON.stringify(results.data, null, 2);

#### },

#### error: function(error) {

#### console.error('Error parsing CSV:', error);

#### }

#### });

#### }

#### });

#### </script>

#### </body>

#### </html>

#### const file = "./alumnes.csv";

#### if (file) {

#### Papa.parse(file, {

#### header: true,

#### complete: function(results) {

#### document.getElementById('output').innerText = JSON.stringify(results.data, null, 2);

#### },

#### error: function(error) {

#### console.error('Error parsing CSV:', error);

#### }

#### });

#### }

Sortida consola:

#### Resultat: Dades CSV carregades:

#### Resultat: [

#### { nom: 'Anna', nota: '8' },

#### { nom: 'Pere', nota: '5' },

#### { nom: 'Maria', nota: '9' },

#### { nom: 'Joan', nota: '4' }

#### ]

### 9.5.3. Filtrar dades CSV

Enunciat: Filtra els alumnes aprovats (nota >= 5) a partir de les dades carregades.

#### Papa.parse('alumnes.csv', {

#### download: true,

#### header: true,

#### complete: function(results) {

#### const aprovatsCSV = results.data.filter(a => Number(a.nota) >= 5);

#### console.log("Resultat: Alumnes aprovats del CSV:", aprovatsCSV);

#### }

#### });

Sortida consola:

#### Resultat: Alumnes aprovats del CSV: [

#### { nom: 'Anna', nota: '8' },

#### { nom: 'Pere', nota: '5' },

#### { nom: 'Maria', nota: '9' }

#### ]

### 9.5.4. Tasca pràctica completa

Enunciat integrador:

Crea un fitxer CSV amb alumnes i notes.

Carrega el CSV amb PapaParse.

Mostra totes les dades amb console.log.

Filtra els aprovats i mostra’ls a la consola.

Solució completa (main.js):

#### import Papa from 'https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js';

#### Papa.parse('alumnes.csv', {

#### download: true,

#### header: true,

#### complete: function(results) {

#### console.log("Resultat: Dades CSV carregades:");

#### console.log("Resultat:", results.data);

#### // Filtrar aprovats

#### const aprovatsCSV = results.data.filter(a => Number(a.nota) >= 5);

#### console.log("Resultat: Alumnes aprovats del CSV:", aprovatsCSV);

#### }

#### });

Sortida consola esperada:

#### Resultat: Dades CSV carregades:

#### Resultat: [

#### { nom: 'Anna', nota: '8' },

#### { nom: 'Pere', nota: '5' },

#### { nom: 'Maria', nota: '9' },

#### { nom: 'Joan', nota: '4' }

#### ]

#### Resultat: Alumnes aprovats del CSV: [

#### { nom: 'Anna', nota: '8' },

#### { nom: 'Pere', nota: '5' },

#### { nom: 'Maria', nota: '9' }

#### ]
