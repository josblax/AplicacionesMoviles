# Solución paso a paso: Examen Final de Aplicaciones Móviles (Registro de Estudiantes y Materias)

> **Propósito:** guía para que el docente revise con los alumnos la solución del examen *Base de Datos Alumnos*. Se parte del código entregado, se señalan los errores y se construye la versión corregida en el orden más conveniente.

---

## 0. Secuencia óptima de construcción

El orden importa: primero se crea lo que **no depende de nada** y al final lo que **depende de todo**.

| Paso | Qué se crea | Por qué en este orden | Depende de |
|---|---|---|---|
| 1 | Proyecto en Android Studio | Define el paquete y la estructura | — |
| 2 | Clase `Materia` | Es la clase más simple; no usa otras clases | — |
| 3 | Clase `Estudiante` | Contiene una lista de `Materia` | `Materia` |
| 4 | `activity_main.xml` | Define los **id** que usará la actividad | — |
| 5 | `MainActivity`: declaraciones | Atributos de vistas y estructuras de datos | Pasos 2–4 |
| 6 | `MainActivity`: inicialización y adaptador | `findViewById` + `ArrayAdapter` | Paso 5 |
| 7 | Botón **Agregar Materia** | Llena la lista temporal `materiasTemp` | `Materia` |
| 8 | Botón **Registrar Estudiante** | Usa `materiasTemp` para crear el `Estudiante` | Paso 7 |
| 9 | Botón **Imprimir Estudiantes** | Recorre la lista ya registrada | Paso 8 |
| 10 | Método `limpiarCampos()` | Deja el formulario listo para otro alumno | Paso 8 |
| 11 | Pruebas | Verificar el flujo completo | Todo |

> **Consejo para clase:** después de los pasos 2, 3 y 4, compila (**Build → Make Project**). Así los errores de las clases y del XML aparecen antes de escribir la actividad.

---

## 1. Crear el proyecto

1. **File → New → New Project → Empty Views Activity**.
2. Name: `Estudiante` · Package: `com.example.estudiante` · Language: **Java** · Minimum SDK: API 24 o superior.
3. Android Studio genera `MainActivity.java` y `res/layout/activity_main.xml`.

> ⚠️ En la respuesta entregada el layout se nombró **`activity_main.java`**. El layout es un archivo **XML** y vive en `res/layout/activity_main.xml`.

---

## 2. Clase `Materia` (Parte 2, 1 punto)

**Clic derecho en el paquete → New → Java Class → `Materia`.**

### Revisión del código entregado
La clase entregada es **correcta**: tiene atributos `private`, constructor y getters. Esta parte obtiene el punto completo.

### Solución

```java
package com.example.estudiante;

public class Materia {

    // 1. Atributos privados (encapsulamiento)
    private String nombre;
    private double calificacion;

    // 2. Constructor: inicializa ambos atributos
    public Materia(String nombre, double calificacion) {
        this.nombre = nombre;
        this.calificacion = calificacion;
    }

    // 3. Métodos de acceso (solo lectura)
    public String getNombre() {
        return nombre;
    }

    public double getCalificacion() {
        return calificacion;
    }
}
```

**Puntos a comentar con los alumnos**
- `private` impide modificar los datos desde fuera de la clase. Es la base del encapsulamiento.
- `this.nombre = nombre` distingue el **atributo** del **parámetro**.
- No hay `set` porque el enunciado solo pide `get`: el objeto queda **inmutable**.

---

## 3. Clase `Estudiante` (Parte 3, 2 puntos)

### Revisión del código entregado

| Problema | Por qué está mal | Rubro afectado |
|---|---|---|
| Faltan `package` e `import java.util.ArrayList;` | No compila | Estructura |
| Los atributos **no son `private`** | Rompe el encapsulamiento: cualquier clase puede modificarlos | Buenas prácticas |
| `getMaterias()` devuelve la lista original | Desde fuera se puede alterar la lista interna (`getMaterias().clear()`) | Buenas prácticas |
| ✅ El constructor hace `new ArrayList<>(materias)` | Es la **copia defensiva** que pide la rúbrica | Constructor |

> **Por qué la copia defensiva es indispensable en este programa:** `MainActivity` hace `materiasTemp.clear()` después de registrar. Si el constructor guardara la misma referencia, ¡el estudiante recién registrado se quedaría sin materias!

### Solución

