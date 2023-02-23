# Funciones

Lista de funciones:
|    Nombre    | Descripción corta |
| ------------ | --- |
|  [`clamp`](https://github.com/Corotyest/lua-extensions-es/wiki/math#mathclampn-mn-mx) | Aporta un número como argumento principal, un mínimo al segundo y un máximo en el tercero. |

---

## `math.clamp(n, mn, mx)`

### Argumentos:

<details><summary>Detalles</summary>

#### `n`: un número cualesquiera.
#### `mn`: un número cualesquiera.
#### `mx`: un número cualesquiera.

</details>

---

### Descripción

<details><summary>Detalles</summary>

Basado en el primer argumento `n` (un número) y a partir del segundo argumento `mn` (un número) que representa el mínimo; se interpreta el tercer argumento `mx` (un número) como el máximo.

</details>

---

### Ejemplificación

<details><summary>Detalles</summary>

Haré un ejemplo sobre la descripción anterior:

```lua
print(math.clamp(-1, 0, 10)) --→ 0
print(math.clamp(100, 0, 50)) --→ 50
print(math.clamp(200, 0, 200)) --→ 200
```

1. Tenemos `n` como *(-1)*, `mn` **el mínimo** como *(0)* y `mx` **el máximo** como *(10)*.
    * Ya que nuestro argumento `n` es menor que el segundo, osea `mn` que sería (0). **El resultado es 0**.
2. Tenemos `n` como *(100)*, `mn` como *(0)* y `mx` como *(50)*.
    * El primero argumento `n` es igual a *(100)*, pero, declaramos que el máximo osea `mx` es *(50)*. Por lo que **el resultado es 50**.
3. Pasamos `n` como *(200)*, a `mn` en *(0)* y `mx` como *(200)*.
    * Ya que el máximo lo declaramos a *(200)* y el primer argumento `n` es *(200)* **el resultado será 200* ya que no sobrepasa el `mx`.

</details>