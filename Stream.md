## Caracteristicas
* Interfaz de secuencia de elementos
* Con foco en procesamiento (no en almacenaje)
* Se procesan bajo de demanda (lazy)
* Solo se recorren una vez
* Soportan paralelismo
* Pueden ser infinitos

## Anatomía de un Stream
 Se divide en 3 partes
 
1. Fuente
2. Operaciones Intermedias (filter, map, order, function, sorted, distinct, limit)
3. Operación final (toArray, forEach, Collectors.toList, Collectors.toSet, Collectors.toMap, etc)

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