# MD5.2 Ampliació de coneixements

# MD5.2 Ampliació de coneixements

## ➕ Ampliació de coneixements

Per poder continuar treballant amb dades en JavaScript és essencial entendre, a nivell bàsic, quins operadors lògics i de comparació existeixen en aquest llenguatge.

### 👉 Operador de comparació: IGUAL (==)

La doble igualtat s’empra per saber si un valor és igual a un altre.La resposta retornada per JavaScript serà true (vertader) o false (fals).

### Exemple 1 – comparem dos nombres

#### // Variables

#### let n1 = 10;

#### let n2 = 10;

#### // Execució

#### console.log(n1 == n2);

Resultat:

#### true

### Exemple 2 – seguim comparant dos nombres

#### // Variables

#### let n1 = 5000;

#### let n2 = 5002;

#### let comparacio = (n1 == n2);

#### // Execució

#### console.log(comparacio);

Resultat:

#### false

### Exemple 3 – comparem dues cadenes de text

#### // Variables

#### let paraula1 = "Alfonso";

#### let paraula2 = "alfonso";

#### // Execució

#### console.log(paraula1 == paraula2);

Resultat:

#### false

### Exemple 4 – comparem sense distingir majúscules / minúscules

#### // Variables

#### let paraula1 = "Alfonso";

#### let paraula2 = "alfonso";

#### // Execució

#### console.log(paraula1.toLowerCase() == paraula2.toLowerCase());

Resultat:

#### true

### 👉 Operadors de comparació: MAJOR QUE (>), MENOR QUE (<)

Serveixen per saber si un valor és més gran o més petit que un altre.

### Exemple 5 – verifiquem quin nombre és major

#### // Variables

#### let n1 = 1/8;

#### let n2 = 1/4;

#### // Execució

#### console.log(n1 > n2);

Resultat:

#### false

### Exemple 6 – verifiquem quin nombre és menor

#### // Variables

#### let n1 = 17;

#### let n2 = 27;

#### // Execució

#### console.log(n1 < n2);

Resultat:

#### true

### 👉 Operadors de comparació: MAJOR O IGUAL (>=), MENOR O IGUAL (<=)

Comproven si un valor és més gran o igual / més petit o igual que un altre.

### Exemple 7

#### // Variables

#### let n1 = 50;

#### let n2 = 50;

#### // Execució

#### console.log(n1 >= n2);

Resultat:

#### true

### Exemple 8

#### // Variables

#### let n1 = 1037;

#### let n2 = 1115;

#### // Execució

#### console.log(n1 <= n2);

Resultat:

#### true

### 👉 Operador lògic: I (&&)

Retorna true quan totes les condicions comparades són vertaderes.

### Exemple 9 – amb nombres

#### // Variables

#### let n1 = 10;

#### let n2 = 20;

#### let n3 = 30;

#### // Execució

#### console.log(n1 <= n2 && n2 <= n3);

Resultat:

#### true

### Exemple 10 – amb valors booleans

#### // Variables

#### let joan_futbolista = true;

#### let joan_estudiant = true;

#### let joan_pare = true;

#### // Execució

#### console.log(joan_futbolista && joan_estudiant && joan_pare);

Resultat:

#### true

### 👉 Operador lògic: O (||)

Retorna true si almenys una de les condicions és vertadera.

### Exemple 11 – amb nombres

#### // Variables

#### let n1 = 22;

#### let n2 = 20;

#### // Execució

#### console.log(n1 < n2 || n1 == n2);

Resultat:

#### false

### Exemple 12 – amb valors booleans

#### // Variables

#### let joan_futbolista = true;

#### let joan_estudiant = false;

#### let joan_pare = true;

#### // Execució

#### console.log(joan_futbolista || joan_estudiant || joan_pare);

Resultat:

#### true

### 👉 Operador lògic: NO (!)

Inverteix el valor booleà d’una variable. Si és true, passa a false i viceversa.

### Exemple 13

#### // Variables

#### let n1 = 100;

#### let n2 = 104;

#### // Execució

#### console.log(!(n1 < n2));

Resultat:

#### false

### Exemple 14

#### // Variables

#### let pere_carpinter = true;

#### // Execució

#### console.log(!pere_carpinter);

Resultat:

#### false

## 💡 Resum

| Operador | Significat | Exemple | Resultat |
| --- | --- | --- | --- |
| == | Igual | 5 == 5 | true |
| > | Major que | 7 > 10 | false |
| < | Menor que | 7 < 10 | true |
| >= | Major o igual | 4 >= 4 | true |
| <= | Menor o igual | 8 <= 7 | false |
| && | I lògic | true && false | false |
| \|\| | O lògic | true \|\| false | true |
| ! | Negació | !true | false |
