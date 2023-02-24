# Funciones

Lista de funciones:

|   Nombre    | Descripción corta |
| :---------: | ----------------- |
| [`compare`](https://github.com/Corotyest/lua-extensions-es/wiki/string#stringcomparestring-pattern--init--level) | Compara el argumento principal que es una `string` con el segundo que es `table`, `number` o `string`.                |
| [`extract`](https://github.com/Corotyest/lua-extensions-es/wiki/string#stringextractstring-extract--sign--trim) | Extrae del argumento principal una serie de `string`'s, estás después de un símbolo característico.                   |
| [`random`](https://github.com/Corotyest/lua-extensions-es/wiki/string#stringrandomlen--mn--mx)  | Genera una `string` nueva que es aleatoria, de cierto tamaño que se especifica en el primer argumento.                |
| [`split`](https://github.com/Corotyest/lua-extensions-es/wiki/string#stringsplitstring--can-)   | Desmenuza una `string` con los *variados* argumentos que se proporcionen, los remueve y regresa una `table`.          |
| [`trim`](https://github.com/Corotyest/lua-extensions-es/wiki/string#stringtrimstring)    | Recorta los espacios que la `string` contenga. |


---

## `string.compare(self, pattern [, init [, level)`

### Argumentos:

<details><summary>Detalles</summary>

#### `self`: un string cualesquiera.
#### `pattern`: un valor de tipo: `table`, `number` o `string`.
#### `init`?: un número cualesquiera.
#### `level`?: un valor de tipo: `number` o `string`.

</details>

---

### Descripción

<details><summary>Detalles</summary>

Compara el primer argumento `self` que es un *string*, con el segundo argumento `pattern` debe ser de tipo `table`, `number` o `string`. <br>
Sí se dió el argumento tercero `init` éste se utilizará a partir del nivel `2` y es igual a `"find"` que se define en el argumento cuarto `level`.

Diferentes niveles para el argumento `level`:
* `0`, `"equal"` o simplemente dejesé vacío:
    * Compara *en crudo* `self` con `pattern`.
* `1` o `"lwreq"`:
    * Compara *en crudo* `self` con `pattern` aunque los dos en "minúsculas".

</details>

---

### Ejemplificación

<details><summary>Detalles</summary>



</details>


---


## `string.extract(self, extract [, sign [, trim)`

### Argumentos:

<details><summary>Detalles</summary>

#### `self`: un string cualesquiera.

</details>

---

### Descripción

<details><summary>Detalles</summary>



</details>

---

### Ejemplificación

<details><summary>Detalles</summary>



</details>

---

## `string.random(len [, mn [, mx)`

### Argumentos:

<details><summary>Detalles</summary>

#### `len`: un número cualesquiera.

</details>

---

### Descripción

<details><summary>Detalles</summary>



</details>

---

### Ejemplificación

<details><summary>Detalles</summary>


</details>


---


## `string.split(self [, can, ...)`

### Argumentos:

<details><summary>Detalles</summary>

#### `self`: un string cualesquiera.

</details>

---

### Descripción

<details><summary>Detalles</summary>



</details>

---

### Ejemplificación

<details><summary>Detalles</summary>



</details>


---


## `string.trim(self)`

### Argumentos:

<details><summary>Detalles</summary>

#### `self`: un string cualesquiera.

</details>

---

### Descripción

<details><summary>Detalles</summary>



</details>

---

### Ejemplificación

<details><summary>Detalles</summary>



</details>