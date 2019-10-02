
## Interfaz Funcional
 Una  interfaz funcional es una interfaz que **solo tiene un método abstracto**, (ahora las interfaces pueden tener métodos por defecto)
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

## Lambda

```
@FunctionalInterface
    (Argumentos) -> <return type>
```
 Ejemplo lambda para el metodo **test** de Predicate

```Java
   (t) -> boolean
```

## Referencias a métodos
 Permite usar un método con nombre como una lambda

```Java
//Lambda
 (str, c) -> str.indexOf(c)
```

```Java
//Referencia a metodo
 String::indexOf
```

## Stream

