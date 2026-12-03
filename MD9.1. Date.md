# MD9.1. Date

# MD9.1. Date

L’objecte Date de JavaScript ens permet treballar amb dates i hores.Els objectes Date representen un moment concret en el temps com el nombre de mil·lisegons transcorreguts des del 1 de gener de 1970 (UTC).

Aquest objecte és molt útil per:

Mostrar la data i hora actuals

Comparar dates

Calcular diferències entre temps

Extreure parts de la data (any, mes, dia, hora…)

## 🧱 1. Crear objectes Date

### 📌 1.1 Data i hora actuals

const ara = new Date();

console.log("Data i hora actuals:", ara);

Resultat:

Data i hora actuals: Tue Jan 13 2026 10:37:22 GMT+0100 (hora estàndard CET)

### 📌 1.2 Amb data i hora concret

const dataConcreta = new Date("2025-12-24T18:30:00");

console.log("Data concreta:", dataConcreta);

Resultat:

Data concreta: Wed Dec 24 2025 18:30:00 GMT+0100 (hora estàndard CET)

👉 Nota: És millor utilitzar el format ISO (YYYY-MM-DDTHH:mm:ss) per assegurar compatibilitat.

### 📌 1.3 Amb components separats

Els mesos comencen des de 0 = gener fins a 11 = desembre:

const dataParts = new Date(2025, 11, 24, 18, 30, 0);

console.log("Data amb parts separats:", dataParts);

Resultat:

Data amb parts separats: Wed Dec 24 2025 18:30:00 GMT+0100 (hora estàndard CET)

### 📌 1.4 Amb marca de temps (mil·lisegons)

const dataMarca = new Date(0);  // 1 gener 1970, UTC

console.log("Epoch:", dataMarca);

Resultat:

Epoch: Thu Jan 01 1970 01:00:00 GMT+0100 (hora estàndard CET)

## 📊 2. Obtenir parts d’una data

### 📌 2.1 Dia, mes, any

#### let avui = new Date();

#### console.log("Dia:", avui.getDate()); // veg. comentari al peu

#### console.log("Mes:", avui.getMonth());   // 0 = gener

#### console.log("Any:", avui.getFullYear());

Resultat:

Dia: 13

Mes: 0

Any: 2026

### 📌 2.2 Hora, minuts, segons

#### let avui = new Date();

console.log("Hora:", avui.getHours());

console.log("Minuts:", avui.getMinutes());

console.log("Segons:", avui.getSeconds());

Resultat:

Hora: 10

Minuts: 37

Segons: 22

## ⏱️ 3. Mètodes estàtics útils

### 📌 3.1 Date.now()

Retorna el nombre de mil·lisegons des de 1970 fins ara.

#### const ms = Date.now();

#### console.log("Mil·lisegons des de 1970:", ms);

Resultat:

#### Mil·lisegons des de 1970: 1705169842123

### 📌 3.2 Date.parse()

Transforma una cadena de text en mil·lisegons.

#### const msParse = Date.parse("2025-12-24T18:30:00");

#### console.log("Mil·lisegons amb parse:", msParse);

Resultat:

#### Mil·lisegons amb parse: 1766481000000

## 🔄 4. Modificar una data (JavaScript)

### 📌 4.1 Canviar el dia

#### const d = new Date();

#### d.setDate(1);

#### console.log("Canviat dia:", d);

Resultat:

#### Canviat dia: Wed Jan 01 2026 10:45:30 GMT+0100 (Central European Standard Time)

Fet avui:

#### "Canviat dia:" Sun Feb 01 2026 08:16:24 GMT+0100 (hora estándar de Europa central)

👉 Només canvia el dia del mes.

### 📌 4.2 Canviar any

#### const d = new Date();

#### d.setFullYear(2030);

#### console.log("Canviat any:", d);

Resultat:

#### "Canviat any:" Sun Feb 03 2030 08:21:56 GMT+0100 (hora estándar de Europa central)

👉 La resta de la data es manté.

## 🧠 5. Comparar dates (JavaScript)

#### const d1 = new Date(2026, 0, 1);

#### const d2 = new Date(2025, 11, 31);

#### console.log(d1 > d2);

#### console.log(d1.getTime() - d2.getTime(), "ms de diferència");

Sortida:

#### true

#### 86400000 ms de diferència

👉 En JavaScript:

Les dates es poden comparar directament

getTime() retorna mil·lisegons des de 1970

## 📅 6. Formats de sortida útils (JavaScript)

#### const avui = new Date();

### 📌 Format ISO

#### console.log("ISO:", avui.toISOString());

Sortida (exemple):

#### ISO: 2026-01-13T09:45:30.123Z

👉 Ideal per APIs i bases de dades

### 📌 Format local

#### console.log("Local:", avui.toLocaleString());

Sortida (exemple):

#### Local: 13/1/2026 10:45:30
