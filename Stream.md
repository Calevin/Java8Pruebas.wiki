## Definición
* Es un método conveniente de iterar sobre colecciones de una manera declarativa (que necesito y no como lo necesito).
* Es una secuencia de elementos de una fuente que soporta operaciones para el procesamiento de sus datos.

## Comparación entre Collections y Stream

| Collections            | Streams       |
|:---------------------- |-----------------------:|
| Secuencia de elementos | Secuencia de elementos |
| Calculo al construir   | Calculo al iterar |
| Los datos están almacenados | Se calculan en tiempo de ejecución |
| Iteración externa | Iteración interna |
| Tamaño finito     | Tamaño infinito |


## Características
* Interfaz de secuencia de elementos
* Con foco en procesamiento (no en almacenaje)
* Se procesan bajo de demanda (lazy)
* Solo se recorren una vez
* Pueden ser infinitos
* Soportan paralelismo[1]

[1] ¿Cuando usarlo? cuando los pasos sean sin estado (stateless) e independientes...

## Anatomía de un Stream
 Se divide en 3 partes
 
1. Fuente (solo uno)

* A partir de colecciones
* Directamente de valores
* Generadores (stream infinitos): Stream.interate(0, number -> number + 2)
* Resources (por ejemplo archivos): Files.lines(Paths.get("readme.txt"));
* Rangos de stream

2. Operaciones Intermedias (es opcional) *siempre retornan otro Stream*, son encoladas hasta que una operación terminal sea invocada. Pueden ser sin estado o con otro estado.

* Filter
```Java
 Stream<T> filter(Predicate<? super T> predicate);
```
* Map
```Java
 <R> Stream<R> map(Function<? super T, ? extends R> mapper);
```
* Order

* Function

* Sorted
```Java
 Stream<T> sorted(Comparator<? super T> comparator);
 Stream<T> sorted(); //Usa comparator por defecto
```
* Distinct

* Limit

* Peek
```Java
Stream<T> peek(Consumer<? super T> action);
```
3. Operación final (solo uno). Pueden retornar un objeto, una colección o nada (void)

* toArray
* forEach
* Collectors.toList
* Collectors.toSet
* Collectors.toMap
* Reduce
```Java
//T,U -> R
Optional<T> reduce(BinaryOperator<T> accumulator);
```
* Min/Max
```Java
Optional<T> min(Comparator<? super T> comparator);
Optional<T> max(Comparator<? super T> comparator);
```

* Count

* anyMatch/allMatch/noneMatch
```Java
boolean anyMatch(Predicate<? super T) predicate);
boolean allMatch(Predicate<? super T) predicate);
boolean noneMatch(Predicate<? super T) predicate);
```

### Ejemplo con clases anonimas
```Java
Stream<Integer> numerosStream = numeros.stream()
    .filter(new Predicate<Integer>() {
        @Override
        public boolean test(Integer numero){
            return numero % 2 == 0;
        }
    })
    .map(new Function<Integer, Integer>() {
        @Override
        public Integer apply(Integer numero){
            return numero * 2;
        }
    })
    .forEach(new Consumer<Integer>){
        @Override
        public void accept(Integer numero){
            System.out.println(numero);
        }
    })
;
```

### Ejemplo con lambda
```Java
Stream<Integer> numerosStream = numeros.stream()
    .filter(numero -> numero % 2 == 0)
    .map(numero -> numero * 2)
    .forEach(System.out::println);
```