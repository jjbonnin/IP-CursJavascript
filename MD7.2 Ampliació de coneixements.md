# MD7.2 Ampliació de coneixements

# MD7.2 Ampliació de coneixements

## ➕ Ampliació de coneixements

Per unir elements dins de cadenes de text, podem utilitzar comes, l’operador + o template literals (equivalent a f-strings).

### 🔹 Exemple 1 — Combinació amb + o comes

#### // Variables

#### const alumne1 = Object.freeze({0: "Beatriu"});

#### const alumne2 = Object.freeze({0: "Sarai"});

#### // Execució amb comes (console.log separa amb espais automàticament)

#### console.log("Les meves millors amigues a classe són", alumne1[0], "i", alumne2[0]);

#### // Execució amb concatenació (+)

#### console.log("Les meves millors amigues a classe són " + alumne1[0] + " i " + alumne2[0] + ".");

Resultat:

#### Les meves millors amigues a classe són BeatriuiSarai

#### Les meves millors amigues a classe són Beatriu i Sarai.

🔹 Nota: l’operador + només funciona amb cadenes de text. Si volem afegir un nombre, l’hem de convertir a string amb String(valor).

## 🔹 Exemple 2 — Combinar text i nombres

#### // Variables

#### const nom = Object.freeze({0: "Clara"});

#### const edat = Object.freeze({0: 25});

#### // Execució amb comes

#### console.log("Hola, el meu nom és", nom[0], "i tinc", edat[0], "anys.");

#### // Execució amb concatenació (+)

#### console.log("Hola, el meu nom és " + nom[0] + " i tinc " + String(edat[0]) + " anys.");

Resultat:

#### Hola, el meu nom és Clarai tinc25 anys.

#### Hola, el meu nom és Clara i tinc 25 anys.

## 🔹 Exemple 3 — Template literals

#### // Variables

#### const alumne3 = Object.freeze({0: "Beatriu"});

#### const alumne4 = Object.freeze({0: "Sarai"});

#### // Execució amb template literals

#### console.log(`Les meves millors amigues a classe són ${alumne3[0]} i ${alumne4[0]}.`);

Resultat:

#### Les meves millors amigues a classe són Beatriu i Sarai.

🔹 Avantatge: podem fer operacions directament dins de ${…}.

### 🔹 Exemple 4 — Operacions dins de template literals

#### // Variables

#### const enter1 = Object.freeze({0: 100});

#### const enter2 = Object.freeze({0: 15});

#### // Execució amb template literals

#### console.log(`El resultat del producte entre ${enter1[0]} i ${enter2[0]} és ${enter1[0] * enter2[0]}.`);

Resultat:

#### El resultat del producte entre 100 i 15 és 1500.
