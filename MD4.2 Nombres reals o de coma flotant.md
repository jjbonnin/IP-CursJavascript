# MD4.2 Nombres reals o de coma flotant

# 🌊 MD4.2 Nombres reals o de coma flotant (number)

### 3️⃣ Nombres reals o de coma flotant

Són aquells que representen nombres amb decimals, és a dir, nombres que tenen una part sencera i una part decimal.El separador entre la part sencera i la part decimal ha de ser sempre un punt (.).

En les operacions amb aquest tipus de nombres, els decimals proporcionats són com a màxim 15 dígits de precisió.

Exemples de nombres reals (float): 1.2, 3.5, 6.24, -10.345, 1245.23, etc.

## 🧩 Exemple

#### let a = 3.2;

#### let b = 7;

#### console.log(a * b);

Resultat:

#### 22.400000000000002

### ❗ ATENCIÓ!

En les operacions amb nombres decimals és freqüent trobar petites errades d’arrodoniment.Encara que vegem a la pantalla el valor 3.2, aquest no es pot representar exactament en binari. Per això, en alguns càlculs podem obtenir resultats com 22.400000000000002 en lloc de 22.4.

💡 Si necessitam limitar els decimals visibles, podem utilitzar el mètode .toFixed():

#### let resultat = a * b;

#### console.log(resultat.toFixed(2)); // Mostra només 2 decimals

Sortida:

#### 22.40
