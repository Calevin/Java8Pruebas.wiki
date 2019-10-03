## Descripción
 Una  interfaz funcional es una interfaz que **solo tiene un método abstracto**.
 NOTA: las interfaces pueden tener uno o muchos por defecto (con cuerpo)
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

## 4 Grandes Grupos
* Predicate<T> boolean test(T t): Uso: Validación de criterios
* Supplier<T> T get() Uso: Creación de objetos
* Consumer<T> void accept(T t) Uso: Consumir métodos del parámetro. Tiene efectos secundarios
* Function<T, R> R apply(T t) Uso: Mapear de un valor a otro.

## Comparación clase anonima vs Lambda para crear una Interfaz Funcional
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