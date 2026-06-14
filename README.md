# 📚 Plan de Estudio: Programación con Java 21

> **IDE:** Visual Studio Code · **Lenguaje:** Java 21 · **Enfoque:** Lógica, fundamentos y algoritmos

Marca cada ítem con `[x]` cuando lo completes. Puedes visualizar este archivo con el preview de Markdown en VS Code (`Ctrl+Shift+V`).

---

## 📊 Mi progreso general

| Fase | Tema | Estado |
|------|------|--------|
| Fase 1 | Configuración y fundamentos | ⬜ En progreso |
| Fase 2 | Lógica de control | ⬜ Pendiente |
| Fase 3 | Funciones, arrays y datos | ⬜ Pendiente |
| Fase 4 | Programación orientada a objetos | ⬜ Pendiente |
| Fase 5 | Algoritmos y estructuras de datos | ⬜ Pendiente |

> Actualiza los estados a: `🟡 En progreso` · `✅ Completado` · `⬜ Pendiente`

---

## 🟢 Fase 1 — Configuración del entorno y fundamentos
**Duración estimada:** 2–3 semanas

### 1.1 Configuración del entorno
- [ ] Descargar e instalar JDK 21 (Temurin o OpenJDK)
- [ ] Verificar instalación: `java --version` en la terminal
- [ ] Instalar Visual Studio Code
- [ ] Instalar la extensión **Extension Pack for Java** en VS Code
- [ ] Crear tu primer proyecto Java con VS Code (`Ctrl+Shift+P` → "Java: Create Java Project")
- [ ] Ejecutar `Hello, World!` desde VS Code

### 1.2 Fundamentos del lenguaje
- [ ] Entender la estructura de un archivo `.java` (clase, método `main`)
- [ ] Variables y tipos de datos primitivos (`int`, `double`, `boolean`, `char`)
- [ ] Tipos de referencia básicos: `String`
- [ ] Operadores aritméticos: `+`, `-`, `*`, `/`, `%`
- [ ] Operadores relacionales: `==`, `!=`, `<`, `>`, `<=`, `>=`
- [ ] Operadores lógicos: `&&`, `||`, `!`
- [ ] Conversión de tipos (casting): `(int)`, `(double)`
- [ ] Entrada de datos con `Scanner`
- [ ] Salida con `System.out.println()` y `System.out.printf()`
- [ ] Comentarios: `//` y `/* */`

### 🏆 Proyecto Fase 1
- [ ] **Calculadora básica:** solicita dos números al usuario y muestra suma, resta, multiplicación y división

---

## 🔵 Fase 2 — Lógica de control y estructuras de decisión
**Duración estimada:** 3–4 semanas

### 2.1 Condicionales
- [ ] `if`, `else if`, `else`
- [ ] Operador ternario `condición ? a : b`
- [ ] `switch` clásico
- [ ] Switch expressions con `->` (Java 14+)
- [ ] Lógica booleana y evaluación de cortocircuito

### 2.2 Bucles
- [ ] Bucle `for` clásico
- [ ] Bucle `while`
- [ ] Bucle `do-while`
- [ ] `break` y `continue`
- [ ] Bucles anidados
- [ ] For-each (preparación para arrays)

### 2.3 Depuración en VS Code
- [ ] Establecer un breakpoint en VS Code
- [ ] Ejecutar en modo Debug
- [ ] Inspeccionar variables en tiempo de ejecución
- [ ] Usar la consola de depuración

### 🏆 Proyectos Fase 2
- [ ] **Adivina el número:** el programa elige un número y el usuario adivina con pistas
- [ ] **Tabla de multiplicar:** muestra la tabla de cualquier número ingresado
- [ ] **Patrón de asteriscos:** imprime triángulos y pirámides con bucles anidados

---

## 🟣 Fase 3 — Funciones, arrays y manejo de datos
**Duración estimada:** 4 semanas

### 3.1 Métodos
- [ ] Definir y llamar métodos
- [ ] Parámetros y argumentos
- [ ] Tipos de retorno (`void` vs valor)
- [ ] Sobrecarga de métodos (overloading)
- [ ] Alcance de variables (scope local vs de clase)
- [ ] Paso por valor en tipos primitivos

### 3.2 Arrays
- [ ] Declarar y crear arrays unidimensionales
- [ ] Recorrer arrays con `for` y for-each
- [ ] Arrays bidimensionales (matrices)
- [ ] Métodos útiles: `Arrays.sort()`, `Arrays.toString()`

### 3.3 Strings
- [ ] Métodos de String: `length()`, `charAt()`, `substring()`, `toUpperCase()`, `toLowerCase()`
- [ ] Comparación: `equals()` vs `==`
- [ ] `String.format()` y bloques de texto (Text Blocks, Java 15+)
- [ ] `StringBuilder` para concatenación eficiente

