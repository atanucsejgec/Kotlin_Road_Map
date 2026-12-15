<p align="center">
  <img src="docs/hero.svg" alt="Complete Kotlin and Jetpack Compose roadmap: a road of 14 steps in 9 phases over about 14 weeks. A pin walks from step 1, variables, to step 14, DataStore and WorkManager; each stop lights in its phase colour while a phone shows that step's example app and key concepts, ending on the Fitness Tracker capstone. Steps 1 to 5 carry a check: they are already built as their own repositories" width="100%">
</p>

<div align="center">

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Steps](https://img.shields.io/badge/Steps-14-F4B400?style=for-the-badge)](#-complete-roadmap-summary)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**🗺️ Complete Kotlin + Jetpack Compose Roadmap: 14 steps in 9 phases, from `val` and `var` to Room, Retrofit, Hilt and WorkManager — with a full example app at every step**

<a href="#phase-1-kotlin-fundamentals"><img src="docs/get-started.svg" alt="Start the roadmap at Step 1" width="266"></a>

[🚀 Start at Step 1](#phase-1-kotlin-fundamentals) • [📋 Summary](#-complete-roadmap-summary) • [🎓 Capstone](#-capstone-project-idea) • [💡 Suggest a Step](https://github.com/atanucsejgec/Kotlin_Road_Map/issues/new)

</div>

---

## ✨ What's Inside

### 🗓️ One step a week, one app a step

<p align="center"><img src="docs/weeks.svg" alt="The roadmap as a 14-week plan, one bar per step in its phase colour, each with its example app; steps 1 to 5 are marked as already built in their own repositories" width="100%"></p>

### 🎓 Build a Fitness Tracker with all of it

<p align="center"><img src="docs/capstone.svg" alt="The Fitness Tracker capstone: each feature wired to the concepts it uses — navigation, DataStore, Room, Retrofit, Canvas, animations, WorkManager, state, Hilt and tests" width="100%"></p>

### 📱 The example apps

| Step | Topic | Example app | Built |
|:---:|---|---|:---:|
| 1 | Variables, types & control flow | 🎂 Age Calculator | ✅ [AgeCalculator](https://github.com/atanucsejgec/AgeCalculator) |
| 2 | Functions & lambdas | 🧮 Tip Calculator | ✅ [Tip_Calculator](https://github.com/atanucsejgec/Tip_Calculator) |
| 3 | Collections & data classes | 📊 Student Grade Tracker | ✅ [Student_Grade_Tracker](https://github.com/atanucsejgec/Student_Grade_Tracker) |
| 4 | OOP: classes, inheritance, interfaces | 📐 Shape Calculator | ✅ [Shape_Calculator](https://github.com/atanucsejgec/Shape_Calculator) |
| 5 | Coroutines & async | ⬇️ Multi-Task Downloader Simulator | ✅ [CoroutineDemo](https://github.com/atanucsejgec/CoroutineDemo) |
| 6 | Compose fundamentals & layouts | 🏠 Personal Dashboard | ⏳ |
| 7 | State management & MVVM | 🛒 Shopping List | ⏳ |
| 8 | Jetpack Navigation | 🍲 Recipe Book | ⏳ |
| 9 | Room database | 📝 Notes App | ⏳ |
| 10 | Retrofit & Kotlin Serialization | 🔎 GitHub User Search | ⏳ |
| 11 | Hilt dependency injection | 💉 Notes App, refactored | ⏳ |
| 12 | Animations, gestures & custom components | ✨ Habit Tracker | ⏳ |
| 13 | Testing | 🧪 Shopping List tests | ⏳ |
| 14 | DataStore, WorkManager & final architecture | ⚙️ Settings & background tasks | ⏳ |

---

## 🚀 How to Use This Roadmap

1. Go in order — each step uses what the one before it taught
2. Read the step's **Concepts to Learn**
3. Build its **📱 Example App** from the code here — then break it, fix it and change it
4. Move on when the app works and you can explain every line
5. Finish with the **🎓 Capstone**: one app that uses all 14 steps

---

# PHASE 1: KOTLIN FUNDAMENTALS

---

## Step 1 — Variables, Data Types & Control Flow

### Concepts to Learn
- `val` (immutable) vs `var` (mutable)
- Basic types: `Int`, `String`, `Boolean`, `Double`, `Float`
- `if/else`, `when` (Kotlin's switch)
- `for`, `while` loops
- String templates `"Hello $name"`
- Nullable types `String?` and safe calls `?.`

### 📱 Example App: "Age Calculator"

```kotlin
// MainActivity.kt
package com.example.agecalculator

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                AgeCalculatorScreen()
            }
        }
    }
}

@Composable
fun AgeCalculatorScreen() {
    // LESSON: var = mutable, val = immutable
    // "by remember" keeps state across recompositions
    var birthYear by remember { mutableStateOf("") }
    var result by remember { mutableStateOf("") }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("🎂 Age Calculator", fontSize = 28.sp)

        Spacer(modifier = Modifier.height(20.dp))

        OutlinedTextField(
            value = birthYear,
            onValueChange = { birthYear = it },  // LESSON: var can be reassigned
            label = { Text("Enter birth year") }
        )

        Spacer(modifier = Modifier.height(16.dp))

        Button(onClick = {
            // LESSON: Nullable type - toIntOrNull() returns Int?
            val year: Int? = birthYear.toIntOrNull()

            // LESSON: if/else expression
            result = if (year == null) {
                "Please enter a valid number"
            } else {
                val currentYear = 2025     // LESSON: val = cannot change
                val age = currentYear - year

                // LESSON: when expression (like switch)
                val category: String = when {
                    age < 0    -> "Not born yet! 🤔"
                    age < 13   -> "Child 👶"
                    age < 18   -> "Teenager 🧑"
                    age < 60   -> "Adult 🧑‍💼"
                    else       -> "Senior 👴"
                }

                // LESSON: String templates with $variable and ${expression}
                "You are $age years old.\nCategory: $category"
            }
        }) {
            Text("Calculate Age")
        }

        Spacer(modifier = Modifier.height(20.dp))

        Text(text = result, fontSize = 18.sp)
    }
}
```

**What you learned:**
- ✅ `var` vs `val`
- ✅ Nullable types (`Int?`)
- ✅ `if/else` as expression
- ✅ `when` expression
- ✅ String templates

---

## Step 2 — Functions & Lambdas

### Concepts to Learn
- Function declaration with `fun`
- Default parameters & named arguments
- Single-expression functions
- Lambda expressions `{ x -> x * 2 }`
- Higher-order functions (functions taking functions)
- Extension functions

### 📱 Example App: "Tip Calculator"

```kotlin
package com.example.tipcalculator

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { TipCalculatorScreen() } }
    }
}

// =====================================================
// LESSON: Functions with default parameters
// =====================================================
fun calculateTip(
    billAmount: Double,
    tipPercent: Double = 15.0,   // default parameter
    roundUp: Boolean = false     // default parameter
): Double {
    var tip = billAmount * (tipPercent / 100.0)
    if (roundUp) {
        tip = kotlin.math.ceil(tip)
    }
    return tip
}

// =====================================================
// LESSON: Single-expression function (one-liner)
// =====================================================
fun calculateTotal(bill: Double, tip: Double): Double = bill + tip

// =====================================================
// LESSON: Extension function — adds method to existing class
// =====================================================
fun Double.toCurrencyString(): String = "$${String.format("%.2f", this)}"

// =====================================================
// LESSON: Higher-order function (takes a function as parameter)
// =====================================================
fun splitBill(
    total: Double,
    numberOfPeople: Int,
    formatter: (Double) -> String    // Lambda parameter
): String {
    val perPerson = total / numberOfPeople
    return formatter(perPerson)        // Call the passed function
}

@Composable
fun TipCalculatorScreen() {
    var billInput by remember { mutableStateOf("") }
    var tipPercent by remember { mutableStateOf(15f) }
    var roundUp by remember { mutableStateOf(false) }
    var splitCount by remember { mutableStateOf(1) }
    var result by remember { mutableStateOf("") }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("💰 Tip Calculator", fontSize = 28.sp)
        Spacer(modifier = Modifier.height(16.dp))

        OutlinedTextField(
            value = billInput,
            onValueChange = { billInput = it },
            label = { Text("Bill Amount") }
        )

        Spacer(modifier = Modifier.height(8.dp))
        Text("Tip: ${tipPercent.toInt()}%")
        Slider(
            value = tipPercent,
            onValueChange = { tipPercent = it },
            valueRange = 0f..30f,
            steps = 5
        )

        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("Round up tip?")
            Switch(checked = roundUp, onCheckedChange = { roundUp = it })
        }

        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("Split between: $splitCount")
            Spacer(Modifier.width(8.dp))
            Button(onClick = { if (splitCount > 1) splitCount-- }) { Text("-") }
            Spacer(Modifier.width(4.dp))
            Button(onClick = { splitCount++ }) { Text("+") }
        }

        Spacer(modifier = Modifier.height(16.dp))

        Button(onClick = {
            val bill = billInput.toDoubleOrNull() ?: 0.0

            // LESSON: Using named arguments (clearer code)
            val tip = calculateTip(
                billAmount = bill,
                tipPercent = tipPercent.toDouble(),
                roundUp = roundUp
            )
            val total = calculateTotal(bill, tip)

            // LESSON: Extension function usage
            val tipString = tip.toCurrencyString()
            val totalString = total.toCurrencyString()

            // LESSON: Passing a lambda to a higher-order function
            val perPerson = splitBill(total, splitCount) { amount ->
                amount.toCurrencyString()   // using extension function inside lambda
            }

            result = """
                Tip: $tipString
                Total: $totalString
                Per person ($splitCount): $perPerson
            """.trimIndent()
        }) {
            Text("Calculate")
        }

        Spacer(modifier = Modifier.height(16.dp))
        Text(text = result, fontSize = 18.sp)
    }
}
```

**What you learned:**
- ✅ Functions with default parameters
- ✅ Named arguments
- ✅ Single-expression functions
- ✅ Extension functions
- ✅ Higher-order functions & lambdas

---

## Step 3 — Collections & Data Classes

### Concepts to Learn
- `List`, `MutableList`, `Map`, `Set`
- Collection operations: `filter`, `map`, `sortedBy`, `groupBy`, `find`
- `data class` (auto-generates `equals`, `toString`, `copy`)
- Destructuring declarations
- `enum class`

### 📱 Example App: "Student Grade Tracker"

```kotlin
package com.example.gradetracker

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

// =====================================================
// LESSON: Enum class — predefined set of constants
// =====================================================
enum class Subject(val emoji: String) {
    MATH("📐"),
    SCIENCE("🔬"),
    ENGLISH("📚"),
    HISTORY("🏛️"),
    ART("🎨")
}

// =====================================================
// LESSON: Data class — auto-generates toString, equals, copy, hashCode
// =====================================================
data class Student(
    val id: Int,
    val name: String,
    val subject: Subject,
    val grade: Double
) {
    // LESSON: Computed property
    val letterGrade: String
        get() = when {
            grade >= 90 -> "A"
            grade >= 80 -> "B"
            grade >= 70 -> "C"
            grade >= 60 -> "D"
            else -> "F"
        }

    val isPassing: Boolean get() = grade >= 60
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { GradeTrackerScreen() } }
    }
}

@Composable
fun GradeTrackerScreen() {
    var nameInput by remember { mutableStateOf("") }
    var gradeInput by remember { mutableStateOf("") }
    var selectedSubject by remember { mutableStateOf(Subject.MATH) }
    var filterPassing by remember { mutableStateOf(false) }

    // LESSON: MutableList with mutableStateListOf for Compose reactivity
    val students = remember { mutableStateListOf<Student>() }

    // Pre-populate with sample data
    LaunchedEffect(Unit) {
        students.addAll(
            listOf(
                Student(1, "Alice", Subject.MATH, 95.0),
                Student(2, "Bob", Subject.SCIENCE, 72.0),
                Student(3, "Charlie", Subject.ENGLISH, 58.0),
                Student(4, "Diana", Subject.MATH, 88.0),
                Student(5, "Eve", Subject.HISTORY, 45.0),
                Student(6, "Frank", Subject.ART, 91.0),
            )
        )
    }

    // =====================================================
    // LESSON: Collection operations — filter, map, sortedBy, etc.
    // =====================================================
    val displayedStudents = students
        .let { list ->
            if (filterPassing) list.filter { it.isPassing }  // LESSON: filter
            else list
        }
        .sortedByDescending { it.grade }                     // LESSON: sortedBy

    // LESSON: map — transform each element
    val averageGrade = if (students.isNotEmpty()) {
        students.map { it.grade }.average()                  // LESSON: map + average
    } else 0.0

    // LESSON: groupBy — group elements by key
    val gradesBySubject: Map<Subject, List<Student>> = students.groupBy { it.subject }

    // LESSON: find — find first match
    val topStudent: Student? = students.maxByOrNull { it.grade }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text("📊 Grade Tracker", fontSize = 24.sp)
        Spacer(Modifier.height(8.dp))

        // Stats using collection operations
        Text("Average: ${"%.1f".format(averageGrade)} | " +
             "Top: ${topStudent?.name ?: "N/A"} | " +  // LESSON: safe call ?.
             "Total: ${students.size}")

        // Subject dropdown (simplified as buttons)
        Row(horizontalArrangement = Arrangement.spacedBy(4.dp)) {
            // LESSON: Enum.values() — iterate over all enum values
            Subject.values().forEach { subject ->
                FilterChip(
                    selected = selectedSubject == subject,
                    onClick = { selectedSubject = subject },
                    label = { Text("${subject.emoji}") }
                )
            }
        }

        // Add student row
        Row(verticalAlignment = Alignment.CenterVertically) {
            OutlinedTextField(
                value = nameInput,
                onValueChange = { nameInput = it },
                label = { Text("Name") },
                modifier = Modifier.weight(1f)
            )
            Spacer(Modifier.width(8.dp))
            OutlinedTextField(
                value = gradeInput,
                onValueChange = { gradeInput = it },
                label = { Text("Grade") },
                modifier = Modifier.width(80.dp)
            )
            Spacer(Modifier.width(8.dp))
            Button(onClick = {
                val grade = gradeInput.toDoubleOrNull()
                if (nameInput.isNotBlank() && grade != null) {
                    students.add(
                        Student(
                            id = students.size + 1,
                            name = nameInput,
                            subject = selectedSubject,
                            grade = grade
                        )
                    )
                    nameInput = ""
                    gradeInput = ""
                }
            }) { Text("+") }
        }

        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("Show passing only")
            Switch(checked = filterPassing, onCheckedChange = { filterPassing = it })
        }

        // Subject averages
        Text("Subject Averages:", fontSize = 14.sp, color = Color.Gray)
        // LESSON: iterating over Map entries
        gradesBySubject.forEach { (subject, subjectStudents) ->
            // LESSON: Destructuring (subject, subjectStudents) from Map.Entry
            val avg = subjectStudents.map { it.grade }.average()
            Text("  ${subject.emoji} ${subject.name}: ${"%.1f".format(avg)}")
        }

        Spacer(Modifier.height(8.dp))

        // Student list
        LazyColumn {
            items(displayedStudents) { student ->
                // LESSON: Destructuring a data class
                val (id, name, subject, grade) = student

                Card(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(vertical = 2.dp)
                ) {
                    Row(
                        modifier = Modifier
                            .padding(12.dp)
                            .fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween
                    ) {
                        Text("${subject.emoji} $name")
                        Text(
                            "$grade (${student.letterGrade})",
                            color = if (student.isPassing) Color.Green
                                    else Color.Red
                        )
                    }
                }
            }
        }
    }
}
```

**What you learned:**
- ✅ `data class` with computed properties
- ✅ `enum class` with properties
- ✅ `filter`, `map`, `sortedBy`, `groupBy`, `find`, `maxByOrNull`
- ✅ Destructuring declarations
- ✅ Nullable safe calls `?.`

---

## Step 4 — OOP: Classes, Inheritance, Interfaces

### Concepts to Learn
- Classes with primary/secondary constructors
- Inheritance with `open` classes
- `abstract` classes
- Interfaces
- `sealed class` / `sealed interface`
- `object` (singleton) and `companion object`

### 📱 Example App: "Shape Calculator"

```kotlin
package com.example.shapecalculator

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.DrawScope
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlin.math.PI
import kotlin.math.sqrt

// =====================================================
// LESSON: Interface — contract that classes must follow
// =====================================================
interface Drawable {
    fun draw(drawScope: DrawScope, topLeft: Offset, size: Float)
}

// =====================================================
// LESSON: Sealed class — restricted hierarchy (great for state)
// All subclasses must be defined in the same file
// =====================================================
sealed class Shape(
    val name: String,
    val color: Color
) : Drawable {

    // LESSON: Abstract — subclasses MUST implement these
    abstract fun area(): Double
    abstract fun perimeter(): Double

    // LESSON: Open — subclasses CAN override (but don't have to)
    open fun description(): String = "$name: area=${"%.2f".format(area())}"

    // =====================================================
    // LESSON: Data class inheriting from sealed class
    // =====================================================
    data class Circle(val radius: Double) : Shape("Circle", Color.Red) {
        override fun area(): Double = PI * radius * radius
        override fun perimeter(): Double = 2 * PI * radius

        override fun draw(drawScope: DrawScope, topLeft: Offset, size: Float) {
            drawScope.drawCircle(
                color = color,
                radius = size / 2,
                center = Offset(topLeft.x + size / 2, topLeft.y + size / 2)
            )
        }
    }

    data class Rectangle(
        val width: Double,
        val height: Double
    ) : Shape("Rectangle", Color.Blue) {
        override fun area(): Double = width * height
        override fun perimeter(): Double = 2 * (width + height)

        // LESSON: Overriding the open function
        override fun description(): String =
            "${super.description()}, ratio=${"%.2f".format(width / height)}"

        override fun draw(drawScope: DrawScope, topLeft: Offset, size: Float) {
            val ratio = (width / height).toFloat()
            drawScope.drawRect(
                color = color,
                topLeft = topLeft,
                size = Size(size * ratio.coerceIn(0.5f, 1.5f), size)
            )
        }
    }

    data class Triangle(
        val base: Double,
        val height: Double
    ) : Shape("Triangle", Color.Green) {
        override fun area(): Double = 0.5 * base * height

        override fun perimeter(): Double {
            val side = sqrt(((base / 2) * (base / 2)) + (height * height))
            return base + 2 * side
        }

        override fun draw(drawScope: DrawScope, topLeft: Offset, size: Float) {
            val path = androidx.compose.ui.graphics.Path().apply {
                moveTo(topLeft.x + size / 2, topLeft.y)
                lineTo(topLeft.x + size, topLeft.y + size)
                lineTo(topLeft.x, topLeft.y + size)
                close()
            }
            drawScope.drawPath(path, color)
        }
    }

    // =====================================================
    // LESSON: Companion object — static-like members
    // =====================================================
    companion object {
        fun allShapeNames(): List<String> = listOf("Circle", "Rectangle", "Triangle")

        fun createDefault(type: String): Shape = when (type) {
            "Circle" -> Circle(5.0)
            "Rectangle" -> Rectangle(4.0, 6.0)
            "Triangle" -> Triangle(3.0, 4.0)
            else -> Circle(1.0)
        }
    }
}

// =====================================================
// LESSON: Object declaration — Singleton
// =====================================================
object ShapeAnalyzer {
    fun findLargest(shapes: List<Shape>): Shape? = shapes.maxByOrNull { it.area() }
    fun totalArea(shapes: List<Shape>): Double = shapes.sumOf { it.area() }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { ShapeCalculatorScreen() } }
    }
}

@Composable
fun ShapeCalculatorScreen() {
    val shapes = remember {
        mutableStateListOf<Shape>(
            Shape.Circle(5.0),
            Shape.Rectangle(4.0, 6.0),
            Shape.Triangle(3.0, 4.0)
        )
    }
    var selectedType by remember { mutableStateOf("Circle") }
    var param1 by remember { mutableStateOf("5") }
    var param2 by remember { mutableStateOf("") }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text("📐 Shape Calculator", fontSize = 24.sp)
        Spacer(Modifier.height(8.dp))

        // Shape type selector using companion object
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Shape.allShapeNames().forEach { name ->
                FilterChip(
                    selected = selectedType == name,
                    onClick = { selectedType = name },
                    label = { Text(name) }
                )
            }
        }

        Row(verticalAlignment = Alignment.CenterVertically) {
            OutlinedTextField(
                value = param1,
                onValueChange = { param1 = it },
                label = {
                    Text(
                        when (selectedType) {
                            "Circle" -> "Radius"
                            "Rectangle" -> "Width"
                            else -> "Base"
                        }
                    )
                },
                modifier = Modifier.weight(1f)
            )
            if (selectedType != "Circle") {
                Spacer(Modifier.width(8.dp))
                OutlinedTextField(
                    value = param2,
                    onValueChange = { param2 = it },
                    label = { Text("Height") },
                    modifier = Modifier.weight(1f)
                )
            }
            Spacer(Modifier.width(8.dp))
            Button(onClick = {
                val p1 = param1.toDoubleOrNull() ?: return@Button
                val p2 = param2.toDoubleOrNull() ?: 0.0
                val newShape = when (selectedType) {
                    "Circle" -> Shape.Circle(p1)
                    "Rectangle" -> Shape.Rectangle(p1, p2)
                    "Triangle" -> Shape.Triangle(p1, p2)
                    else -> return@Button
                }
                shapes.add(newShape)
            }) { Text("Add") }
        }

        Spacer(Modifier.height(8.dp))

        // LESSON: Using Singleton object
        val largest = ShapeAnalyzer.findLargest(shapes)
        val totalArea = ShapeAnalyzer.totalArea(shapes)
        Text("Total area: ${"%.2f".format(totalArea)}")
        Text("Largest: ${largest?.description() ?: "None"}")

        // Draw shapes
        Canvas(
            modifier = Modifier
                .fillMaxWidth()
                .height(120.dp)
        ) {
            shapes.forEachIndexed { index, shape ->
                // LESSON: Polymorphism — each shape draws itself
                shape.draw(
                    drawScope = this,
                    topLeft = Offset(index * 100f + 10f, 10f),
                    size = 80f
                )
            }
        }

        // Shape list
        shapes.forEach { shape ->
            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 2.dp)
            ) {
                Row(
                    modifier = Modifier.padding(12.dp),
                    horizontalArrangement = Arrangement.SpaceBetween,
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Column {
                        // LESSON: when on sealed class — compiler checks all branches
                        val details = when (shape) {
                            is Shape.Circle    -> "r=${shape.radius}"
                            is Shape.Rectangle -> "${shape.width}×${shape.height}"
                            is Shape.Triangle  -> "b=${shape.base}, h=${shape.height}"
                            // No 'else' needed! Sealed class = exhaustive
                        }
                        Text("${shape.name}: $details")
                        Text(
                            "Area: ${"%.2f".format(shape.area())} | " +
                            "Perimeter: ${"%.2f".format(shape.perimeter())}",
                            fontSize = 12.sp, color = Color.Gray
                        )
                    }
                }
            }
        }
    }
}
```

**What you learned:**
- ✅ Sealed classes (exhaustive when)
- ✅ Inheritance & abstract classes
- ✅ Interfaces (`Drawable`)
- ✅ Companion objects (static-like)
- ✅ Object declarations (Singleton)
- ✅ Polymorphism in action

---

## Step 5 — Coroutines & Async

### Concepts to Learn
- `suspend` functions
- `CoroutineScope`, `launch`, `async`/`await`
- `Dispatchers.IO`, `Dispatchers.Main`
- `Flow` basics
- `delay` vs Thread.sleep
- Structured concurrency

### 📱 Example App: "Multi-Task Downloader Simulator"

```kotlin
package com.example.coroutinedemo

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

// =====================================================
// LESSON: Data class for download task state
// =====================================================
data class DownloadTask(
    val id: Int,
    val fileName: String,
    val totalSize: Int,
    val downloadedSize: Int = 0,
    val status: Status = Status.PENDING
) {
    enum class Status { PENDING, DOWNLOADING, COMPLETED, FAILED }
    val progress: Float get() = downloadedSize.toFloat() / totalSize
}

// =====================================================
// LESSON: Suspend function — can only be called from
//         a coroutine or another suspend function
// =====================================================
suspend fun simulateDownload(
    task: DownloadTask,
    onProgress: (Int) -> Unit
): Boolean {
    val chunkSize = task.totalSize / 10
    for (i in 1..10) {
        // LESSON: delay is a suspend function (non-blocking)
        // Unlike Thread.sleep, it doesn't block the thread
        delay((100L..500L).random())

        // Simulate random failure (10% chance)
        if ((1..100).random() <= 10 && i > 3) {
            return false
        }
        onProgress(chunkSize * i)
    }
    return true
}

// =====================================================
// LESSON: Flow — cold asynchronous stream of values
// =====================================================
fun tickerFlow(intervalMs: Long): Flow<Int> = flow {
    var count = 0
    while (true) {
        emit(count++)          // LESSON: emit sends value to collector
        delay(intervalMs)
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { DownloaderScreen() } }
    }
}

@OptIn(ExperimentalCoroutinesApi::class)
@Composable
fun DownloaderScreen() {
    val tasks = remember {
        mutableStateListOf(
            DownloadTask(1, "photo.jpg", 1000),
            DownloadTask(2, "video.mp4", 5000),
            DownloadTask(3, "document.pdf", 800),
            DownloadTask(4, "music.mp3", 3000),
        )
    }
    var isDownloading by remember { mutableStateOf(false) }
    var elapsedSeconds by remember { mutableIntStateOf(0) }
    var logMessages by remember { mutableStateOf(listOf<String>()) }

    // =====================================================
    // LESSON: Collecting a Flow in Compose
    // =====================================================
    LaunchedEffect(isDownloading) {
        if (isDownloading) {
            tickerFlow(1000L)
                .collect { tick ->     // LESSON: collect — terminal flow operator
                    elapsedSeconds = tick
                }
        }
    }

    // LESSON: Remember coroutine scope for launching coroutines
    val scope = rememberCoroutineScope()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text("⬇️ Download Manager", fontSize = 24.sp)
        Text("Elapsed: ${elapsedSeconds}s", color = Color.Gray)

        Spacer(Modifier.height(8.dp))

        Button(
            onClick = {
                if (isDownloading) return@Button
                isDownloading = true
                logMessages = listOf("Starting downloads...")

                // =====================================================
                // LESSON: launch — start a new coroutine (fire-and-forget)
                // =====================================================
                scope.launch {
                    // =====================================================
                    // LESSON: async/await — start coroutine that returns value
                    //         They run CONCURRENTLY (in parallel)
                    // =====================================================
                    val deferreds = tasks.mapIndexed { index, task ->
                        async(Dispatchers.IO) {  // LESSON: Dispatchers.IO for I/O work
                            // Update status to DOWNLOADING
                            tasks[index] = task.copy(status = DownloadTask.Status.DOWNLOADING)

                            val success = simulateDownload(task) { downloaded ->
                                // Update on Main thread
                                tasks[index] = tasks[index].copy(downloadedSize = downloaded)
                            }

                            // Update final status
                            tasks[index] = tasks[index].copy(
                                status = if (success) DownloadTask.Status.COMPLETED
                                else DownloadTask.Status.FAILED,
                                downloadedSize = if (success) task.totalSize
                                else tasks[index].downloadedSize
                            )

                            logMessages = logMessages + "${task.fileName}: ${if (success) "✅" else "❌"}"
                            success
                        }
                    }

                    // LESSON: awaitAll waits for ALL async coroutines to finish
                    val results = deferreds.awaitAll()
                    val successCount = results.count { it }
                    logMessages = logMessages + "Done! $successCount/${results.size} succeeded"
                    isDownloading = false
                }
            },
            enabled = !isDownloading
        ) {
            Text(if (isDownloading) "Downloading..." else "Start All Downloads")
        }

        Button(onClick = {
            // Reset all tasks
            val resetTasks = tasks.map {
                it.copy(downloadedSize = 0, status = DownloadTask.Status.PENDING)
            }
            tasks.clear()
            tasks.addAll(resetTasks)
            logMessages = emptyList()
            elapsedSeconds = 0
        }) {
            Text("Reset")
        }

        Spacer(Modifier.height(12.dp))

        // Task progress list
        tasks.forEach { task ->
            Column(modifier = Modifier.padding(vertical = 4.dp)) {
                Row(
                    Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.SpaceBetween
                ) {
                    Text(task.fileName)
                    Text(
                        when (task.status) {
                            DownloadTask.Status.PENDING -> "⏳"
                            DownloadTask.Status.DOWNLOADING -> "${(task.progress * 100).toInt()}%"
                            DownloadTask.Status.COMPLETED -> "✅"
                            DownloadTask.Status.FAILED -> "❌"
                        }
                    )
                }
                LinearProgressIndicator(
                    progress = { task.progress },
                    modifier = Modifier.fillMaxWidth(),
                    color = when (task.status) {
                        DownloadTask.Status.FAILED -> Color.Red
                        DownloadTask.Status.COMPLETED -> Color.Green
                        else -> MaterialTheme.colorScheme.primary
                    },
                )
            }
        }

        Spacer(Modifier.height(12.dp))
        Text("Log:", fontWeight = androidx.compose.ui.text.font.FontWeight.Bold)
        logMessages.forEach { msg -> Text("• $msg", fontSize = 12.sp) }
    }
}
```

**What you learned:**
- ✅ `suspend` functions
- ✅ `launch` (fire-and-forget) vs `async`/`await` (returns value)
- ✅ `Dispatchers.IO` for background work
- ✅ `Flow` and `collect`
- ✅ `delay` (non-blocking)
- ✅ Structured concurrency

---

# PHASE 2: JETPACK COMPOSE CORE

---

## Step 6 — Compose Fundamentals & Layouts

### Concepts to Learn
- `@Composable` functions
- `Column`, `Row`, `Box`
- `Modifier` system (padding, size, background, clickable)
- `Spacer`, `Arrangement`, `Alignment`
- Recomposition & state (`remember`, `mutableStateOf`)
- `LazyColumn`, `LazyRow` for lists

### 📱 Example App: "Personal Dashboard"

```kotlin
package com.example.dashboard

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

data class QuickAction(val icon: ImageVector, val label: String, val color: Color)
data class ActivityItem(val title: String, val subtitle: String, val time: String)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                DashboardScreen()
            }
        }
    }
}

@Composable
fun DashboardScreen() {
    // LESSON: remember + mutableStateOf — survive recomposition
    var greeting by remember { mutableStateOf("Good Morning") }
    var tasksDone by remember { mutableIntStateOf(5) }
    val totalTasks = 12

    val quickActions = remember {
        listOf(
            QuickAction(Icons.Default.Email, "Mail", Color(0xFF4CAF50)),
            QuickAction(Icons.Default.DateRange, "Calendar", Color(0xFF2196F3)),
            QuickAction(Icons.Default.Person, "Contacts", Color(0xFFFF9800)),
            QuickAction(Icons.Default.Settings, "Settings", Color(0xFF9C27B0)),
            QuickAction(Icons.Default.ShoppingCart, "Shop", Color(0xFFE91E63)),
        )
    }

    val activities = remember {
        listOf(
            ActivityItem("Team Meeting", "Zoom call with design team", "9:00 AM"),
            ActivityItem("Code Review", "Review PR #342", "11:00 AM"),
            ActivityItem("Lunch Break", "Team lunch at cafeteria", "12:30 PM"),
            ActivityItem("Sprint Planning", "Q2 sprint planning", "2:00 PM"),
            ActivityItem("Gym", "Leg day 🏋️", "6:00 PM"),
        )
    }

    // =====================================================
    // LESSON: LazyColumn — only renders visible items (efficient)
    // =====================================================
    LazyColumn(
        modifier = Modifier
            .fillMaxSize()
            .background(MaterialTheme.colorScheme.background),
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        // =====================================================
        // LESSON: item { } for single items in LazyColumn
        // =====================================================
        item {
            GreetingSection(greeting, tasksDone, totalTasks)
        }

        item {
            ProgressCard(tasksDone, totalTasks) {
                if (tasksDone < totalTasks) tasksDone++
            }
        }

        item {
            Text(
                "Quick Actions",
                fontSize = 18.sp,
                fontWeight = FontWeight.Bold
            )
        }

        item {
            // LESSON: LazyRow — horizontal scrollable list
            LazyRow(
                horizontalArrangement = Arrangement.spacedBy(12.dp)
            ) {
                items(quickActions) { action ->
                    QuickActionCard(action)
                }
            }
        }

        item {
            Text(
                "Today's Schedule",
                fontSize = 18.sp,
                fontWeight = FontWeight.Bold
            )
        }

        // =====================================================
        // LESSON: items() for lists in LazyColumn
        // =====================================================
        items(activities) { activity ->
            ActivityCard(activity)
        }
    }
}

// =====================================================
// LESSON: Extracting composables — smaller reusable functions
// =====================================================
@Composable
fun GreetingSection(greeting: String, done: Int, total: Int) {
    // LESSON: Row — horizontal layout
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.SpaceBetween,
        verticalAlignment = Alignment.CenterVertically
    ) {
        // LESSON: Column — vertical layout
        Column {
            Text(greeting, fontSize = 14.sp, color = Color.Gray)
            Text("Alex Johnson", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        }

        // LESSON: Box — stack layout (Z-axis)
        Box(
            modifier = Modifier
                .size(50.dp)
                .clip(CircleShape)  // LESSON: Modifier.clip for shape clipping
                .background(MaterialTheme.colorScheme.primary),
            contentAlignment = Alignment.Center  // center children in Box
        ) {
            Text(
                "AJ",
                color = Color.White,
                fontWeight = FontWeight.Bold
            )
        }
    }
}

@Composable
fun ProgressCard(done: Int, total: Int, onCompleteTask: () -> Unit) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.cardColors(
            containerColor = Color.Transparent
        )
    ) {
        // LESSON: Modifier.background with Brush for gradient
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .background(
                    Brush.horizontalGradient(
                        colors = listOf(Color(0xFF667eea), Color(0xFF764ba2))
                    ),
                    shape = RoundedCornerShape(16.dp)
                )
                .padding(20.dp)
        ) {
            Column {
                Text("Today's Progress", color = Color.White, fontSize = 16.sp)
                Spacer(Modifier.height(8.dp))

                // LESSON: Modifier chaining — order matters!
                LinearProgressIndicator(
                    progress = { done.toFloat() / total },
                    modifier = Modifier
                        .fillMaxWidth()     // first: take full width
                        .height(8.dp)       // then: set height
                        .clip(RoundedCornerShape(4.dp)),  // then: round corners
                    color = Color.White,
                    trackColor = Color.White.copy(alpha = 0.3f),
                )

                Spacer(Modifier.height(8.dp))

                Row(
                    Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.SpaceBetween,
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text("$done / $total tasks", color = Color.White)
                    // LESSON: Modifier.clickable for click handling
                    Button(
                        onClick = onCompleteTask,
                        colors = ButtonDefaults.buttonColors(
                            containerColor = Color.White.copy(alpha = 0.2f)
                        )
                    ) {
                        Text("Complete Next", color = Color.White)
                    }
                }
            }
        }
    }
}

@Composable
fun QuickActionCard(action: QuickAction) {
    Column(
        horizontalAlignment = Alignment.CenterHorizontally,
        modifier = Modifier
            .clip(RoundedCornerShape(12.dp))
            .clickable { /* handle click */ }
            .padding(8.dp)
    ) {
        Box(
            modifier = Modifier
                .size(56.dp)
                .clip(RoundedCornerShape(16.dp))
                .background(action.color.copy(alpha = 0.1f)),
            contentAlignment = Alignment.Center
        ) {
            Icon(
                action.icon,
                contentDescription = action.label,
                tint = action.color,
                modifier = Modifier.size(28.dp)
            )
        }
        Spacer(Modifier.height(4.dp))
        Text(action.label, fontSize = 12.sp)
    }
}

@Composable
fun ActivityCard(activity: ActivityItem) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        shape = RoundedCornerShape(12.dp)
    ) {
        Row(
            modifier = Modifier
                .padding(16.dp)
                .fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier
                    .size(4.dp, 40.dp)
                    .background(
                        MaterialTheme.colorScheme.primary,
                        RoundedCornerShape(2.dp)
                    )
            )
            Spacer(Modifier.width(12.dp))
            Column(modifier = Modifier.weight(1f)) {
                Text(activity.title, fontWeight = FontWeight.Medium)
                Text(activity.subtitle, fontSize = 12.sp, color = Color.Gray)
            }
            Text(activity.time, fontSize = 12.sp, color = Color.Gray)
        }
    }
}
```

**What you learned:**
- ✅ `Column`, `Row`, `Box` layouts
- ✅ `Modifier` chaining (order matters!)
- ✅ `LazyColumn` + `LazyRow` for efficient lists
- ✅ `remember` + `mutableStateOf`
- ✅ Extracting composable functions
- ✅ Gradients, shapes, clipping

---

## Step 7 — State Management & Architecture

### Concepts to Learn
- Unidirectional Data Flow (UDF)
- `ViewModel` + `StateFlow`/`MutableStateFlow`
- UI State as a single data class
- Events / User Actions
- State hoisting
- `collectAsState()` in Compose

### 📱 Example App: "Shopping List" with MVVM

```kotlin
// =====================================================
// FILE: ShoppingItem.kt — Domain Model
// =====================================================
package com.example.shoppinglist.model

import java.util.UUID

data class ShoppingItem(
    val id: String = UUID.randomUUID().toString(),
    val name: String,
    val quantity: Int = 1,
    val isChecked: Boolean = false,
    val category: Category = Category.OTHER
) {
    enum class Category(val emoji: String) {
        FRUITS("🍎"), VEGETABLES("🥕"), DAIRY("🧀"),
        MEAT("🥩"), BAKERY("🍞"), OTHER("📦")
    }
}

// =====================================================
// FILE: ShoppingListState.kt — UI State (single source of truth)
// =====================================================
package com.example.shoppinglist.ui

import com.example.shoppinglist.model.ShoppingItem

// LESSON: UI State as a single immutable data class
// This is the ONLY thing the UI reads from
data class ShoppingListState(
    val items: List<ShoppingItem> = emptyList(),
    val inputName: String = "",
    val inputQuantity: String = "1",
    val selectedCategory: ShoppingItem.Category = ShoppingItem.Category.OTHER,
    val filterCategory: ShoppingItem.Category? = null,  // null = show all
    val sortByChecked: Boolean = true,
    val isAddDialogVisible: Boolean = false
) {
    // LESSON: Derived state — computed from existing state
    val filteredItems: List<ShoppingItem>
        get() {
            val filtered = if (filterCategory != null) {
                items.filter { it.category == filterCategory }
            } else items

            return if (sortByChecked) {
                filtered.sortedBy { it.isChecked }   // unchecked first
            } else filtered
        }

    val checkedCount: Int get() = items.count { it.isChecked }
    val totalCount: Int get() = items.size
    val progress: Float get() = if (totalCount == 0) 0f else checkedCount.toFloat() / totalCount
}

// =====================================================
// FILE: ShoppingListEvent.kt — User Actions
// =====================================================
package com.example.shoppinglist.ui

import com.example.shoppinglist.model.ShoppingItem

// LESSON: Sealed interface for type-safe events
// Represents every action a user can take
sealed interface ShoppingListEvent {
    data class UpdateName(val name: String) : ShoppingListEvent
    data class UpdateQuantity(val quantity: String) : ShoppingListEvent
    data class SelectCategory(val category: ShoppingItem.Category) : ShoppingListEvent
    data class FilterByCategory(val category: ShoppingItem.Category?) : ShoppingListEvent
    data class ToggleItem(val id: String) : ShoppingListEvent
    data class DeleteItem(val id: String) : ShoppingListEvent
    data object AddItem : ShoppingListEvent
    data object ToggleAddDialog : ShoppingListEvent
    data object ClearChecked : ShoppingListEvent
}

// =====================================================
// FILE: ShoppingListViewModel.kt — Logic Layer
// =====================================================
package com.example.shoppinglist.ui

import androidx.lifecycle.ViewModel
import com.example.shoppinglist.model.ShoppingItem
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update

// LESSON: ViewModel survives configuration changes (screen rotation)
class ShoppingListViewModel : ViewModel() {

    // LESSON: MutableStateFlow — mutable inside ViewModel
    private val _state = MutableStateFlow(ShoppingListState())

    // LESSON: StateFlow — read-only exposed to UI
    val state: StateFlow<ShoppingListState> = _state.asStateFlow()

    init {
        // Pre-populate with sample data
        _state.update { currentState ->
            currentState.copy(
                items = listOf(
                    ShoppingItem(name = "Apples", quantity = 6, category = ShoppingItem.Category.FRUITS),
                    ShoppingItem(name = "Milk", quantity = 2, category = ShoppingItem.Category.DAIRY),
                    ShoppingItem(name = "Bread", quantity = 1, category = ShoppingItem.Category.BAKERY),
                    ShoppingItem(name = "Chicken", quantity = 1, category = ShoppingItem.Category.MEAT),
                )
            )
        }
    }

    // LESSON: Single entry point for all events — clear, predictable
    fun onEvent(event: ShoppingListEvent) {
        when (event) {
            is ShoppingListEvent.UpdateName -> {
                _state.update { it.copy(inputName = event.name) }
            }

            is ShoppingListEvent.UpdateQuantity -> {
                _state.update { it.copy(inputQuantity = event.quantity) }
            }

            is ShoppingListEvent.SelectCategory -> {
                _state.update { it.copy(selectedCategory = event.category) }
            }

            is ShoppingListEvent.FilterByCategory -> {
                _state.update { it.copy(filterCategory = event.category) }
            }

            is ShoppingListEvent.ToggleItem -> {
                _state.update { state ->
                    state.copy(
                        items = state.items.map { item ->
                            if (item.id == event.id) item.copy(isChecked = !item.isChecked)
                            else item
                        }
                    )
                }
            }

            is ShoppingListEvent.DeleteItem -> {
                _state.update { state ->
                    state.copy(items = state.items.filter { it.id != event.id })
                }
            }

            ShoppingListEvent.AddItem -> {
                val currentState = _state.value
                val name = currentState.inputName.trim()
                if (name.isBlank()) return

                val newItem = ShoppingItem(
                    name = name,
                    quantity = currentState.inputQuantity.toIntOrNull() ?: 1,
                    category = currentState.selectedCategory
                )

                _state.update {
                    it.copy(
                        items = it.items + newItem,
                        inputName = "",
                        inputQuantity = "1",
                        isAddDialogVisible = false
                    )
                }
            }

            ShoppingListEvent.ToggleAddDialog -> {
                _state.update { it.copy(isAddDialogVisible = !it.isAddDialogVisible) }
            }

            ShoppingListEvent.ClearChecked -> {
                _state.update { state ->
                    state.copy(items = state.items.filter { !it.isChecked })
                }
            }
        }
    }
}

// =====================================================
// FILE: ShoppingListScreen.kt — UI Layer
// =====================================================
package com.example.shoppinglist.ui

import androidx.compose.animation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextDecoration
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.shoppinglist.model.ShoppingItem

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ShoppingListScreen(
    // LESSON: Get ViewModel instance — survives config changes
    viewModel: ShoppingListViewModel = viewModel()
) {
    // LESSON: collectAsState — converts StateFlow to Compose State
    val state by viewModel.state.collectAsState()

    // Helper to dispatch events
    val onEvent = viewModel::onEvent

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("🛒 Shopping List") },
                actions = {
                    if (state.checkedCount > 0) {
                        IconButton(onClick = { onEvent(ShoppingListEvent.ClearChecked) }) {
                            Icon(Icons.Default.Delete, "Clear checked")
                        }
                    }
                }
            )
        },
        floatingActionButton = {
            FloatingActionButton(
                onClick = { onEvent(ShoppingListEvent.ToggleAddDialog) }
            ) {
                Icon(Icons.Default.Add, "Add item")
            }
        }
    ) { padding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
                .padding(horizontal = 16.dp)
        ) {
            // Progress indicator
            Text("${state.checkedCount}/${state.totalCount} items checked")
            LinearProgressIndicator(
                progress = { state.progress },
                modifier = Modifier.fillMaxWidth()
            )

            Spacer(Modifier.height(8.dp))

            // Category filter chips
            LazyRow(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                item {
                    FilterChip(
                        selected = state.filterCategory == null,
                        onClick = { onEvent(ShoppingListEvent.FilterByCategory(null)) },
                        label = { Text("All") }
                    )
                }
                items(ShoppingItem.Category.entries.toList()) { category ->
                    FilterChip(
                        selected = state.filterCategory == category,
                        onClick = { onEvent(ShoppingListEvent.FilterByCategory(category)) },
                        label = { Text("${category.emoji} ${category.name}") }
                    )
                }
            }

            Spacer(Modifier.height(8.dp))

            // Items list
            LazyColumn(
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                items(
                    items = state.filteredItems,
                    key = { it.id }   // LESSON: key for efficient recomposition
                ) { item ->
                    ShoppingItemCard(
                        item = item,
                        onToggle = { onEvent(ShoppingListEvent.ToggleItem(item.id)) },
                        onDelete = { onEvent(ShoppingListEvent.DeleteItem(item.id)) }
                    )
                }
            }
        }
    }

    // Add Dialog
    if (state.isAddDialogVisible) {
        AddItemDialog(
            name = state.inputName,
            quantity = state.inputQuantity,
            selectedCategory = state.selectedCategory,
            onNameChange = { onEvent(ShoppingListEvent.UpdateName(it)) },
            onQuantityChange = { onEvent(ShoppingListEvent.UpdateQuantity(it)) },
            onCategorySelect = { onEvent(ShoppingListEvent.SelectCategory(it)) },
            onAdd = { onEvent(ShoppingListEvent.AddItem) },
            onDismiss = { onEvent(ShoppingListEvent.ToggleAddDialog) }
        )
    }
}

// LESSON: State hoisting — this composable receives state and emits events
// It doesn't know WHERE the data comes from (ViewModel, preview, test)
@Composable
fun ShoppingItemCard(
    item: ShoppingItem,
    onToggle: () -> Unit,
    onDelete: () -> Unit
) {
    Card(modifier = Modifier.fillMaxWidth()) {
        Row(
            modifier = Modifier
                .padding(12.dp)
                .fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Checkbox(checked = item.isChecked, onCheckedChange = { onToggle() })
            Spacer(Modifier.width(8.dp))
            Text(item.category.emoji, fontSize = 20.sp)
            Spacer(Modifier.width(8.dp))
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    item.name,
                    textDecoration = if (item.isChecked) TextDecoration.LineThrough
                                     else TextDecoration.None
                )
                Text("Qty: ${item.quantity}", fontSize = 12.sp)
            }
            IconButton(onClick = onDelete) {
                Icon(Icons.Default.Close, "Delete")
            }
        }
    }
}

@Composable
fun AddItemDialog(
    name: String,
    quantity: String,
    selectedCategory: ShoppingItem.Category,
    onNameChange: (String) -> Unit,
    onQuantityChange: (String) -> Unit,
    onCategorySelect: (ShoppingItem.Category) -> Unit,
    onAdd: () -> Unit,
    onDismiss: () -> Unit
) {
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Add Item") },
        text = {
            Column {
                OutlinedTextField(
                    value = name,
                    onValueChange = onNameChange,
                    label = { Text("Item name") },
                    modifier = Modifier.fillMaxWidth()
                )
                Spacer(Modifier.height(8.dp))
                OutlinedTextField(
                    value = quantity,
                    onValueChange = onQuantityChange,
                    label = { Text("Quantity") },
                    modifier = Modifier.fillMaxWidth()
                )
                Spacer(Modifier.height(8.dp))
                Text("Category:", fontSize = 14.sp)
                LazyRow(horizontalArrangement = Arrangement.spacedBy(4.dp)) {
                    items(ShoppingItem.Category.entries.toList()) { cat ->
                        FilterChip(
                            selected = selectedCategory == cat,
                            onClick = { onCategorySelect(cat) },
                            label = { Text(cat.emoji) }
                        )
                    }
                }
            }
        },
        confirmButton = {
            Button(onClick = onAdd, enabled = name.isNotBlank()) { Text("Add") }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) { Text("Cancel") }
        }
    )
}

// =====================================================
// FILE: MainActivity.kt
// =====================================================
package com.example.shoppinglist

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import com.example.shoppinglist.ui.ShoppingListScreen

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                ShoppingListScreen()
            }
        }
    }
}
```

**Architecture Diagram:**
```
┌─────────────────────────────────────────────────┐
│  UI Layer (Compose)                             │
│  ShoppingListScreen                             │
│  ┌──────────────┐     ┌──────────────────────┐  │
│  │ Reads State   │     │ Sends Events         │  │
│  │ state.items   │     │ onEvent(ToggleItem)  │  │
│  │ state.progress│     │ onEvent(AddItem)     │  │
│  └──────┬───────┘     └──────────┬───────────┘  │
│         │ collectAsState()       │               │
├─────────┼────────────────────────┼───────────────┤
│  ViewModel Layer                 │               │
│  ┌──────┴───────┐     ┌─────────┴────────────┐  │
│  │ StateFlow     │     │ onEvent(event)       │  │
│  │ _state        │◄────│  when(event) {       │  │
│  │  .update {}   │     │    is Toggle -> ...  │  │
│  └───────────────┘     │    is Add -> ...     │  │
│                        │  }                   │  │
│                        └──────────────────────┘  │
└─────────────────────────────────────────────────┘
```

**What you learned:**
- ✅ ViewModel + StateFlow
- ✅ Single UI State data class
- ✅ Sealed interface for events
- ✅ Unidirectional data flow
- ✅ `collectAsState()`
- ✅ State hoisting

---

# PHASE 3: NAVIGATION & MULTI-SCREEN APPS

---

## Step 8 — Jetpack Navigation in Compose

### Concepts to Learn
- `NavHost`, `NavController`
- Routes as strings / type-safe routes
- Passing arguments between screens
- Back stack management
- Bottom navigation bar

### 📱 Example App: "Recipe Book" with Bottom Navigation

```kotlin
// build.gradle dependencies needed:
// implementation("androidx.navigation:navigation-compose:2.7.7")

package com.example.recipebook

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.grid.GridCells
import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
import androidx.compose.foundation.lazy.grid.items
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.navigation.NavController
import androidx.navigation.NavType
import androidx.navigation.compose.*
import androidx.navigation.navArgument

// =====================================================
// LESSON: Define Routes — each screen has a unique route
// =====================================================
object Routes {
    const val HOME = "home"
    const val FAVORITES = "favorites"
    const val PROFILE = "profile"
    // LESSON: Route with argument placeholder
    const val RECIPE_DETAIL = "recipe/{recipeId}"

    // Helper to build detail route with actual ID
    fun recipeDetail(recipeId: Int) = "recipe/$recipeId"
}

// Bottom nav items
data class BottomNavItem(
    val route: String,
    val label: String,
    val icon: ImageVector
)

val bottomNavItems = listOf(
    BottomNavItem(Routes.HOME, "Home", Icons.Default.Home),
    BottomNavItem(Routes.FAVORITES, "Favorites", Icons.Default.Favorite),
    BottomNavItem(Routes.PROFILE, "Profile", Icons.Default.Person),
)

// Recipe data
data class Recipe(
    val id: Int,
    val title: String,
    val emoji: String,
    val time: String,
    val difficulty: String,
    val ingredients: List<String>,
    val steps: List<String>,
    val isFavorite: Boolean = false
)

val sampleRecipes = listOf(
    Recipe(1, "Pasta Carbonara", "🍝", "30 min", "Medium",
        listOf("Spaghetti", "Eggs", "Bacon", "Parmesan"),
        listOf("Boil pasta", "Fry bacon", "Mix eggs and cheese", "Combine all")),
    Recipe(2, "Caesar Salad", "🥗", "15 min", "Easy",
        listOf("Romaine lettuce", "Croutons", "Caesar dressing", "Parmesan"),
        listOf("Wash lettuce", "Make dressing", "Toss together", "Top with croutons")),
    Recipe(3, "Beef Burger", "🍔", "25 min", "Easy",
        listOf("Ground beef", "Buns", "Lettuce", "Tomato", "Cheese"),
        listOf("Form patties", "Grill 4 min per side", "Toast buns", "Assemble")),
    Recipe(4, "Sushi Roll", "🍣", "45 min", "Hard",
        listOf("Sushi rice", "Nori", "Salmon", "Avocado", "Cucumber"),
        listOf("Cook rice", "Place nori on mat", "Spread rice", "Add fillings", "Roll tight")),
    Recipe(5, "Chocolate Cake", "🎂", "60 min", "Medium",
        listOf("Flour", "Cocoa", "Sugar", "Eggs", "Butter"),
        listOf("Mix dry ingredients", "Mix wet ingredients", "Combine", "Bake at 350°F for 35 min")),
    Recipe(6, "Tacos", "🌮", "20 min", "Easy",
        listOf("Tortillas", "Ground beef", "Salsa", "Cheese", "Lettuce"),
        listOf("Cook meat", "Warm tortillas", "Assemble", "Add toppings")),
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                RecipeApp()
            }
        }
    }
}

@Composable
fun RecipeApp() {
    // LESSON: rememberNavController — manages navigation state
    val navController = rememberNavController()

    // LESSON: Track current route for bottom nav highlighting
    val currentBackStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = currentBackStackEntry?.destination?.route

    Scaffold(
        bottomBar = {
            // Only show bottom nav on main screens (not detail)
            if (currentRoute in bottomNavItems.map { it.route }) {
                NavigationBar {
                    bottomNavItems.forEach { item ->
                        NavigationBarItem(
                            icon = { Icon(item.icon, item.label) },
                            label = { Text(item.label) },
                            selected = currentRoute == item.route,
                            onClick = {
                                // LESSON: Navigate with back stack management
                                navController.navigate(item.route) {
                                    // Pop up to start to avoid building up back stack
                                    popUpTo(Routes.HOME) { saveState = true }
                                    launchSingleTop = true   // avoid duplicate
                                    restoreState = true      // restore previous state
                                }
                            }
                        )
                    }
                }
            }
        }
    ) { padding ->
        // =====================================================
        // LESSON: NavHost — container for navigation graph
        // =====================================================
        NavHost(
            navController = navController,
            startDestination = Routes.HOME,
            modifier = Modifier.padding(padding)
        ) {
            // LESSON: composable() — define a screen for a route
            composable(Routes.HOME) {
                HomeScreen(navController)
            }

            composable(Routes.FAVORITES) {
                FavoritesScreen(navController)
            }

            composable(Routes.PROFILE) {
                ProfileScreen()
            }

            // =====================================================
            // LESSON: Route with arguments
            // =====================================================
            composable(
                route = Routes.RECIPE_DETAIL,
                arguments = listOf(
                    navArgument("recipeId") {
                        type = NavType.IntType   // specify argument type
                    }
                )
            ) { backStackEntry ->
                // LESSON: Extract argument from backStackEntry
                val recipeId = backStackEntry.arguments?.getInt("recipeId") ?: 0
                RecipeDetailScreen(recipeId, navController)
            }
        }
    }
}

@Composable
fun HomeScreen(navController: NavController) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("🍽️ Recipe Book", fontSize = 28.sp, fontWeight = FontWeight.Bold)
        Spacer(Modifier.height(16.dp))

        LazyVerticalGrid(
            columns = GridCells.Fixed(2),
            horizontalArrangement = Arrangement.spacedBy(12.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            items(sampleRecipes) { recipe ->
                RecipeCard(recipe) {
                    // LESSON: Navigate with argument
                    navController.navigate(Routes.recipeDetail(recipe.id))
                }
            }
        }
    }
}

@Composable
fun RecipeCard(recipe: Recipe, onClick: () -> Unit) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick)   // navigate on click
    ) {
        Column(
            modifier = Modifier.padding(16.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(recipe.emoji, fontSize = 40.sp)
            Text(recipe.title, fontWeight = FontWeight.Bold, fontSize = 14.sp)
            Text("${recipe.time} • ${recipe.difficulty}", fontSize = 12.sp)
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RecipeDetailScreen(recipeId: Int, navController: NavController) {
    val recipe = sampleRecipes.find { it.id == recipeId }

    if (recipe == null) {
        Text("Recipe not found")
        return
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(recipe.title) },
                navigationIcon = {
                    IconButton(
                        // LESSON: Navigate back
                        onClick = { navController.popBackStack() }
                    ) {
                        Icon(Icons.Default.ArrowBack, "Back")
                    }
                }
            )
        }
    ) { padding ->
        LazyColumn(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            item {
                Text(recipe.emoji, fontSize = 80.sp,
                    modifier = Modifier.fillMaxWidth(),
                    textAlign = androidx.compose.ui.text.style.TextAlign.Center)
            }

            item {
                Row(horizontalArrangement = Arrangement.spacedBy(16.dp)) {
                    AssistChip(onClick = {}, label = { Text("⏱ ${recipe.time}") })
                    AssistChip(onClick = {}, label = { Text("📊 ${recipe.difficulty}") })
                }
            }

            item {
                Text("Ingredients", fontSize = 20.sp, fontWeight = FontWeight.Bold)
            }

            items(recipe.ingredients) { ingredient ->
                Text("• $ingredient")
            }

            item {
                Text("Steps", fontSize = 20.sp, fontWeight = FontWeight.Bold)
            }

            items(recipe.steps.size) { index ->
                Text("${index + 1}. ${recipe.steps[index]}")
            }
        }
    }
}

@Composable
fun FavoritesScreen(navController: NavController) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("❤️ Favorites", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        Spacer(Modifier.height(8.dp))
        Text("Your favorite recipes will appear here")
    }
}

@Composable
fun ProfileScreen() {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("👤 Profile", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        Spacer(Modifier.height(16.dp))
        Text("Chef Level: Beginner 🌟")
        Text("Recipes Cooked: 12")
    }
}
```

**What you learned:**
- ✅ `NavHost`, `NavController`, `rememberNavController`
- ✅ Route definitions and navigation
- ✅ Passing arguments via routes
- ✅ Bottom navigation with `NavigationBar`
- ✅ Back stack management (`popUpTo`, `launchSingleTop`)
- ✅ `popBackStack()` to go back

---

# PHASE 4: DATA PERSISTENCE

---

## Step 9 — Room Database (Local Storage)

### Concepts to Learn
- Room `@Entity`, `@Dao`, `@Database`
- CRUD operations
- Flow-based reactive queries
- Repository pattern
- Dependency injection basics (manual)

### 📱 Example App: "Notes App" with Room Database

```kotlin
// build.gradle dependencies:
// implementation("androidx.room:room-runtime:2.6.1")
// implementation("androidx.room:room-ktx:2.6.1")
// ksp("androidx.room:room-compiler:2.6.1")

// =====================================================
// FILE: Note.kt — Entity (database table)
// =====================================================
package com.example.notesapp.data

import androidx.room.Entity
import androidx.room.PrimaryKey

// LESSON: @Entity — this class = database table
@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true)  // auto-increment ID
    val id: Int = 0,
    val title: String,
    val content: String,
    val timestamp: Long = System.currentTimeMillis(),
    val color: Int = 0,              // color index
    val isPinned: Boolean = false
)

// =====================================================
// FILE: NoteDao.kt — Data Access Object (database operations)
// =====================================================
package com.example.notesapp.data

import androidx.room.*
import kotlinx.coroutines.flow.Flow

// LESSON: @Dao — interface that defines database operations
@Dao
interface NoteDao {

    // LESSON: Flow return type = reactive, auto-updates when data changes
    @Query("SELECT * FROM notes ORDER BY isPinned DESC, timestamp DESC")
    fun getAllNotes(): Flow<List<Note>>

    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun getNoteById(id: Int): Note?

    @Query("SELECT * FROM notes WHERE title LIKE '%' || :query || '%' OR content LIKE '%' || :query || '%'")
    fun searchNotes(query: String): Flow<List<Note>>

    // LESSON: @Insert with conflict strategy
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertNote(note: Note)

    @Update
    suspend fun updateNote(note: Note)

    @Delete
    suspend fun deleteNote(note: Note)

    @Query("DELETE FROM notes WHERE id IN (:ids)")
    suspend fun deleteNotesByIds(ids: List<Int>)
}

// =====================================================
// FILE: NoteDatabase.kt — Database definition
// =====================================================
package com.example.notesapp.data

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

// LESSON: @Database — ties Entity and Dao together
@Database(entities = [Note::class], version = 1, exportSchema = false)
abstract class NoteDatabase : RoomDatabase() {

    abstract fun noteDao(): NoteDao

    // LESSON: Singleton pattern for database instance
    companion object {
        @Volatile
        private var INSTANCE: NoteDatabase? = null

        fun getDatabase(context: Context): NoteDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    NoteDatabase::class.java,
                    "notes_database"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}

// =====================================================
// FILE: NoteRepository.kt — Repository (single source of truth)
// =====================================================
package com.example.notesapp.data

import kotlinx.coroutines.flow.Flow

// LESSON: Repository — abstracts data source from ViewModel
// Tomorrow you could swap Room for an API without changing ViewModel
class NoteRepository(private val noteDao: NoteDao) {

    fun getAllNotes(): Flow<List<Note>> = noteDao.getAllNotes()

    fun searchNotes(query: String): Flow<List<Note>> = noteDao.searchNotes(query)

    suspend fun getNoteById(id: Int): Note? = noteDao.getNoteById(id)

    suspend fun insert(note: Note) = noteDao.insertNote(note)

    suspend fun update(note: Note) = noteDao.updateNote(note)

    suspend fun delete(note: Note) = noteDao.deleteNote(note)
}

// =====================================================
// FILE: NotesViewModel.kt
// =====================================================
package com.example.notesapp.ui

import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.viewModelScope
import com.example.notesapp.data.Note
import com.example.notesapp.data.NoteRepository
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch

data class NotesUiState(
    val notes: List<Note> = emptyList(),
    val searchQuery: String = "",
    val isLoading: Boolean = true
)

@OptIn(ExperimentalCoroutinesApi::class)
class NotesViewModel(private val repository: NoteRepository) : ViewModel() {

    private val _searchQuery = MutableStateFlow("")

    // LESSON: flatMapLatest — when search query changes,
    //         cancel previous search and start new one
    val uiState: StateFlow<NotesUiState> = _searchQuery
        .flatMapLatest { query ->
            if (query.isBlank()) repository.getAllNotes()
            else repository.searchNotes(query)
        }
        .map { notes ->
            NotesUiState(
                notes = notes,
                searchQuery = _searchQuery.value,
                isLoading = false
            )
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = NotesUiState()
        )

    fun onSearchQueryChange(query: String) {
        _searchQuery.value = query
    }

    fun addNote(title: String, content: String, colorIndex: Int) {
        viewModelScope.launch {
            repository.insert(
                Note(title = title, content = content, color = colorIndex)
            )
        }
    }

    fun deleteNote(note: Note) {
        viewModelScope.launch { repository.delete(note) }
    }

    fun togglePin(note: Note) {
        viewModelScope.launch {
            repository.update(note.copy(isPinned = !note.isPinned))
        }
    }

    // LESSON: Factory for ViewModel with dependencies
    class Factory(private val repository: NoteRepository) : ViewModelProvider.Factory {
        @Suppress("UNCHECKED_CAST")
        override fun <T : ViewModel> create(modelClass: Class<T>): T {
            return NotesViewModel(repository) as T
        }
    }
}

// =====================================================
// FILE: NotesScreen.kt — UI
// =====================================================
package com.example.notesapp.ui

import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.staggeredgrid.LazyVerticalStaggeredGrid
import androidx.compose.foundation.lazy.staggeredgrid.StaggeredGridCells
import androidx.compose.foundation.lazy.staggeredgrid.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.example.notesapp.data.Note
import java.text.SimpleDateFormat
import java.util.*

val noteColors = listOf(
    Color(0xFFFFFFFF), Color(0xFFF28B82), Color(0xFFFBBC04),
    Color(0xFFFFF475), Color(0xFFCCFF90), Color(0xFFA7FFEB),
    Color(0xFFCBF0F8), Color(0xFFD7AEFB), Color(0xFFFDCFE8),
)

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun NotesScreen(viewModel: NotesViewModel) {
    val state by viewModel.uiState.collectAsState()
    var showAddDialog by remember { mutableStateOf(false) }

    Scaffold(
        topBar = {
            TopAppBar(title = { Text("📝 My Notes") })
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { showAddDialog = true }) {
                Icon(Icons.Default.Add, "Add note")
            }
        }
    ) { padding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
                .padding(horizontal = 12.dp)
        ) {
            // Search bar
            OutlinedTextField(
                value = state.searchQuery,
                onValueChange = { viewModel.onSearchQueryChange(it) },
                label = { Text("Search notes...") },
                leadingIcon = { Icon(Icons.Default.Search, "Search") },
                modifier = Modifier.fillMaxWidth()
            )

            Spacer(Modifier.height(12.dp))

            // Staggered grid of notes
            LazyVerticalStaggeredGrid(
                columns = StaggeredGridCells.Fixed(2),
                horizontalArrangement = Arrangement.spacedBy(8.dp),
                verticalItemSpacing = 8.dp
            ) {
                items(state.notes, key = { it.id }) { note ->
                    NoteCard(
                        note = note,
                        onDelete = { viewModel.deleteNote(note) },
                        onTogglePin = { viewModel.togglePin(note) }
                    )
                }
            }
        }
    }

    if (showAddDialog) {
        AddNoteDialog(
            onDismiss = { showAddDialog = false },
            onAdd = { title, content, color ->
                viewModel.addNote(title, content, color)
                showAddDialog = false
            }
        )
    }
}

@Composable
fun NoteCard(note: Note, onDelete: () -> Unit, onTogglePin: () -> Unit) {
    val bgColor = noteColors.getOrElse(note.color) { noteColors[0] }
    val dateFormat = SimpleDateFormat("MMM dd", Locale.getDefault())

    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(containerColor = bgColor),
        shape = RoundedCornerShape(12.dp)
    ) {
        Column(modifier = Modifier.padding(12.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween
            ) {
                if (note.isPinned) Text("📌", fontSize = 14.sp)
                Text(dateFormat.format(Date(note.timestamp)), fontSize = 10.sp)
            }

            if (note.title.isNotBlank()) {
                Text(note.title, fontWeight = FontWeight.Bold, fontSize = 16.sp)
            }

            if (note.content.isNotBlank()) {
                Spacer(Modifier.height(4.dp))
                Text(
                    note.content,
                    fontSize = 14.sp,
                    maxLines = 6
                )
            }

            Spacer(Modifier.height(8.dp))

            Row {
                IconButton(onClick = onTogglePin, modifier = Modifier.size(24.dp)) {
                    Icon(
                        if (note.isPinned) Icons.Default.Star else Icons.Default.Star,
                        "Pin",
                        modifier = Modifier.size(16.dp)
                    )
                }
                IconButton(onClick = onDelete, modifier = Modifier.size(24.dp)) {
                    Icon(Icons.Default.Delete, "Delete", modifier = Modifier.size(16.dp))
                }
            }
        }
    }
}

@Composable
fun AddNoteDialog(onDismiss: () -> Unit, onAdd: (String, String, Int) -> Unit) {
    var title by remember { mutableStateOf("") }
    var content by remember { mutableStateOf("") }
    var selectedColor by remember { mutableIntStateOf(0) }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("New Note") },
        text = {
            Column {
                OutlinedTextField(
                    value = title,
                    onValueChange = { title = it },
                    label = { Text("Title") },
                    modifier = Modifier.fillMaxWidth()
                )
                Spacer(Modifier.height(8.dp))
                OutlinedTextField(
                    value = content,
                    onValueChange = { content = it },
                    label = { Text("Content") },
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(120.dp),
                    maxLines = 5
                )
                Spacer(Modifier.height(8.dp))
                Text("Color:")
                Row(horizontalArrangement = Arrangement.spacedBy(4.dp)) {
                    noteColors.forEachIndexed { index, color ->
                        Box(
                            modifier = Modifier
                                .size(30.dp)
                                .clip(RoundedCornerShape(6.dp))
                                .background(color)
                                .clickable { selectedColor = index }
                                .then(
                                    if (selectedColor == index)
                                        Modifier.background(
                                            Color.Black.copy(alpha = 0.2f),
                                            RoundedCornerShape(6.dp)
                                        )
                                    else Modifier
                                )
                        )
                    }
                }
            }
        },
        confirmButton = {
            Button(
                onClick = { onAdd(title, content, selectedColor) },
                enabled = title.isNotBlank() || content.isNotBlank()
            ) { Text("Save") }
        },
        dismissButton = { TextButton(onClick = onDismiss) { Text("Cancel") } }
    )
}

// =====================================================
// FILE: MainActivity.kt
// =====================================================
package com.example.notesapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.notesapp.data.NoteDatabase
import com.example.notesapp.data.NoteRepository
import com.example.notesapp.ui.NotesScreen
import com.example.notesapp.ui.NotesViewModel

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // LESSON: Manual dependency injection
        val database = NoteDatabase.getDatabase(applicationContext)
        val repository = NoteRepository(database.noteDao())

        setContent {
            MaterialTheme {
                val viewModel: NotesViewModel = viewModel(
                    factory = NotesViewModel.Factory(repository)
                )
                NotesScreen(viewModel)
            }
        }
    }
}
```

**What you learned:**
- ✅ Room `@Entity`, `@Dao`, `@Database`
- ✅ CRUD operations (Insert, Query, Update, Delete)
- ✅ `Flow` for reactive database queries
- ✅ Repository pattern
- ✅ ViewModel Factory for dependency injection
- ✅ `flatMapLatest` for search

---

# PHASE 5: NETWORKING

---

## Step 10 — REST API with Retrofit & Kotlin Serialization

### Concepts to Learn
- Retrofit setup
- API interface with `@GET`, `@POST`, `@Path`, `@Query`
- Kotlin Serialization (or Gson/Moshi)
- Error handling with `Result`
- Loading/Success/Error states
- Displaying remote data

### 📱 Example App: "GitHub User Search"

```kotlin
// build.gradle dependencies:
// implementation("com.squareup.retrofit2:retrofit:2.9.0")
// implementation("com.squareup.retrofit2:converter-gson:2.9.0")
// implementation("io.coil-kt:coil-compose:2.6.0")  // for image loading
// Add to AndroidManifest.xml: <uses-permission android:name="android.permission.INTERNET" />

// =====================================================
// FILE: GitHubModels.kt — API Response Models
// =====================================================
package com.example.githubsearch.data

import com.google.gson.annotations.SerializedName

// LESSON: Data classes mapping to JSON response
data class SearchResponse(
    @SerializedName("total_count") val totalCount: Int,
    val items: List<GitHubUser>
)

data class GitHubUser(
    val id: Int,
    val login: String,                    // username
    @SerializedName("avatar_url") val avatarUrl: String,
    @SerializedName("html_url") val htmlUrl: String,
    val type: String                      // "User" or "Organization"
)

data class UserDetail(
    val login: String,
    val name: String?,
    @SerializedName("avatar_url") val avatarUrl: String,
    val bio: String?,
    @SerializedName("public_repos") val publicRepos: Int,
    val followers: Int,
    val following: Int,
    val company: String?,
    val location: String?,
    @SerializedName("html_url") val htmlUrl: String
)

// =====================================================
// FILE: GitHubApi.kt — Retrofit API Interface
// =====================================================
package com.example.githubsearch.data

import retrofit2.http.GET
import retrofit2.http.Path
import retrofit2.http.Query

// LESSON: Interface — Retrofit generates the implementation
interface GitHubApi {

    // LESSON: @GET — HTTP GET request
    // @Query — adds ?q=value&per_page=value to URL
    @GET("search/users")
    suspend fun searchUsers(
        @Query("q") query: String,
        @Query("per_page") perPage: Int = 20
    ): SearchResponse

    // LESSON: @Path — replaces {username} in URL
    @GET("users/{username}")
    suspend fun getUserDetail(
        @Path("username") username: String
    ): UserDetail

    companion object {
        const val BASE_URL = "https://api.github.com/"
    }
}

// =====================================================
// FILE: RetrofitInstance.kt — Singleton API client
// =====================================================
package com.example.githubsearch.data

import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory

// LESSON: Object = singleton
object RetrofitInstance {
    // LESSON: lazy = created only when first accessed
    val api: GitHubApi by lazy {
        Retrofit.Builder()
            .baseUrl(GitHubApi.BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(GitHubApi::class.java)
    }
}

// =====================================================
// FILE: GitHubRepository.kt
// =====================================================
package com.example.githubsearch.data

class GitHubRepository(private val api: GitHubApi = RetrofitInstance.api) {

    // LESSON: Result type for success/failure handling
    suspend fun searchUsers(query: String): Result<List<GitHubUser>> {
        return try {
            val response = api.searchUsers(query)
            Result.success(response.items)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    suspend fun getUserDetail(username: String): Result<UserDetail> {
        return try {
            val user = api.getUserDetail(username)
            Result.success(user)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}

// =====================================================
// FILE: SearchViewModel.kt
// =====================================================
package com.example.githubsearch.ui

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.githubsearch.data.*
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

// LESSON: Sealed interface for screen state — Loading, Success, Error
sealed interface SearchUiState {
    data object Idle : SearchUiState
    data object Loading : SearchUiState
    data class Success(val users: List<GitHubUser>) : SearchUiState
    data class Error(val message: String) : SearchUiState
}

sealed interface DetailUiState {
    data object Loading : DetailUiState
    data class Success(val user: UserDetail) : DetailUiState
    data class Error(val message: String) : DetailUiState
}

class SearchViewModel(
    private val repository: GitHubRepository = GitHubRepository()
) : ViewModel() {

    private val _searchState = MutableStateFlow<SearchUiState>(SearchUiState.Idle)
    val searchState: StateFlow<SearchUiState> = _searchState.asStateFlow()

    private val _detailState = MutableStateFlow<DetailUiState>(DetailUiState.Loading)
    val detailState: StateFlow<DetailUiState> = _detailState.asStateFlow()

    private val _query = MutableStateFlow("")
    val query: StateFlow<String> = _query.asStateFlow()

    private var searchJob: Job? = null

    fun onQueryChange(newQuery: String) {
        _query.value = newQuery

        // LESSON: Debounce — wait before searching (don't search every keystroke)
        searchJob?.cancel()
        searchJob = viewModelScope.launch {
            delay(500)   // wait 500ms after user stops typing
            if (newQuery.length >= 2) {
                search(newQuery)
            }
        }
    }

    private fun search(query: String) {
        viewModelScope.launch {
            _searchState.value = SearchUiState.Loading

            // LESSON: fold — handle Result success/failure
            repository.searchUsers(query).fold(
                onSuccess = { users ->
                    _searchState.value = SearchUiState.Success(users)
                },
                onFailure = { error ->
                    _searchState.value = SearchUiState.Error(
                        error.message ?: "Unknown error"
                    )
                }
            )
        }
    }

    fun loadUserDetail(username: String) {
        viewModelScope.launch {
            _detailState.value = DetailUiState.Loading
            repository.getUserDetail(username).fold(
                onSuccess = { _detailState.value = DetailUiState.Success(it) },
                onFailure = { _detailState.value = DetailUiState.Error(it.message ?: "Error") }
            )
        }
    }
}

// =====================================================
// FILE: SearchScreen.kt
// =====================================================
package com.example.githubsearch.ui

import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Search
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import coil.compose.AsyncImage   // Coil for network images
import com.example.githubsearch.data.GitHubUser

@Composable
fun SearchScreen(
    viewModel: SearchViewModel,
    onUserClick: (String) -> Unit
) {
    val query by viewModel.query.collectAsState()
    val state by viewModel.searchState.collectAsState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text("🔍 GitHub Search", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        Spacer(Modifier.height(12.dp))

        OutlinedTextField(
            value = query,
            onValueChange = { viewModel.onQueryChange(it) },
            label = { Text("Search GitHub users") },
            leadingIcon = { Icon(Icons.Default.Search, "Search") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true
        )

        Spacer(Modifier.height(12.dp))

        // LESSON: Handle all states with when
        when (val currentState = state) {
            SearchUiState.Idle -> {
                Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    Text("Type to search for GitHub users")
                }
            }

            SearchUiState.Loading -> {
                Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    CircularProgressIndicator()
                }
            }

            is SearchUiState.Success -> {
                if (currentState.users.isEmpty()) {
                    Text("No users found")
                } else {
                    LazyColumn(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                        items(currentState.users, key = { it.id }) { user ->
                            UserCard(user) { onUserClick(user.login) }
                        }
                    }
                }
            }

            is SearchUiState.Error -> {
                Text("❌ Error: ${currentState.message}", color = MaterialTheme.colorScheme.error)
            }
        }
    }
}

@Composable
fun UserCard(user: GitHubUser, onClick: () -> Unit) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick)
    ) {
        Row(
            modifier = Modifier.padding(12.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            // LESSON: Coil AsyncImage for loading network images
            AsyncImage(
                model = user.avatarUrl,
                contentDescription = "Avatar",
                modifier = Modifier
                    .size(50.dp)
                    .clip(CircleShape)
            )
            Spacer(Modifier.width(12.dp))
            Column {
                Text(user.login, fontWeight = FontWeight.Bold)
                Text(user.type, fontSize = 12.sp)
            }
        }
    }
}

@Composable
fun UserDetailScreen(
    username: String,
    viewModel: SearchViewModel
) {
    val state by viewModel.detailState.collectAsState()

    LaunchedEffect(username) {
        viewModel.loadUserDetail(username)
    }

    when (val currentState = state) {
        DetailUiState.Loading -> {
            Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                CircularProgressIndicator()
            }
        }

        is DetailUiState.Success -> {
            val user = currentState.user
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(24.dp),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                AsyncImage(
                    model = user.avatarUrl,
                    contentDescription = "Avatar",
                    modifier = Modifier
                        .size(120.dp)
                        .clip(CircleShape)
                )
                Spacer(Modifier.height(16.dp))
                Text(user.name ?: user.login, fontSize = 24.sp, fontWeight = FontWeight.Bold)
                user.bio?.let { Text(it, fontSize = 14.sp) }
                user.location?.let { Text("📍 $it") }
                user.company?.let { Text("🏢 $it") }

                Spacer(Modifier.height(16.dp))

                Row(horizontalArrangement = Arrangement.spacedBy(24.dp)) {
                    StatItem("Repos", user.publicRepos)
                    StatItem("Followers", user.followers)
                    StatItem("Following", user.following)
                }
            }
        }

        is DetailUiState.Error -> {
            Text("Error: ${currentState.message}")
        }
    }
}

@Composable
fun StatItem(label: String, count: Int) {
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        Text("$count", fontSize = 20.sp, fontWeight = FontWeight.Bold)
        Text(label, fontSize = 12.sp)
    }
}
```

**What you learned:**
- ✅ Retrofit setup with `@GET`, `@Path`, `@Query`
- ✅ JSON to data class mapping
- ✅ `Result` type for error handling
- ✅ Loading/Success/Error sealed states
- ✅ Debounced search
- ✅ Coil for network images

---

# PHASE 6: DEPENDENCY INJECTION

---

## Step 11 — Hilt Dependency Injection

### Concepts to Learn
- Why DI matters
- `@HiltAndroidApp`, `@AndroidEntryPoint`
- `@Module`, `@Provides`, `@Singleton`
- `@Inject` constructor injection
- `@HiltViewModel`

### 📱 Example: Refactoring Notes App with Hilt

```kotlin
// build.gradle dependencies:
// implementation("com.google.dagger:hilt-android:2.51")
// ksp("com.google.dagger:hilt-android-compiler:2.51")
// implementation("androidx.hilt:hilt-navigation-compose:1.2.0")

// =====================================================
// FILE: NotesApplication.kt
// =====================================================
package com.example.notesapp

import android.app.Application
import dagger.hilt.android.HiltAndroidApp

// LESSON: @HiltAndroidApp — triggers Hilt code generation
// MUST be on your Application class
@HiltAndroidApp
class NotesApplication : Application()

// =====================================================
// FILE: DatabaseModule.kt — Hilt Module
// =====================================================
package com.example.notesapp.di

import android.content.Context
import com.example.notesapp.data.NoteDao
import com.example.notesapp.data.NoteDatabase
import com.example.notesapp.data.NoteRepository
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

// LESSON: @Module tells Hilt how to create instances
// @InstallIn(SingletonComponent::class) = lives as long as the app
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    // LESSON: @Provides — tells Hilt how to create this type
    // @Singleton — only one instance
    @Provides
    @Singleton
    fun provideDatabase(
        @ApplicationContext context: Context  // Hilt provides context automatically
    ): NoteDatabase {
        return NoteDatabase.getDatabase(context)
    }

    @Provides
    @Singleton
    fun provideNoteDao(database: NoteDatabase): NoteDao {
        return database.noteDao()
    }

    @Provides
    @Singleton
    fun provideRepository(noteDao: NoteDao): NoteRepository {
        return NoteRepository(noteDao)
    }
}

// =====================================================
// FILE: NotesViewModel.kt — With Hilt injection
// =====================================================
package com.example.notesapp.ui

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.notesapp.data.Note
import com.example.notesapp.data.NoteRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

// LESSON: @HiltViewModel — Hilt auto-injects dependencies
@HiltViewModel
class NotesViewModel @Inject constructor(
    private val repository: NoteRepository  // Hilt provides this!
) : ViewModel() {

    // ... same as before, but NO Factory needed!
    val notes = repository.getAllNotes()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    fun addNote(title: String, content: String) {
        viewModelScope.launch {
            repository.insert(Note(title = title, content = content))
        }
    }

    fun deleteNote(note: Note) {
        viewModelScope.launch { repository.delete(note) }
    }
}

// =====================================================
// FILE: MainActivity.kt — With Hilt
// =====================================================
package com.example.notesapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import androidx.hilt.navigation.compose.hiltViewModel
import com.example.notesapp.ui.NotesScreen
import com.example.notesapp.ui.NotesViewModel
import dagger.hilt.android.AndroidEntryPoint

// LESSON: @AndroidEntryPoint — enables injection in this Activity
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                // LESSON: hiltViewModel() — gets ViewModel with injected dependencies
                // No factory needed!
                val viewModel: NotesViewModel = hiltViewModel()
                NotesScreen(viewModel)
            }
        }
    }
}
```

**What you learned:**
- ✅ `@HiltAndroidApp`, `@AndroidEntryPoint`
- ✅ `@Module` + `@Provides` + `@Singleton`
- ✅ `@HiltViewModel` + `@Inject`
- ✅ `hiltViewModel()` in Compose
- ✅ No more manual ViewModel Factory!

---

# PHASE 7: ADVANCED COMPOSE

---

## Step 12 — Animations, Gestures & Custom Components

### Concepts to Learn
- `animateContentSize`, `AnimatedVisibility`
- `animateFloatAsState`, `animateColorAsState`
- `Crossfade`, `AnimatedContent`
- Gesture detection (drag, swipe)
- Custom drawing with `Canvas`
- Custom modifier

### 📱 Example App: "Habit Tracker" with Animations

```kotlin
package com.example.habittracker

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.animation.*
import androidx.compose.animation.core.*
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.background
import androidx.compose.foundation.gestures.detectHorizontalDragGestures
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.draw.scale
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlin.math.roundToInt

data class Habit(
    val id: Int,
    val name: String,
    val emoji: String,
    val color: Color,
    val daysCompleted: List<Boolean> = List(7) { false },
    val streak: Int = 0
) {
    val completionRate: Float
        get() = daysCompleted.count { it }.toFloat() / daysCompleted.size
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { HabitTrackerScreen() } }
    }
}

@Composable
fun HabitTrackerScreen() {
    val habits = remember {
        mutableStateListOf(
            Habit(1, "Exercise", "💪", Color(0xFFFF6B6B), streak = 5,
                daysCompleted = listOf(true, true, true, false, true, true, false)),
            Habit(2, "Read", "📖", Color(0xFF4ECDC4), streak = 12,
                daysCompleted = listOf(true, true, true, true, true, true, false)),
            Habit(3, "Meditate", "🧘", Color(0xFFFFE66D), streak = 3,
                daysCompleted = listOf(false, true, true, true, false, false, false)),
            Habit(4, "Water", "💧", Color(0xFF45B7D1), streak = 30,
                daysCompleted = listOf(true, true, true, true, true, true, true)),
        )
    }

    val overallProgress = habits.map { it.completionRate }.average().toFloat()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text("✨ Habit Tracker", fontSize = 28.sp, fontWeight = FontWeight.Bold)
        Spacer(Modifier.height(16.dp))

        // =====================================================
        // LESSON: Custom animated circular progress
        // =====================================================
        AnimatedCircularProgress(
            progress = overallProgress,
            modifier = Modifier
                .size(150.dp)
                .align(Alignment.CenterHorizontally)
        )

        Spacer(Modifier.height(16.dp))

        LazyColumn(verticalArrangement = Arrangement.spacedBy(12.dp)) {
            items(habits, key = { it.id }) { habit ->
                // LESSON: animateItemPlacement for smooth reordering
                SwipeableHabitCard(
                    habit = habit,
                    onToggleToday = {
                        val index = habits.indexOfFirst { it.id == habit.id }
                        if (index != -1) {
                            val updated = habit.daysCompleted.toMutableList()
                            updated[6] = !updated[6]
                            habits[index] = habit.copy(daysCompleted = updated)
                        }
                    },
                    onDelete = {
                        habits.removeIf { it.id == habit.id }
                    }
                )
            }
        }
    }
}

// =====================================================
// LESSON: Custom Canvas drawing with animation
// =====================================================
@Composable
fun AnimatedCircularProgress(progress: Float, modifier: Modifier = Modifier) {
    // LESSON: animateFloatAsState — animate a single float value
    val animatedProgress by animateFloatAsState(
        targetValue = progress,
        animationSpec = tween(
            durationMillis = 1000,
            easing = FastOutSlowInEasing
        ),
        label = "progress"
    )

    // LESSON: animateColorAsState
    val progressColor by animateColorAsState(
        targetValue = when {
            progress >= 0.8f -> Color(0xFF4CAF50)
            progress >= 0.5f -> Color(0xFFFF9800)
            else -> Color(0xFFF44336)
        },
        animationSpec = tween(500),
        label = "color"
    )

    // LESSON: infiniteRepeatable animation (pulse effect)
    val pulseScale by rememberInfiniteTransition(label = "pulse")
        .animateFloat(
            initialValue = 1f,
            targetValue = 1.05f,
            animationSpec = infiniteRepeatable(
                animation = tween(1000),
                repeatMode = RepeatMode.Reverse
            ),
            label = "pulseScale"
        )

    Box(
        modifier = modifier.scale(if (progress >= 1f) pulseScale else 1f),
        contentAlignment = Alignment.Center
    ) {
        // LESSON: Canvas — custom drawing
        Canvas(modifier = Modifier.fillMaxSize()) {
            val strokeWidth = 12.dp.toPx()
            val radius = (size.minDimension - strokeWidth) / 2

            // Background circle
            drawCircle(
                color = Color.LightGray.copy(alpha = 0.3f),
                radius = radius,
                style = Stroke(width = strokeWidth)
            )

            // Progress arc
            drawArc(
                color = progressColor,
                startAngle = -90f,
                sweepAngle = animatedProgress * 360f,
                useCenter = false,
                topLeft = Offset(strokeWidth / 2, strokeWidth / 2),
                size = Size(size.width - strokeWidth, size.height - strokeWidth),
                style = Stroke(width = strokeWidth, cap = StrokeCap.Round)
            )
        }

        // Center text
        Column(horizontalAlignment = Alignment.CenterHorizontally) {
            Text(
                "${(animatedProgress * 100).toInt()}%",
                fontSize = 28.sp,
                fontWeight = FontWeight.Bold
            )
            Text("Overall", fontSize = 12.sp, color = Color.Gray)
        }
    }
}

// =====================================================
// LESSON: Swipeable card with gesture detection
// =====================================================
@Composable
fun SwipeableHabitCard(
    habit: Habit,
    onToggleToday: () -> Unit,
    onDelete: () -> Unit
) {
    var offsetX by remember { mutableFloatStateOf(0f) }
    var isExpanded by remember { mutableStateOf(false) }
    val days = listOf("Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun")

    // LESSON: AnimatedVisibility — animate enter/exit
    Box {
        // Delete background revealed on swipe
        if (offsetX < -50f) {
            Box(
                modifier = Modifier
                    .matchParentSize()
                    .clip(RoundedCornerShape(16.dp))
                    .background(Color.Red)
                    .padding(end = 20.dp),
                contentAlignment = Alignment.CenterEnd
            ) {
                IconButton(onClick = onDelete) {
                    Icon(Icons.Default.Delete, "Delete", tint = Color.White)
                }
            }
        }

        Card(
            modifier = Modifier
                .fillMaxWidth()
                .offset { IntOffset(offsetX.roundToInt().coerceAtMost(0), 0) }
                // LESSON: Gesture detection — horizontal drag
                .pointerInput(Unit) {
                    detectHorizontalDragGestures(
                        onDragEnd = {
                            if (offsetX < -200f) {
                                onDelete()
                            }
                            offsetX = 0f  // snap back
                        },
                        onHorizontalDrag = { _, dragAmount ->
                            offsetX = (offsetX + dragAmount).coerceIn(-300f, 0f)
                        }
                    )
                },
            shape = RoundedCornerShape(16.dp)
        ) {
            Column(
                // LESSON: animateContentSize — smooth expand/collapse
                modifier = Modifier
                    .animateContentSize(
                        animationSpec = spring(
                            dampingRatio = Spring.DampingRatioMediumBouncy,
                            stiffness = Spring.StiffnessLow
                        )
                    )
                    .padding(16.dp)
            ) {
                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text(habit.emoji, fontSize = 28.sp)
                    Spacer(Modifier.width(12.dp))

                    Column(modifier = Modifier.weight(1f)) {
                        Text(habit.name, fontWeight = FontWeight.Bold)
                        Text("🔥 ${habit.streak} day streak", fontSize = 12.sp)
                    }

                    // Completion rate with animated color
                    val rateColor by animateColorAsState(
                        targetValue = habit.color,
                        label = "rate"
                    )
                    Text(
                        "${(habit.completionRate * 100).toInt()}%",
                        color = rateColor,
                        fontWeight = FontWeight.Bold
                    )

                    IconButton(onClick = { isExpanded = !isExpanded }) {
                        // LESSON: Crossfade between icons
                        Crossfade(targetState = isExpanded, label = "expand") { expanded ->
                            Icon(
                                if (expanded) Icons.Default.KeyboardArrowUp
                                else Icons.Default.KeyboardArrowDown,
                                "Expand"
                            )
                        }
                    }
                }

                // LESSON: AnimatedVisibility — expand/collapse section
                AnimatedVisibility(
                    visible = isExpanded,
                    enter = fadeIn() + expandVertically(),
                    exit = fadeOut() + shrinkVertically()
                ) {
                    Column {
                        Spacer(Modifier.height(12.dp))
                        Row(
                            modifier = Modifier.fillMaxWidth(),
                            horizontalArrangement = Arrangement.SpaceBetween
                        ) {
                            days.forEachIndexed { index, day ->
                                Column(
                                    horizontalAlignment = Alignment.CenterHorizontally
                                ) {
                                    Text(day, fontSize = 10.sp, color = Color.Gray)
                                    Spacer(Modifier.height(4.dp))

                                    val isCompleted = habit.daysCompleted[index]
                                    val isToday = index == 6

                                    Box(
                                        modifier = Modifier
                                            .size(32.dp)
                                            .clip(CircleShape)
                                            .background(
                                                when {
                                                    isCompleted -> habit.color
                                                    isToday -> habit.color.copy(alpha = 0.2f)
                                                    else -> Color.LightGray.copy(alpha = 0.3f)
                                                }
                                            ),
                                        contentAlignment = Alignment.Center
                                    ) {
                                        if (isCompleted) {
                                            Text("✓", color = Color.White, fontSize = 14.sp)
                                        }
                                    }
                                }
                            }
                        }

                        Spacer(Modifier.height(12.dp))
                        Button(
                            onClick = onToggleToday,
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text(
                                if (habit.daysCompleted.last()) "Undo Today"
                                else "Complete Today ✓"
                            )
                        }
                    }
                }
            }
        }
    }
}
```

**What you learned:**
- ✅ `animateFloatAsState`, `animateColorAsState`
- ✅ `AnimatedVisibility` (enter/exit transitions)
- ✅ `animateContentSize` (expand/collapse)
- ✅ `Crossfade`
- ✅ `infiniteRepeatable` (pulse animation)
- ✅ `Canvas` for custom drawing
- ✅ Gesture detection (`detectHorizontalDragGestures`)

---

# PHASE 8: TESTING

---

## Step 13 — Testing

### Concepts to Learn
- Unit tests (ViewModel logic)
- Compose UI tests
- Fake/mock dependencies
- `turbine` for Flow testing

```kotlin
// =====================================================
// FILE: ShoppingListViewModelTest.kt — Unit Test
// =====================================================
package com.example.shoppinglist

import com.example.shoppinglist.ui.*
import com.example.shoppinglist.model.ShoppingItem
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.test.*
import org.junit.After
import org.junit.Assert.*
import org.junit.Before
import org.junit.Test

@OptIn(ExperimentalCoroutinesApi::class)
class ShoppingListViewModelTest {

    private lateinit var viewModel: ShoppingListViewModel
    private val testDispatcher = UnconfinedTestDispatcher()

    @Before
    fun setup() {
        Dispatchers.setMain(testDispatcher)
        viewModel = ShoppingListViewModel()
    }

    @After
    fun tearDown() {
        Dispatchers.resetMain()
    }

    @Test
    fun `adding item increases list size`() {
        // Given
        val initialSize = viewModel.state.value.items.size

        // When
        viewModel.onEvent(ShoppingListEvent.UpdateName("Bananas"))
        viewModel.onEvent(ShoppingListEvent.AddItem)

        // Then
        assertEquals(initialSize + 1, viewModel.state.value.items.size)
        assertEquals("", viewModel.state.value.inputName) // input cleared
    }

    @Test
    fun `adding item with blank name does nothing`() {
        val initialSize = viewModel.state.value.items.size
        viewModel.onEvent(ShoppingListEvent.UpdateName("   "))
        viewModel.onEvent(ShoppingListEvent.AddItem)
        assertEquals(initialSize, viewModel.state.value.items.size)
    }

    @Test
    fun `toggling item changes isChecked`() {
        // Given: first item is unchecked
        val firstItem = viewModel.state.value.items.first()
        assertFalse(firstItem.isChecked)

        // When
        viewModel.onEvent(ShoppingListEvent.ToggleItem(firstItem.id))

        // Then
        val updatedItem = viewModel.state.value.items.find { it.id == firstItem.id }
        assertTrue(updatedItem!!.isChecked)
    }

    @Test
    fun `clear checked removes only checked items`() {
        // Given: toggle first item
        val firstItem = viewModel.state.value.items.first()
        viewModel.onEvent(ShoppingListEvent.ToggleItem(firstItem.id))
        val totalBefore = viewModel.state.value.items.size

        // When
        viewModel.onEvent(ShoppingListEvent.ClearChecked)

        // Then
        assertEquals(totalBefore - 1, viewModel.state.value.items.size)
        assertNull(viewModel.state.value.items.find { it.id == firstItem.id })
    }

    @Test
    fun `filter by category shows only matching items`() {
        viewModel.onEvent(ShoppingListEvent.FilterByCategory(ShoppingItem.Category.DAIRY))

        val filteredItems = viewModel.state.value.filteredItems
        assertTrue(filteredItems.all { it.category == ShoppingItem.Category.DAIRY })
    }

    @Test
    fun `progress calculation is correct`() {
        // Toggle all items
        viewModel.state.value.items.forEach { item ->
            viewModel.onEvent(ShoppingListEvent.ToggleItem(item.id))
        }
        assertEquals(1f, viewModel.state.value.progress)
    }
}

// =====================================================
// FILE: ShoppingListScreenTest.kt — Compose UI Test
// =====================================================
package com.example.shoppinglist

import androidx.compose.ui.test.*
import androidx.compose.ui.test.junit4.createComposeRule
import com.example.shoppinglist.ui.ShoppingListScreen
import org.junit.Rule
import org.junit.Test

class ShoppingListScreenTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun shopping_list_displays_title() {
        composeTestRule.setContent {
            ShoppingListScreen()
        }

        // LESSON: Find UI element and assert
        composeTestRule.onNodeWithText("🛒 Shopping List").assertExists()
    }

    @Test
    fun clicking_fab_shows_add_dialog() {
        composeTestRule.setContent {
            ShoppingListScreen()
        }

        // LESSON: Find by content description and click
        composeTestRule
            .onNodeWithContentDescription("Add item")
            .performClick()

        // Dialog should appear
        composeTestRule.onNodeWithText("Add Item").assertExists()
    }

    @Test
    fun adding_item_shows_in_list() {
        composeTestRule.setContent {
            ShoppingListScreen()
        }

        // Open dialog
        composeTestRule.onNodeWithContentDescription("Add item").performClick()

        // Type item name
        composeTestRule
            .onNodeWithText("Item name")
            .performTextInput("Oranges")

        // Click add
        composeTestRule.onNodeWithText("Add").performClick()

        // Verify item appears in list
        composeTestRule.onNodeWithText("Oranges").assertExists()
    }
}
```

**What you learned:**
- ✅ ViewModel unit tests
- ✅ Compose UI tests
- ✅ `assertExists()`, `performClick()`, `performTextInput()`
- ✅ Given/When/Then test pattern
- ✅ Testing coroutine dispatchers

---

# PHASE 9: PRODUCTION READY

---

## Step 14 — DataStore, WorkManager & Final Architecture

### Concepts to Learn
- DataStore Preferences (replacing SharedPreferences)
- WorkManager for background tasks
- Offline-first architecture
- Clean Architecture layers

### Quick Reference: DataStore

```kotlin
// =====================================================
// FILE: UserPreferences.kt — DataStore
// =====================================================
package com.example.app.data

import android.content.Context
import androidx.datastore.preferences.core.*
import androidx.datastore.preferences.preferencesDataStore
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

// LESSON: Extension property to create DataStore
val Context.dataStore by preferencesDataStore(name = "settings")

class UserPreferences(private val context: Context) {

    // LESSON: Define keys
    companion object {
        val DARK_MODE = booleanPreferencesKey("dark_mode")
        val USERNAME = stringPreferencesKey("username")
        val NOTIFICATION_ENABLED = booleanPreferencesKey("notifications")
    }

    // LESSON: Read as Flow (reactive)
    val darkMode: Flow<Boolean> = context.dataStore.data.map { prefs ->
        prefs[DARK_MODE] ?: false
    }

    val username: Flow<String> = context.dataStore.data.map { prefs ->
        prefs[USERNAME] ?: "Guest"
    }

    // LESSON: Write (suspend function)
    suspend fun setDarkMode(enabled: Boolean) {
        context.dataStore.edit { prefs ->
            prefs[DARK_MODE] = enabled
        }
    }

    suspend fun setUsername(name: String) {
        context.dataStore.edit { prefs ->
            prefs[USERNAME] = name
        }
    }
}
```

---

# 📋 COMPLETE ROADMAP SUMMARY

```
PHASE 1: KOTLIN FUNDAMENTALS (Weeks 1-3)
├── Step 1:  Variables, Types, Control Flow      → Age Calculator
├── Step 2:  Functions & Lambdas                 → Tip Calculator
├── Step 3:  Collections & Data Classes          → Grade Tracker
├── Step 4:  OOP: Classes, Inheritance           → Shape Calculator
└── Step 5:  Coroutines & Async                  → Download Manager

PHASE 2: COMPOSE CORE (Weeks 4-5)
├── Step 6:  Layouts, Modifiers, Lists           → Personal Dashboard
└── Step 7:  State Management (MVVM)             → Shopping List

PHASE 3: NAVIGATION (Week 6)
└── Step 8:  Multi-screen Navigation             → Recipe Book

PHASE 4: DATA PERSISTENCE (Week 7)
└── Step 9:  Room Database                       → Notes App

PHASE 5: NETWORKING (Week 8)
└── Step 10: Retrofit + API calls                → GitHub Search

PHASE 6: DI (Week 9)
└── Step 11: Hilt Dependency Injection           → Refactored Notes App

PHASE 7: ADVANCED COMPOSE (Weeks 10-11)
└── Step 12: Animations & Gestures              → Habit Tracker

PHASE 8: TESTING (Week 12)
└── Step 13: Unit + UI Tests                     → Test Shopping List

PHASE 9: PRODUCTION (Weeks 13-14)
└── Step 14: DataStore, WorkManager             → Settings & Background tasks
```

---

# 🎓 Capstone Project Idea

**Build a "Fitness Tracker App"** that combines everything:

| Feature | Concepts Used |
|---------|---------------|
| User profile screen | Navigation, DataStore |
| Workout logging | Room Database, CRUD |
| Exercise library from API | Retrofit, Loading states |
| Animated progress rings | Canvas, Animations |
| Daily reminders | WorkManager |
| Dark mode toggle | DataStore, State |
| Statistics charts | Custom Canvas drawing |
| Dependency injection | Hilt |
| Unit + UI tests | Testing |

---

> **Key Principle**: Each step builds on the previous one. Don't skip ahead — the example apps are designed so that each step teaches concepts you'll need in later steps. Build every app, break things, fix them, and modify them to make them your own.

---

## 👨‍💻 Developer

<div align="center">

**Atanu Biswas**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/atanucsejgec)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/atanu-biswas-58aa0b28b/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/atanubiswas7450/)

</div>

---

## 👥 Contributors

<div align="center">

[![Contributors](https://contrib.rocks/image?repo=atanucsejgec/Kotlin_Road_Map)](https://github.com/atanucsejgec/Kotlin_Road_Map/graphs/contributors)

</div>

---

## 📄 License

Released under the [MIT License](LICENSE).

---

<div align="center">

⭐ If this roadmap helps you learn, please star the repository! ⭐

[🚀 Start at Step 1](#phase-1-kotlin-fundamentals) • [💡 Suggest a Step](https://github.com/atanucsejgec/Kotlin_Road_Map/issues/new)

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,50:4285F4,100:3FB950&height=120&section=footer&animation=fadeIn" width="100%"/>
</p>
