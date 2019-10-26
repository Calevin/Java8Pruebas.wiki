
## Comparación Clase Anónima vs Lambda para crear una Interfaz Funcional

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