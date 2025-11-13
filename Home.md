# Funciones Anónimas 
## 1. Definiciones y Concepto 
Las funciones anónimas son bloques de código que no tienen nombre y se utilizan normalmente para ejecutar una tarea específica en un contexto limitado. A diferencia de las funciones tradicionales, que se declaran con un identificador (por ejemplo, _def sumar(a,b)_ o _function sumar(a,b)_), las anónimas suelen crearse en el momento y asignarse a una variable o pasarse como argumento a otra función.
En programación funcional se las conoce también como lambda functions, y se usan mucho en lenguajes como Python, JavaScript, Scala o Java (desde la versión 8). 
### Diferencias entre Funciones Anónimas y Funciones Nombradas
| **Características**| **Funciones Anónimas** | **Funciones Nombradas** |
|---------------------|------------------------|-------------------------|
|**Nombre**| No tiene nombre propio | Tiene nombre definido| 
|**Reutilización**| Generalmente no se reutiliza | Se puede invocar en varios lugares| 
|**Declaración**| Usualmente en una sola línea o expresión | Definida en un bloque con def, function, etc.| 
|**Contexto**| Ideal para uso temporal o como argumento | Ideal para lógica compleja o reutilizable |
|**Legibilidad**| Más compacta, pero menos descriptiva | Más clara para mantenimiento | 
## Cuándo Usar Funciones Anónimas
-Cuando necesitas una función pequeña y temporal (por ejemplo, un criterio de ordenamiento o un filtro).

-Cuando no tiene sentido darle un nombre, porque solo se usa una vez.

-Cuando quieres hacer tu código más conciso sin definir una función completa. 
### Ejemplos en diversos lenguajes:

#### Python 
```
numeros = [1, 2, 3, 4, 5]
dobles = list(map(lambda n: n * 2, numeros))
print(dobles)
```
#### Java 
```
List<Integer> numeros = Arrays.asList(1, 2, 3, 4, 5);
numeros.forEach(n -> System.out.println(n));
```
#### Scala 
```
val numeros = List(1, 2, 3, 4, 5)
val triples = numeros.map(n => n * 3)
println(triples)
```
## Refactorización: cuándo convertir funciones nombradas en anónimas 
**Puedes hacerlo cuando:**

-La función solo se usa una vez y su nombre no aporta claridad.

-Su lógica es tan simple que un bloque nombrado sería redundante.

-Quieres reducir acoplamiento y mantener el código más limpio.

**Pero si la función:**

-Tiene más de una línea de código,

-O se reutiliza en varias partes del programa,

-O su propósito no es obvio a simple vista,
entonces debe seguir siendo nombrada.

### Ejemplos en diversos lenguajes:

#### Python
```
Antes
def cuadrado(x):
    return x * x
print(list(map(cuadrado, [1, 2, 3])))
```
```
Después
print(list(map(lambda x: x * x, [1, 2, 3])))
```
#### Java
```
Antes
int duplicar(int n) { return n * 2; }
```
```
Después (función anónima)
List<Integer> nums = Arrays.asList(1, 2, 3);
nums.forEach(n -> System.out.println(n * 2));
```
#### Scala
```
Antes
def triple(n: Int): Int = n * 3
println(List(1, 2, 3).map(triple))
```
```
Después
println(List(1, 2, 3).map(n => n * 3))
```
## Impacto en el diseño del software 

El uso de funciones anónimas puede:

- Reducir código innecesario y hacer que las operaciones sobre colecciones (map, filter, reduce, etc.) sean más expresivas.

- Mejorar la modularidad, ya que se pueden pasar comportamientos como parámetros.

- Pero abusar de ellas puede dañar la legibilidad y dificultar el mantenimiento, especialmente si se anidan muchas.

## 2. Características de las Funciones Anónimas

Las funciones anónimas (también llamadas lambda functions o simplemente lambdas) son bloques de código que no tienen nombre y que pueden ser tratados como valores, es decir, pasados como argumentos, retornados por otras funciones o almacenados en variables.
Se usan mucho en programación funcional, donde las funciones son “ciudadanos de primera clase”. 

### Sintaxis de las Funciones Anónimas en Distintos Lenguajes

Las funciones anónimas, también conocidas como lambdas, son bloques de código que no poseen un nombre y que se pueden utilizar como valores dentro de un programa. Su sintaxis varía ligeramente según el lenguaje: 

#### Scala 

En Scala, las funciones anónimas se definen mediante la notación (parámetros) => expresión.

Ejemplo:
```
val suma = (x: Int, y: Int) => x + y
println(suma(4, 3)) // Resultado: 7
```
#### Python 

En Python, las lambdas usan la palabra clave lambda seguida de los parámetros y una expresión.

Ejemplo:
```
lambda x, y: x + y
```
#### Java
En Java (desde la versión 8), las funciones lambda se definen con la sintaxis (parámetros) -> expresión.

Ejemplo:
```
List<Integer> numeros = Arrays.asList(1, 2, 3, 4);
numeros.forEach(n -> System.out.println(n * 2));
```
### Principales Características
### 1. Ausencia de un nombre
Las funciones anónimas no necesitan ser declaradas con un identificador, lo que las hace útiles para operaciones cortas y temporales. Son creadas en el momento en que se necesitan, reduciendo la cantidad de código y mejorando la legibilidad cuando se aplican a tareas simples.

Ejemplo:

