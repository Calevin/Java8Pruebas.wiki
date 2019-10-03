## Definición
 Secuencia de elementos de una fuente que soporta operaciones para el procesamiento de sus datos.

## Características
* Interfaz de secuencia de elementos
* Con foco en procesamiento (no en almacenaje)
* Se procesan bajo de demanda (lazy)
* Solo se recorren una vez
* Soportan paralelismo
* Pueden ser infinitos

## Anatomía de un Stream
 Se divide en 3 partes
 
1. Fuente (solo uno)

* A partir de colecciones
* Directamente de valores
* Generadores (stream infinitos): Stream.interate(0, number -> number + 2)
* Resources (por ejemplo archivos): Files.lines(Paths.get("readme.txt"));
* Rangos de stream

2. Operaciones Intermedias (es opcional) retornan otro Stream, son encoladas hasta que una operación terminal sea invocada

* Filter
* Map
* Order
* Function
* Sorted
* Distinct
* Limit

3. Operación final (solo uno)

* toArray
* forEach
* Collectors.toList
* Collectors.toSet
* Collectors.toMap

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