### 3.4 Recursividad
- [ ] Concepto de caso base y caso recursivo
- [ ] Factorial con recursión
- [ ] Fibonacci con recursión
- [ ] Torres de Hanói

### 🏆 Proyectos Fase 3
- [ ] **Calculadora avanzada:** con funciones separadas para cada operación
- [ ] **Análisis de array:** pedir N números y calcular promedio, mínimo y máximo
- [ ] **Palíndromo:** función que determina si una palabra es palíndromo

---

## 🟡 Fase 4 — Programación orientada a objetos (POO)
**Duración estimada:** 4–5 semanas

### 4.1 Clases y objetos
- [ ] Qué es una clase y qué es un objeto
- [ ] Atributos (campos) de una clase
- [ ] Constructores y la palabra clave `this`
- [ ] Crear objetos con `new`
- [ ] Métodos de instancia

### 4.2 Pilares de la POO
- [ ] **Encapsulamiento:** modificadores `private`, `public`, `protected`
- [ ] Getters y setters
- [ ] **Herencia:** `extends`, reutilización de código
- [ ] Sobreescritura de métodos (`@Override`)
- [ ] **Polimorfismo:** objetos que cambian comportamiento según el tipo
- [ ] **Abstracción:** clases abstractas con `abstract`
- [ ] Interfaces y su implementación con `implements`

### 4.3 Java moderno
- [ ] `Records` para clases de datos inmutables (Java 16+)
- [ ] `Sealed classes` para jerarquías controladas (Java 17+)
- [ ] Pattern Matching en `instanceof` (Java 16+)

### 4.4 Manejo de excepciones
- [ ] `try`, `catch`, `finally`
- [ ] Tipos de excepciones comunes: `NullPointerException`, `ArrayIndexOutOfBoundsException`
- [ ] Lanzar excepciones con `throw`
- [ ] Crear excepciones personalizadas

### 🏆 Proyectos Fase 4
- [ ] **Sistema de inventario:** clases `Producto`, `Inventario`, `Categoria` con herencia
- [ ] **Gestión de empleados:** clase base `Persona` y clases hijas `Empleado`, `Gerente`

---

## 🔴 Fase 5 — Algoritmos y estructuras de datos
**Duración estimada:** 5–6 semanas

### 5.1 Análisis de algoritmos
- [ ] Qué es la complejidad temporal y espacial
- [ ] Notación Big O: O(1), O(n), O(n²), O(log n)
- [ ] Comparar eficiencia de algoritmos

### 5.2 Algoritmos de búsqueda
- [ ] Búsqueda lineal — implementación y análisis
- [ ] Búsqueda binaria — implementación y análisis

### 5.3 Algoritmos de ordenamiento
- [ ] Bubble Sort (ordenamiento burbuja)
- [ ] Selection Sort (ordenamiento por selección)
- [ ] Insertion Sort (ordenamiento por inserción)
- [ ] Merge Sort (dividir y conquistar)
- [ ] Quick Sort (pivote)

### 5.4 Estructuras de datos
- [ ] **ArrayList** y diferencias con arrays estáticos
- [ ] **Stack (Pila):** LIFO con `Deque`
- [ ] **Queue (Cola):** FIFO con `LinkedList`
- [ ] **HashMap:** pares clave-valor, `put`, `get`, `containsKey`
- [ ] **Listas enlazadas:** nodos, punteros, inserción y eliminación
- [ ] **Árboles binarios:** nodo raíz, hijos, recorrido in-order

### 5.5 Colecciones modernas de Java
- [ ] Streams API básico: `filter`, `map`, `collect`
- [ ] Expresiones lambda: `() -> {}`
- [ ] Optional para evitar NullPointerException

### 🏆 Proyecto Final
- [ ] **Sistema completo:** diseña y construye una aplicación que incluya:
  - Clases con POO completo
  - Al menos una estructura de datos (ArrayList + HashMap)
  - Algoritmo de búsqueda y ordenamiento
  - Manejo de excepciones
  - Menú interactivo por consola

---

## 🛠 Recursos recomendados

| Recurso | Tipo | Enlace |
|---------|------|--------|
| Documentación oficial Java 21 | Docs | https://docs.oracle.com/en/java/javase/21/ |
| Extension Pack for Java (VS Code) | Extensión | Buscar en VS Code Marketplace |
| Visualgo | Visualizar algoritmos | https://visualgo.net |
| LeetCode (principiante) | Práctica | https://leetcode.com |

---

## 📝 Notas personales

> Usa este espacio para registrar dudas, descubrimientos o ideas mientras estudias.

- 
- 
- 

---

*Última actualización: —*