```java
package com.example.estudiante;

import java.util.ArrayList;

public class Estudiante {

    // 1. Atributos privados, incluida la lista de objetos Materia (composición)
    private String nombre;
    private int edad;
    private String carrera;
    private String matricula;
    private ArrayList<Materia> materias;

    // 2. Constructor con copia defensiva de la lista
    public Estudiante(String nombre, int edad, String carrera,
                      String matricula, ArrayList<Materia> materias) {
        this.nombre = nombre;
        this.edad = edad;
        this.carrera = carrera;
        this.matricula = matricula;
        this.materias = new ArrayList<>(materias);   // copia, no referencia
    }

    // 3. Getters
    public String getNombre()    { return nombre; }
    public int getEdad()         { return edad; }
    public String getCarrera()   { return carrera; }
    public String getMatricula() { return matricula; }

    // Se devuelve también una copia para proteger la lista interna
    public ArrayList<Materia> getMaterias() {
        return new ArrayList<>(materias);
    }
}
```

**Actividad sugerida en clase:** quitar el `new ArrayList<>(...)` del constructor, registrar un alumno y presionar *Imprimir*. Los alumnos verán que las materias desaparecen. Es la mejor forma de entender la copia defensiva.

---

## 4. Interfaz `activity_main.xml` (Parte 1, 2 puntos)

### Revisión del código entregado

| Problema | Explicación |
|---|---|
| `android:orientation` en el `ScrollView` | `ScrollView` no tiene orientación: el atributo se ignora. La orientación va en el `LinearLayout` hijo |
| Doble `padding` (ScrollView y LinearLayout) | Se suman 32 dp de margen; basta con uno |
| **`ListView` con `wrap_content` dentro de un `ScrollView`** | Error clásico: el ListView solo muestra **un renglón**. Debe tener **altura fija** (p. ej. `300dp`) |
| Faltan `inputType` en nombre, carrera y matrícula | Ayudan a mostrar el teclado correcto |
| No hay separación visual entre datos del alumno y materias | Afecta la legibilidad |
| ✅ id, hint y orden de los componentes | Correctos y coinciden con la actividad |

### Jerarquía recomendada

```
ScrollView
└── LinearLayout (vertical)
    ├── TextView  (título)
    ├── TextView  "Datos del estudiante"
    ├── EditText  edtNombre, edtEdad, edtCarrera, edtMatricula
    ├── TextView  "Materias"
    ├── EditText  edtMateria, edtCalificacion
    ├── Button    btnAgregarMateria
    ├── Button    btnRegistrar
    ├── Button    btnImprimirEstudiantes
    ├── TextView  txtInstrucciones
    └── ListView  listaEstudiantes (altura fija)
```

### Solución

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Registro de Estudiantes"
            android:textSize="20sp"
            android:textStyle="bold"
            android:layout_marginBottom="12dp" />

        <!-- ===== Datos del estudiante ===== -->
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Datos del estudiante"
            android:textStyle="bold" />

        <EditText
            android:id="@+id/edtNombre"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Nombre"
            android:inputType="textPersonName" />

        <EditText
            android:id="@+id/edtEdad"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Edad"
            android:inputType="number" />

        <EditText
            android:id="@+id/edtCarrera"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Carrera"
            android:inputType="text" />

        <EditText
            android:id="@+id/edtMatricula"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Matrícula"
            android:inputType="textCapCharacters" />

        <!-- ===== Materias ===== -->
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Materias"
            android:textStyle="bold"
            android:layout_marginTop="12dp" />

        <EditText
            android:id="@+id/edtMateria"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Nombre de la materia"
            android:inputType="text" />

        <EditText
            android:id="@+id/edtCalificacion"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Calificación (0 a 10)"
            android:inputType="numberDecimal" />

        <!-- ===== Botones ===== -->
        <Button
            android:id="@+id/btnAgregarMateria"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Agregar Materia" />

        <Button
            android:id="@+id/btnRegistrar"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Registrar Estudiante" />

        <Button
            android:id="@+id/btnImprimirEstudiantes"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Imprimir Estudiantes" />

        <TextView
            android:id="@+id/txtInstrucciones"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:background="#EEEEEE"
            android:padding="8dp"
            android:text="1. Captura los datos del estudiante.\n2. Agrega sus materias una por una.\n3. Presiona 'Registrar Estudiante'."
            android:textColor="#444444"
            android:textSize="14sp" />

        <!-- Altura fija: dentro de un ScrollView, wrap_content muestra solo un renglón -->
        <ListView
            android:id="@+id/listaEstudiantes"
            android:layout_width="match_parent"
            android:layout_height="300dp"
            android:layout_marginTop="8dp"
            android:nestedScrollingEnabled="true" />

    </LinearLayout>
