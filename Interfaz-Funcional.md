## Descripción
 Una  interfaz funcional es una interfaz que **solo tiene un método abstracto**.

_Nota:_ Las interfaces pueden tener uno o muchos por defecto (con cuerpo).

 Ejemplo:
```Java
@FunctionalInterface
public interface Predicate<T> {

    boolean test(T t);

    default Predicate<T> negate() {
        return (t) -> !test(t)
    }
}
```

## Hay 4 Grandes Grupos
* Predicate<T> 
```Java
boolean test(T t)
```
Uso: Validación de criterios. Ejemplo: parámetro del filter en stream
* Supplier<T> 
```Java
T get()
```
Uso: Creación de objetos
* Consumer<T> 
```Java
void accept(T t)
```
Uso: Consumir métodos del parámetro. Tiene efectos secundarios. Ejemplo: parámetro de forEach de stream
* Function<T, R> 
```Java
R apply(T t)
```
Uso: Convertir (mapear) de un valor a otro, recibe de un tipo devuelve otro (puede ser el mismo). Ejemplo: parámetro del map en stream
## Comparación clase anónima vs Lambda para crear una Interfaz Funcional

Pensar en la firma del método abstracto de la interfaz funcional, sin nombre
```
boolean test(T t); //Predicate
void run(); //Runnable
T get(); //Supplier
```
pasa a ser
```
(T)-> boolean  //Predicate
()-> void //Runnable
()-> T //Supplier
```

```Java
//Comparator usando clases anónimas
Comparator<String> c = new Comparator<String>(){
    public int compare(String a, String b) {
        return a.length() - b.length();
    }
}

//Comparator usando Lambdas
Comparator<String> c = (a,b) -> a.length() - b.length();
```