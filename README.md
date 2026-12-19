# Geometry Shape Analyzer

A C++ console program that creates circles, rectangles and triangles, calculates their area and
perimeter, and lets you sort, search, delete and restore them. It is a small project for practising
object-oriented design: an abstract base class, inheritance and runtime polymorphism.

## Features

| Menu option | What it does |
|---|---|
| 1. Add any Shape | creates a circle, rectangle or triangle from typed dimensions |
| 2. Display All Shapes | prints each shape's type, area and perimeter |
| 3. Sort Shapes by Area | sorts from smallest to largest with `std::sort` |
| 4. Search Shape by Perimeter | finds shapes whose perimeter equals the value entered |
| 5. Delete Last Shape | removes the last shape in the list |
| 6. Undo Last Delete | restores the most recently deleted shape |
| 7. Exit | frees all shapes and closes the program |

## Design

```
Shape (abstract): displayShape(), Area(), Perimeter()
├── Circle      radius
├── Rectangle   length, breadth
└── Triangle    three sides, area from Heron's formula
```

- The menu works only with `Shape*` pointers, so display, sort and search need no shape-specific code.
- `Shape` has a virtual destructor, so deleting through a base pointer is safe.
- Deleted shapes move to a second `std::vector` used as a stack, which makes undo simple and allows
  several deletes to be undone in turn.

## Build and run

**Visual Studio 2022:** open `Geometry_Shape_Analyzer.sln` and press **Ctrl+F5**.

**g++ (C++11 or later):**

```bash
g++ -std=c++11 *.cpp -o shape_analyzer
./shape_analyzer
```

## Example

Output of "Display All Shapes" for a circle of radius 5 and a 4 × 6 rectangle:

```
Circle
Area: 78.5 | Perimeter: 31.4
Rectangle
Area: 24 | Perimeter: 20
```

## Known issues

- Dimensions are not checked: negative values and impossible triangles are accepted.
- Perimeter search needs an exact match, so decimal values may not be found.
- Pi is rounded to 3.14, so circle results are approximate.