</ScrollView>
```

> **Nota sobre las instrucciones:** el texto original pedía capturar primero las materias y después los datos del alumno. Funciona en cualquier orden, pero capturar primero al alumno es más natural para el usuario.

---

## 5. `MainActivity.java` (Parte 4, 5 puntos)

### Revisión general del código entregado

| # | Problema | Consecuencia |
|---|---|---|
| 1 | Faltan `package` e `import` | No compila |
| 2 | Falta `@Override` en `onCreate` | Compila, pero es mala práctica: no detecta errores de firma |
| 3 | `EdgeToEdge.enable(this)` sin manejar *insets* | El contenido puede quedar debajo de la barra de estado. Se recomienda quitarlo o agregar el listener de insets que genera la plantilla |
| 4 | **btnRegistrar no valida nada** | `Integer.parseInt("")` lanza `NumberFormatException` y **la app se cierra** si la edad está vacía |
| 5 | Se permite registrar un alumno sin materias | Datos incompletos |
| 6 | El código del resumen está **duplicado** (en Registrar y en Imprimir) | Si se corrige uno, hay que corregir el otro |
| 7 | `resumenActual = new StringBuilder()` y luego `setLength(0)` | Hace lo mismo dos veces. Basta `setLength(0)` |
| ✅ | btnAgregarMateria valida, convierte, confirma y limpia | Correcto |
| ✅ | Uso de `ArrayAdapter` + `notifyDataSetChanged()` | Correcto |

> **Sobre el pseudocódigo del examen:** el bloque de **btnRegistrar** es una copia del de btnAgregarMateria (valida `edtMateria` y `edtCalificacion`). La lógica correcta es la del paso 8.

### Paso 5. Encabezado, imports y declaraciones

```java
package com.example.estudiante;

import android.os.Bundle;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.EditText;
import android.widget.ListView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import java.util.ArrayList;

public class MainActivity extends AppCompatActivity {

    // --- Vistas de entrada ---
    private EditText edtNombre, edtEdad, edtCarrera, edtMatricula;
    private EditText edtMateria, edtCalificacion;

    // --- Botones ---
    private Button btnAgregarMateria, btnRegistrar, btnImprimirEstudiantes;

    // --- Lista visual ---
    private ListView listViewEstudiantes;

    // --- Estructuras de datos ---
    private final ArrayList<Materia> materiasTemp = new ArrayList<>();         // materias del alumno en captura
    private final ArrayList<Estudiante> listaEstudiantes = new ArrayList<>();  // alumnos registrados
    private final ArrayList<String> visualEstudiantes = new ArrayList<>();     // textos para el ListView
    private ArrayAdapter<String> adaptador;                                    // une visualEstudiantes con el ListView
    private final StringBuilder resumenActual = new StringBuilder();           // para armar cada resumen
```

**Explicación:** las vistas son **atributos** de la clase y no variables locales, porque varios métodos las usan (`onCreate`, `limpiarCampos`). Cada lista tiene una responsabilidad distinta: `materiasTemp` es temporal, `listaEstudiantes` guarda los objetos y `visualEstudiantes` guarda solo los textos que se muestran.

### Paso 6. Inicialización y adaptador

```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 6.1 Enlazar vistas con los id del XML
        edtNombre       = findViewById(R.id.edtNombre);
        edtEdad         = findViewById(R.id.edtEdad);
        edtCarrera      = findViewById(R.id.edtCarrera);
        edtMatricula    = findViewById(R.id.edtMatricula);
        edtMateria      = findViewById(R.id.edtMateria);
        edtCalificacion = findViewById(R.id.edtCalificacion);

        btnAgregarMateria      = findViewById(R.id.btnAgregarMateria);
        btnRegistrar           = findViewById(R.id.btnRegistrar);
        btnImprimirEstudiantes = findViewById(R.id.btnImprimirEstudiantes);

        listViewEstudiantes = findViewById(R.id.listaEstudiantes);

        // 6.2 Adaptador: conecta la lista de textos con el ListView
        adaptador = new ArrayAdapter<>(this,
                android.R.layout.simple_list_item_1, visualEstudiantes);
        listViewEstudiantes.setAdapter(adaptador);

        // 6.3 Eventos de los botones
        btnAgregarMateria.setOnClickListener(v -> agregarMateria());
        btnRegistrar.setOnClickListener(v -> registrarEstudiante());
        btnImprimirEstudiantes.setOnClickListener(v -> imprimirEstudiantes());
    }
