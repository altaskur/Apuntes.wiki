# Definición


# Modo de escritura
    En Rust, esta establecido el modo Snake_case.

# Tipos de datos

## String 
Es un conjunto de caracteres de todo tipo, que se pueden modificar.


## &str
Un conjunto de caracteres, con tamaño conocido y inmutable.


## Finalizar estructuras
Al crear las estructuras estas solo la última debe acabar en ";";

```
struct Student{ name: String, level: u8, remote: bool }

struct Grades(char, char, char, char, f32);

fn main() {
    
}

```


# Ejecutar y compilar sin mensajes vervose
```
    cargo run --quiet 
    cargo run -q
```


# Estructuras

## String
Todos los campos de una estructura deben de ser del tipo String,
para pasar de un tipo &str a tipo tipo String y poder introducirlo en la estructura usaremos el método String::from("");.

```
struct Student{ name: String, level: u8, remote: bool }

fn main() {
    let name_1 = Studen { name: String::from("Shateryon"), level: 5, remote: false}
}
```


# Funciones
Para indicar que una función va a devolver un valor, debemos indicarlo con una `->`  y el tipo de valor a devolver.
Para devolver un valor de una función en Rust, es habitual que el último valor de la función sea el valor a devolver.


```
fn divide_by_5(num: u32) -> u32 {
    num / 5
}

fn main() {
    let num = 25;
    println!("{} divided by 5 = {}", num, divide_by_5(num));
}
```


# Aportes de seguidores
@Patatas_del_papa

