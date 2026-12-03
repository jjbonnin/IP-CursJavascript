# MD2.2 Ampliació de coneixements

# MD2.2 Ampliació de coneixements

### ➕ Ampliació de coneixements

Com hauràs observat, quan emmagatzemam diverses cadenes de text i les volem mostrar alhora per pantalla, es pot generar una oració amb faltes d’ortografia que no hauríem de passar per alt. Vegem l’exemple següent:

#### let alumna1 = "Carla Domínguez";

#### let alumne2 = "Pedro Gomila";

#### console.log(alumna1, alumne2);

Resultat:

#### Carla Domínguez Pedro Gomila

Vegem ara una sèrie de seqüències (anomenades d’escapament) que et permetran generar textos perfectament escrits.

### 👉 Salt de línia

Si volem botar una línia en un text, usarem \n dins la cadena.

#### console.log("Hola:\n\nEm dic Joan i això sortirà com si fos una capçalera d'una carta formal, és a dir, en dues línies separades.");

Resultat:

#### Hola:

#### Em dic Joan i això sortirà com si fos una capçalera d'una carta formal, és a dir, en dues línies separades.

### 👉 Separadors

En JavaScript, console.log() separa per espai els elements que indiquem amb comes. Si volem personalitzar-ho, podem usar el mètode join() sobre un array.

#### console.log(["platja", "mar", "peixos", "pop"].join(","));

Resultat:

#### platja,mar,peixos,pop

Si volem deixar un espai després de la coma:

#### console.log(["platja", "mar", "peixos", "pop"].join(", "));

Resultat:

#### platja, mar, peixos, pop

### 👉 Finalitzar

console.log() sempre fa un salt de línia automàtic. Si volem acabar la frase amb un signe específic (com un punt), simplement ho afegim dins la cadena:

#### consolo.log("Estic practicant a escriure text en JavaScript.");

Resultat:

#### Estic practicant a escriure text en JavaScript.

### 👉 Caràcters especials

Es pot donar el cas que necessitem escriure cometes dobles " ", una barra invertida \ o altres símbols especials dins una cadena. Com que aquests tenen funcions pròpies dins del llenguatge, hem d’utilitzar també la barra invertida (\) per escapar-los.

Exemple 1. Escriure cometes dobles dins una cadena:

#### console.log("Vull escriure cometes \"\"");

Resultat:

#### Vull escriure cometes ""

### Exemple 2. Escriure una barra inclinada:

#### console.log("Vull escriure una barra inclinada \\");

Resultat:

#### Vull escriure una barra inclinada \