```

**Explicación:** cada botón llama a un **método con nombre**, en lugar de meter toda la lógica en la lambda. Así `onCreate` queda corto y cada método se puede revisar por separado. Esto suma en el rubro *Buenas prácticas*.

> **Prueba rápida:** ejecuta la app en este punto. Debe abrir sin errores; los botones aún no hacen nada. Si truena, revisa que los id del XML y del `findViewById` coincidan.

### Paso 7. Botón Agregar Materia

```java
    private void agregarMateria() {
        String nombreMateria = edtMateria.getText().toString().trim();
        String califTexto    = edtCalificacion.getText().toString().trim();

        // 7.1 Validar campos vacíos
        if (nombreMateria.isEmpty() || califTexto.isEmpty()) {
            Toast.makeText(this, "Ingresa nombre y calificación de la materia",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        // 7.2 Convertir y validar rango
        double calificacion;
        try {
            calificacion = Double.parseDouble(califTexto);
        } catch (NumberFormatException e) {
            Toast.makeText(this, "La calificación debe ser un número", Toast.LENGTH_SHORT).show();
            return;
        }
        if (calificacion < 0 || calificacion > 10) {
            Toast.makeText(this, "La calificación debe estar entre 0 y 10", Toast.LENGTH_SHORT).show();
            return;
        }

        // 7.3 Crear el objeto y agregarlo a la lista temporal
        materiasTemp.add(new Materia(nombreMateria, calificacion));

        // 7.4 Confirmar y limpiar solo los campos de materia
        Toast.makeText(this, "Materia agregada: " + nombreMateria
                + " (" + materiasTemp.size() + " en total)", Toast.LENGTH_SHORT).show();
        edtMateria.setText("");
        edtCalificacion.setText("");
        edtMateria.requestFocus();
    }
```

**Explicación:**
- `trim()` evita que un campo con solo espacios se considere lleno.
- `return` termina el método en cuanto hay un error. Es el patrón de *salida temprana*.
- Solo se limpian los campos de materia, porque el usuario puede seguir agregando materias al mismo alumno.

### Paso 8. Botón Registrar Estudiante

**Pseudocódigo correcto:**
```
Leer nombre, edad, carrera y matrícula
Si algún campo está vacío → Toast de error y salir
Si la edad no es un número válido → Toast de error y salir
Si materiasTemp está vacía → Toast "Agrega al menos una materia" y salir
Crear Estudiante (con copia de materiasTemp)
Agregar a listaEstudiantes
Mostrar confirmación
Actualizar el ListView
Limpiar todos los campos y materiasTemp
```

```java
    private void registrarEstudiante() {
        String nombre    = edtNombre.getText().toString().trim();
        String edadTexto = edtEdad.getText().toString().trim();
        String carrera   = edtCarrera.getText().toString().trim();
        String matricula = edtMatricula.getText().toString().trim();

        // 8.1 Validar datos del estudiante
        if (nombre.isEmpty() || edadTexto.isEmpty() || carrera.isEmpty() || matricula.isEmpty()) {
            Toast.makeText(this, "Completa todos los datos del estudiante",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        int edad;
        try {
            edad = Integer.parseInt(edadTexto);
        } catch (NumberFormatException e) {
            Toast.makeText(this, "La edad debe ser un número entero", Toast.LENGTH_SHORT).show();
            return;
        }

        // 8.2 Validar que tenga materias
        if (materiasTemp.isEmpty()) {
            Toast.makeText(this, "Agrega al menos una materia", Toast.LENGTH_SHORT).show();
            return;
        }

        // 8.3 Crear el objeto (el constructor copia la lista)
        Estudiante estudiante = new Estudiante(nombre, edad, carrera, matricula, materiasTemp);
        listaEstudiantes.add(estudiante);

        Toast.makeText(this, "Estudiante registrado: " + nombre, Toast.LENGTH_SHORT).show();

        // 8.4 Refrescar la lista y limpiar el formulario
        imprimirEstudiantes();
        limpiarCampos();
    }
```

**Explicación:**
- Sin el `try/catch`, una edad vacía o con letras **cierra la app**. Este es el error más importante del código entregado.
- Se llama a `imprimirEstudiantes()` en lugar de repetir el código del resumen. Así se elimina la duplicación.
- `limpiarCampos()` se ejecuta **después** de crear el objeto. Gracias a la copia defensiva, vaciar `materiasTemp` no afecta al estudiante guardado.

### Paso 9. Botón Imprimir Estudiantes y método auxiliar del resumen

```java
    private void imprimirEstudiantes() {
        // 9.1 Limpiar para no duplicar
        visualEstudiantes.clear();

        // 9.2 Recorrer los estudiantes y construir su resumen
        for (Estudiante e : listaEstudiantes) {
            visualEstudiantes.add(construirResumen(e));
        }

        // 9.3 Avisar al adaptador que los datos cambiaron
        adaptador.notifyDataSetChanged();

        if (listaEstudiantes.isEmpty()) {
            Toast.makeText(this, "No hay estudiantes registrados", Toast.LENGTH_SHORT).show();
        }
    }

    // Arma el texto de un estudiante usando sus getters
    private String construirResumen(Estudiante e) {
        resumenActual.setLength(0);   // reutiliza el StringBuilder
        resumenActual.append("Nombre: ").append(e.getNombre())
                .append("\nEdad: ").append(e.getEdad())
                .append("\nCarrera: ").append(e.getCarrera())
                .append("\nMatrícula: ").append(e.getMatricula())
                .append("\nMaterias:");

        double suma = 0;
        for (Materia m : e.getMaterias()) {
            resumenActual.append("\n  • ").append(m.getNombre())
                    .append(" - ").append(m.getCalificacion());
            suma += m.getCalificacion();
        }

        // Extra opcional: promedio del estudiante
        double promedio = suma / e.getMaterias().size();
        resumenActual.append("\nPromedio: ").append(String.format("%.2f", promedio));

        return resumenActual.toString();
    }
```

**Explicación:**
- `visualEstudiantes.clear()` evita que cada clic en *Imprimir* duplique los renglones.
- `notifyDataSetChanged()` es **obligatorio**: sin él el ListView no se entera de los cambios.
- `StringBuilder` es más eficiente que concatenar con `+` dentro de un ciclo. `setLength(0)` lo vacía para reutilizarlo.
- El promedio es un extra. No causa división entre cero porque el paso 8.2 garantiza al menos una materia.

### Paso 10. Limpiar campos

```java
    private void limpiarCampos() {
        edtNombre.setText("");
        edtEdad.setText("");
        edtCarrera.setText("");
        edtMatricula.setText("");
        edtMateria.setText("");
        edtCalificacion.setText("");
        materiasTemp.clear();        // listo para el siguiente estudiante
        edtNombre.requestFocus();    // cursor al primer campo
    }
}
```

---

## 6. Pruebas sugeridas (paso 11)

| # | Acción | Resultado esperado |
|---|---|---|
| 1 | Presionar *Agregar Materia* con campos vacíos | Toast de error |
| 2 | Calificación `11` o `abc` | Toast de error; no se agrega |
| 3 | Agregar 2 materias válidas | Toast con el contador (1 y 2 en total) |
| 4 | *Registrar* sin edad | Toast de error; **la app no se cierra** |
| 5 | *Registrar* sin materias | Toast "Agrega al menos una materia" |
| 6 | *Registrar* con todo completo | Aparece en el ListView y se limpian los campos |
| 7 | Registrar un segundo y un tercer estudiante | Los tres aparecen, cada uno con **sus propias** materias |
| 8 | Presionar *Imprimir* varias veces | No se duplican los renglones |
| 9 | Registrar 5 o más estudiantes | El ListView permite desplazarse y se ven todos |

---

## 7. Evaluación del código entregado frente a la rúbrica (referencia)

| Parte | Rubro | Observación | Sugerido |
|---|---|---|---|
| 1. XML (2) | Estructura y jerarquía (1.0) | Jerarquía correcta; `orientation` en ScrollView y ListView `wrap_content` | 0.75 |
| | Componentes (1.0) | Todos presentes con id y hint; faltan algunos `inputType` | 0.75 |
| 2. Materia (1) | Implementación (1.0) | Correcta | 1.0 |
| 3. Estudiante (2) | Estructura (0.5) | Atributos sin `private`; falta import | 0.25 |
| | Constructor (0.5) | Correcto, con copia defensiva | 0.5 |
| | Getters (0.5) | Completos | 0.5 |
| | Buenas prácticas (0.5) | Sin encapsulamiento | 0.25 |
| 4. MainActivity (5) | Declaración e inicialización (1.0) | Correcta | 1.0 |
| | Lógica de botones (1.0) | Registrar sin validaciones | 0.5 |
| | Integración de clases (1.0) | Usa instancias, listas y getters | 1.0 |
| | Funcionamiento parte 1 (1.0) | Se cierra con edad vacía | 0.5 |
| | Funcionamiento parte 2 (1.0) | Actualiza y limpia; ListView solo muestra un renglón | 0.75 |
| **Total** | | | **7.75 / 10** |

> Los puntos sugeridos son orientativos; el docente decide el criterio final.
