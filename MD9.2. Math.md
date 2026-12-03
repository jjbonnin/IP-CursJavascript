# MD9.2. Math

# ºMD9.2. Math

L’objecte Math de JavaScript proporciona propietats i mètodes per fer operacions matemàtiques bàsiques i avançades. És útil per:

Arrodonir nombres

Generar nombres aleatoris

Càlculs estadístics i geomètrics

Operacions matemàtiques comunes (potències, radicació, trigonometria…)

## 1. Constants i propietats de Math

### 1.1 PI i E

#### console.log("Resultat: PI:", Math.PI);

#### console.log("Resultat: E:", Math.E);

Sortida:

#### Resultat: PI: 3.141592653589793

#### Resultat: E: 2.718281828459045

### 1.2 Altres constants útils

#### console.log("Resultat: Math.LN2:", Math.LN2);   // logaritme natural de 2

#### console.log("Resultat: Math.SQRT2:", Math.SQRT2); // arrel quadrada de 2

Sortida:

#### Resultat: Math.LN2: 0.6931471805599453

#### Resultat: Math.SQRT2: 1.4142135623730951

## 2. Arrodoniments

### 2.1 Arrodonir al nombre més proper

#### const num = 7.8;

#### console.log("Resultat: Math.round(7.8):", Math.round(num));

#### console.log("Resultat: Math.round(num):", Math.round(num));

Sortida:

#### Resultat: Math.round(7.8): 8

#### Resultat: Math.round(num): 8

### 2.2 Arrodonir cap amunt (ceil)

#### console.log("Resultat: Math.ceil(7.2):", Math.ceil(7.2));

Sortida:

#### Resultat: Math.ceil(7.2): 8

### 2.3 Arrodonir cap avall (floor)

#### console.log("Resultat: Math.floor(7.8):", Math.floor(7.8));

Sortida:

#### Resultat: Math.floor(7.8): 72.4 Arrodonir amb truncament (eliminar decimals)

#### const num = 78/10;

#### console.log("Resultat: Math.trunc(7.8):", Math.trunc(7.8));

#### console.log("Resultat: Math.trunc(-7.8):", Math.trunc(-7.8));

Sortida:

#### Resultat: Math.trunc(7.8): 7

#### Resultat: Math.trunc(-7.8): -7

### 2.5 Arrodonir amb truncament (amb un nombre de decimals)

#### let num = 10.567;

#### num = num % 1;

#### console.log(num);

#### // Truncar a 2 decimales:

#### let acursarDecimal = +num.toFixed(2);

#### console.log(acursarDecimal);

Sortida:

#### 0.5670000000000002

#### 0.57

## 3. Generar nombres aleatoris

### 3.1 Nombre aleatori entre 0 i 1

#### console.log("Resultat: Math.random():", Math.random());

Sortida (exemple):

#### Resultat: Math.random(): 0.32465

### 3.2 Nombre aleatori entre 1 i 100

#### const aleatori = Math.floor(Math.random() * 100 + 1);

#### console.log("Resultat: Aleatori entre 1 i 100:", aleatori);

Sortida (exemple):

#### Resultat: Aleatori entre 1 i 100: 42

## 4. Operacions comunes

### 4.1 Potència

#### console.log("Resultat: 2^3:", Math.pow(2,3));

Sortida:

#### Resultat: 2^3: 8

### 4.2 Arrel quadrada

#### console.log("Resultat: sqrt(16):", Math.sqrt(16));

Sortida:

#### Resultat: sqrt(16): 4

### 4.3 Mínim i màxim d’una llista

#### console.log("Resultat: Math.min(4,7,1):", Math.min(4,7,1));

#### console.log("Resultat: Math.max(4,7,1):", Math.max(4,7,1));

Sortida:

#### Resultat: Math.min(4,7,1): 1

#### Resultat: Math.max(4,7,1): 7

### 4.4 Valor absolut

#### console.log("Resultat: Math.abs(-10):", Math.abs(-10));

Sortida:

#### Resultat: Math.abs(-10): 10

## 5. Funcions trigonomètriques

### 5.1 Sinus, cosinus i tangent (angles en radians)

#### console.log("Resultat: Math.sin(Math.PI/2):", Math.sin(Math.PI/2));

#### console.log("Resultat: Math.cos(Math.PI):", Math.cos(Math.PI));

#### console.log("Resultat: Math.tan(Math.PI/4):", Math.tan(Math.PI/4));

Sortida:

#### Resultat: Math.sin(Math.PI/2): 1

#### Resultat: Math.cos(Math.PI): -1

#### Resultat: Math.tan(Math.PI/4): 0.9999999999999999