#### Scala 
```
val numeros = List(1, 2, 3, 4)
val cuadrados = numeros.map((x: Int) => x * x)
println(cuadrados)  
Resultado: List(1, 4, 9, 16)
```
#### Python 
```
print(list(map(lambda x: x * x, [1, 2, 3, 4])))
Resultado: [1, 4, 9, 16]
```
#### Java
```
import java.util.*;
public class EjemploAnonima {
    public static void main(String[] args) {
        List<Integer> numeros = Arrays.asList(1, 2, 3, 4);
        numeros.forEach(n -> System.out.println(n * n));
    }
}
 Imprime: 1 4 9 16
```
### 2. Capacidad de ser usadas como argumentos
Estas funciones pueden ser pasadas como parámetros a otras funciones o métodos. Esto permite que el comportamiento de un algoritmo se defina dinámicamente, promoviendo un estilo de programación más flexible y expresivo.

Ejemplo:

#### Scala 
```
def aplicarOperacion(f: Int => Int, num: Int): Int = f(num)
println(aplicarOperacion(x => x + 10, 5))  // Resultado: 15
``` 
#### Python 
```
def aplicar_operacion(funcion, numero):
    return funcion(numero)
print(aplicar_operacion(lambda x: x + 10, 5))  
Resultado: 15
```
#### Java 
```
import java.util.function.Function;

public class EjemploArgumento {
    public static void main(String[] args) {
        Function<Integer, Integer> sumar10 = x -> x + 10;
        System.out.println(aplicarOperacion(sumar10, 5)); // 15
    }

    static int aplicarOperacion(Function<Integer, Integer> funcion, int valor) {
        return funcion.apply(valor);
    }
}
``` 
### 3. Empleo en programación funcional
Las funciones anónimas son un componente esencial de la programación funcional, ya que facilitan el uso de operaciones como map, filter o reduce para procesar colecciones de datos de manera declarativa, evitando el uso de estructuras de control imperativas.
Ejemplo:

#### Scala 
```
val numeros = List(1, 2, 3, 4, 5)
val pares = numeros.filter(x => x % 2 == 0)
println(pares)  // Resultado: List(2, 4)
```
#### Python  
``` 
numeros = [1, 2, 3, 4, 5]
pares = list(filter(lambda x: x % 2 == 0, numeros))
print(pares)  # Resultado: [2, 4]
```
#### Java 
```
import java.util.*;
import java.util.stream.*;

public class EjemploFuncional {
    public static void main(String[] args) {
        List<Integer> numeros = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> pares = numeros.stream()
                                     .filter(n -> n % 2 == 0)
                                     .toList();
        System.out.println(pares); // [2, 4]
    }
}
```
## 3. Implementación y Ejemplos
Las funciones anónimas permiten escribir código más compacto y expresivo, especialmente en programación funcional. A continuación se presentan ejemplos en Scala, Java y Python, que muestran tres tipos de uso:

- Funciones anónimas simples.

- Aplicación en colecciones con map, filter y reduce.

- Casos prácticos reales. 
### Ejemplos en Scala

#### Ejemplo 1: Función Anónima Simple
```
val saludar = (nombre: String) => "Hola, " + nombre + "!"
println(saludar("Lina"))
``` 
**Explicación:**

Se define una función anónima que recibe un parámetro nombre y retorna un saludo. No tiene nombre propio, pero se almacena en la variable saludar. 

**Salida:**

<img width="500" height="157" alt="image" src="https://github.com/user-attachments/assets/1eae28ba-5fc2-4195-9f53-e71917d2f06f" /> 

#### Ejemplo 2: Uso con Colecciones (map, filter, reduce)
```
scala
val numeros = List(1, 2, 3, 4, 5)
val dobles = numeros.map(x => x * 2)
val pares = numeros.filter(x => x % 2 == 0)
println(dobles) // List(2, 4, 6, 8, 10)
println(pares)  // List(2, 4)
```
**Explicación:**

- map aplica la función anónima x => x * 2 a cada elemento.

- filter usa x => x % 2 == 0 para quedarse solo con los pares.

**Salida**

<img width="1021" height="184" alt="image" src="https://github.com/user-attachments/assets/da77eccc-c4ad-4865-92dc-46ebfc80ef43" />

#### Ejemplo 3: Caso Práctico Real – Procesamiento de Texto
```
val calificaciones = List(8.5, 9.0, 7.5, 10.0)
val promedio = calificaciones.reduce((a, b) => a + b) / calificaciones.length
println("Promedio: " + promedio)
``` 
**Explicación: **

La función reduce aplica una función anónima que suma los elementos uno a uno. Luego, el resultado se divide entre el total para obtener el promedio.

**Salida: ** 

<img width="1327" height="160" alt="image" src="https://github.com/user-attachments/assets/c5df5788-8907-4b0a-9e0b-6ee75e68785a" />


## 6. Referencias 
Anonymous function [Tema]. (s. f.). ScienceDirect Topics: Computer Science. Elsevier. Recuperado el 12 de noviembre de 2025, de [https://www.sciencedirect.com/topics/computer-science/anonymous-function]

Oracle. (2023). Lambda Expressions (The Java™ Tutorials > Learning the Java Language > Classes and Objects). Oracle. Recuperado de https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html

Python Software Foundation. (2024). Lambda expressions. En Python 3 Documentation. Recuperado de https://docs.python.org/3/reference/expressions.html#lambda

Mozilla Developer Network. (2024). Arrow function expressions. MDN Web Docs. Recuperado de https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions

GeeksforGeeks. (2024). Anonymous Functions in Programming. Recuperado de https://www.geeksforgeeks.org/anonymous-functions-in-programming

Scala Documentation. (2024). Functional Programming in Scala. Recuperado de https://docs.scala-lang.org/

Oracle Java Documentation. (2024). Lambda Expressions. Recuperado de https://docs.oracle.com/

Python Software Foundation. (2024). Lambda Expressions. Recuperado de https://docs.python.org/ 


  