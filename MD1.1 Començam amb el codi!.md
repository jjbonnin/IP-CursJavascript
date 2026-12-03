# MD1.1 Començam amb el codi!

# MD1.1 Començam amb el codi!

Començam amb una cosa simple com és emprar la funció precarregada print() que ens retornarà en pantalla el que hem escrit dins els parèntesis i entre cometes (les cadenes de text o també anomenades strings deuen anar entre cometes). Recorda que per executar el comandament s'ha de pitjar el botó play o run a la part superior de la consola.

Espai de treball:

[https://www.w3schools.com/js/tryit.asp?filename=tryjs_syntax_numbers](https://www.w3schools.com/js/tryit.asp?filename=tryjs_syntax_numbers)

Exemple: index01.html

#### console.log("Hello world")

Resultat:

#### Hello world

### ➕ Ampliació de coneixements

A JavaScript, cadascuna de les funcions ha d'anar en una línia diferent, pel què NO és gens recomanable niar-les en la mateixa línia (la qual cosa podem conseguir amb el símbol ";").

Exemple:  index02.html

#### console.log("Avui és divendres"); console.log("i ha sortit el sol.")

Resultat:

#### Avui és divendres

#### i ha sortit el sol.

Com podeu observar, encara que hem ajuntat dues funcions en una mateixa línia (opció poc recomanable, perquè dificulta la lectura del codi en cas d'haver-lo d'analitzar, reutilitzar, depurar, etc.), el resultat ho divideix en dues parts.

## Solució

Si es donés el cas (poc probable) que necessitàssim emprar diverses línies per la mateixa instrucció, podem forçar el salt de línia amb el símbol barra invertida "\".

Exemple:

#### console.log(`Això seria organitzar funcions \

#### en diferents línies usant la barra invertida, \

#### veus què bé?`)

Resultat:

#### Això seria organitzar funcions en diferents línies usant la barra invertida, veus què bé?

❗️ Al fil de tot el que s'ha explicat en aquest apartat, destacarem que en algunes guies d'estil es recomana no excedir dels 79 caracters per línia a JavaScript.

### 💡 Bé... i si vull explicar el meu codi?

És summament recomanable (sense passar-se, està clar 😄) efectuar anotacions i explicacions al nostre propi codi per facilitar la lectura i enteniment a les persones que intenten emprar-lo en un futur.

Amb el símbol coixinet "//" anirem comentant les línies en el idle de JavaScript igualment que es fa en altres llenguatges de programació. Aquest símbol fa possible que puguem redactar anotacions, explicacions, aclariments..., o simplement que invalidem una o diverses línies de codi de forma temporal si estem fent proves. Tot el que segueixi a aquest símbol, l'editor l'ometrà i no el tindrà en compte.

Si el comentari és excessivament llarg (ocupa diverses línies) podem emprar el coixinet al començament de cada línia de codi.

Exemple:

#### // Això seria un comentari de text moooooolt llarg, és a dir,

#### // que ocupa un parell de línies,

#### // ja que el que hem d'explicar és sumament important i

#### // facilita la comprensió del nostre codi a futurs usuaris.

#### /* Això seria un comentari de text moooooolt llarg, és a dir,

#### que ocupa un parell de línies,

#### ja que el que hem d'explicar és sumament important i

#### facilita la comprensió del nostre codi a futurs usuaris. */

### 👍️ Bones pràctiques

Per defecte els navegadors manegen UTF-8 Unicode.

Trobam als fitxers .html la següent “directiva”:

#### <meta charset="UTF-8">

Sí és un fitxer extern .js, ens hem d’assegurar que sigui del tipus UTF-8:

#### Content-Type: application/javascript; charset=utf-8

#### console.log("Funcionarà perfectament amb accents, ç... El que vulguem.")
