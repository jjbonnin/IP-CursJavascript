# MD8.2 Ampliació de coneixements

# MD8.2 Ampliació de coneixements

## ➕ Ampliació de coneixements

Després de veure com es pot construir un diccionari d'una complexitat considerable com la dels exemples anteriors, aprendrem com podem imprimir en pantalla els resultats perquè siguin fàcilment llegibles per part de l'usuari.

#### const alumnes = {

#### alumne1: {

#### nom: "Regina",

#### llinatge1: "Santorini",

#### llinatge2: "de la Cierva",

#### data: "2006-04-12"

#### },

#### alumne2: {

#### nom: "Joan",

#### llinatge1: "Riera",

#### llinatge2: "Pons",

#### data: "2005-11-23"

#### },

#### alumne3: {

#### nom: "Maria",

#### llinatge1: "Garcia",

#### llinatge2: "Mulet",

#### data: "2006-02-07"

#### }

#### };

#### console.log("Nom i registre:");

#### // Mostrar: alumneX → Nom

#### for (const clau in alumnes) {

#### console.log(`${clau}: ${alumnes[clau].nom}`);

#### }

Resultat:

#### Nom i registre:

#### alumne1: Regina

#### alumne2: Joan

#### alumne3: Maria
