# MD6.4 Resum

# MD6.4 Resum

### 🤗 Resum del contingut d'aquest mòdul

## Tipus de seqüències: arrays (llistes)

Els arrays permeten emmagatzemar múltiples valors en una sola variable:

let llista = [10, 20, 30, 40];

### Mètodes de la classe Array

Els mètodes més emprats per treballar amb arrays són:

| Acció | Mètode | Exemple |
| --- | --- | --- |
| Afegir un element al final | push() | llista.push(1051) |
| Afegir diversos elements | concat() | llista = llista.concat([40, 50, 60]) |
| Inserir en una posició concreta | splice() | llista.splice(0, 0, 156) → insereix 156 al principi |
| Comptar elements | length | console.log(llista.length) |
| Cercar la posició d’un valor | indexOf() | console.log(llista.indexOf("Manel")) |
| Extreure i eliminar (segons posició) | pop() (últim) o splice() | llista.pop() o llista.splice(2,1) |
| Eliminar un valor concret | filter() | llista = llista.filter(x => x !== "Marratxi") |
| Ordenar | sort() | llista.sort() |
| Invertir ordre | reverse() | llista.reverse() |

### Estructures de control iteratives (bucles)

for...of for (let element of llista) {

console.log(element);

}

while let i = 0;

while (i < llista.length) {

console.log(llista[i]);

i++;

}
