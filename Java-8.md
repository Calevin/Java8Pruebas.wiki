
## Interfaz Funcional
 Una  interfaz funcional es una interfaz que solo tiene un método abstracto, (ahora las interfaces pueden tener métodos por defecto)
 Ejemplo:
```Java
@FuntionalInterface 
public interface Predicate<T> {

    boolean test(T t);

    default Predicate<T> negate() {
        return (t) -> !test(t)
    }
}
```
