# Definición


# Modo de escritura
    En Rust, esta establecido el modo Snake_case.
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

# Aportes de seguidores
@Patatas_del_papa

