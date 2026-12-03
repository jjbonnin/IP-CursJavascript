# MD9.4. Dataframe

# MD9.4. Dataframe (graella de dades)

Un dataframe és una representació de dades en files i columnes, similar a una taula o un full de càlcul. És molt útil per:

Organitzar informació com llistes d’alumnes, equips o registres de sistemes

Filtrar, ordenar i calcular estadístiques

Preparar dades per visualització en gràfics

En JavaScript, podem simular un dataframe amb arrays d’objectes.

### 9.4.1. Crear un dataframe amb JavaScript

Enunciat: Crea un array d’objectes amb informació d’alumnes i les seves notes, i mostra’l a la consola.

main.js

#### // Dataframe d’alumnes

#### const alumnes = [

#### { nom: "Anna", nota: 8 },

#### { nom: "Pere", nota: 5 },

#### { nom: "Maria", nota: 9 },

#### { nom: "Joan", nota: 4 }

#### ];

#### // Mostrar tots els alumnes

#### console.log("Resultat: Tots els alumnes:");

#### alumnes.forEach(a => console.log("Resultat:", a.nom, a.nota));

Sortida consola:

#### Resultat: Tots els alumnes:

#### Resultat: Anna 8

#### Resultat: Pere 5

#### Resultat: Maria 9

#### Resultat: Joan 4

### 9.4.2. Filtrar dades

Enunciat: Filtra els alumnes amb nota >= 5 (aprovats).

#### // Dataframe d’alumnes

#### const alumnes = [

#### { nom: "Anna", nota: 8 },

#### { nom: "Pere", nota: 5 },

#### { nom: "Maria", nota: 9 },

#### { nom: "Joan", nota: 4 }

#### ];

#### // Filtrar aprovats

#### const aprovats = alumnes.filter(a => a.nota >= 5);

#### console.log("Resultat: Alumnes aprovats:", aprovats);

Sortida consola:

#### Resultat: Alumnes aprovats: [

#### { nom: 'Anna', nota: 8 },

#### { nom: 'Pere', nota: 5 },

#### { nom: 'Maria', nota: 9 }

#### ]

### 9.4.3. Ordenar dades

Enunciat: Ordena els alumnes per nota de manera descendent.

#### // Dataframe d’alumnes

#### const alumnes = [

#### { nom: "Anna", nota: 8 },

#### { nom: "Pere", nota: 5 },

#### { nom: "Maria", nota: 9 },

#### { nom: "Joan", nota: 4 }

#### ];

#### // Ordenar per nota descendent

#### const ordenats = alumnes.sort((a, b) => b.nota - a.nota);

#### console.log("Resultat: Alumnes ordenats per nota:", ordenats);

Sortida consola:

#### Resultat: Alumnes ordenats per nota: [

#### { nom: 'Maria', nota: 9 },

#### { nom: 'Anna', nota: 8 },

#### { nom: 'Pere', nota: 5 },

#### { nom: 'Joan', nota: 4 }

#### ]

### 9.4.4. Transformacions i càlculs

Enunciat: Calcula la nota mitjana i mostra-la.

#### // Dataframe d’alumnes

#### const alumnes = [

#### { nom: "Anna", nota: 8 },

#### { nom: "Pere", nota: 5 },

#### { nom: "Maria", nota: 9 },

#### { nom: "Joan", nota: 4 }

#### ];

#### // Mitjana de notes

#### const mitjana = alumnes.reduce((acc, a) => acc + a.nota, 0) / alumnes.length;

#### console.log("Resultat: Nota mitjana:", mitjana.toFixed(2));

Sortida consola:

#### Resultat: Nota mitjana: 6.50

### 9.4.5. Tasca pràctica completa

Enunciat integrador:

Crea un dataframe amb almenys 4 alumnes i les seves notes

Mostra totes les dades amb console.log

Filtra els aprovats

Ordena per nota descendent

Calcula la nota mitjana
