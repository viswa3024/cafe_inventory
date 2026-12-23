# Campus Cafe Inventory

A menu-driven Java console application for maintaining a small campus cafe inventory.

## Requirements

- Standard JDK (Java 8 or later)
- No external libraries
- The application uses only `java.util.Scanner` for input.

## Project structure

```text
cafe_inventory/
├── Product.java
├── Main.java
├── Warmup.java
├── README.md
└── output.txt
```

## How to compile and run

Open a terminal or command prompt and move into the project folder:

```bash
cd cafe_inventory
```

Compile all Java files:

```bash
javac Product.java Main.java Warmup.java
```

Run the warm-up program:

```bash
java Warmup
```

Run the inventory application:

```bash
java Main
```

The menu remains on the screen until option `0` is selected. The inventory can store up to 10 products during one run.

## Warmup.java: prediction and actual output

I predicted that the first line would be `7 5.0 -126`. The actual output is the same: casting `7.9` to `int` removes the decimal part, assigning the integer `5` to a `double` widens it to `5.0`, and casting `130` to a Java `byte` produces `-126` because the byte value wraps to its signed 8-bit representation. I also expected the switch to print only `Two`, but because there are no `break` statements, execution continues into case 3 and prints `Three` as well.

## Static variable totalProducts vs instance variable name

`totalProducts` is static, so there is one shared variable for the `Product` class and it counts every `Product` object created. `name` is an instance variable, so each product object has its own name and changing one product's name does not change another product's name.

## Copy constructor and independent objects

The copy constructor creates a new `Product` object by copying the `name`, `price`, and `quantity` values from an existing product. The new object has its own instance fields, so changing `p2.name` does not change `p1.name`; the constructor also increments `totalProducts`.

## Why (int) average is required

Java does not allow an automatic conversion from `double` to `int` because that conversion can lose the fractional part, so an explicit cast is required. `(int) average` removes the decimal portion by truncating toward zero; for a positive average such as `12.75`, the result is `12`.

## Sample test coverage

The supplied `output.txt` demonstrates adding valid products, rejecting invalid product details, displaying products, calculating total stock value and average price, restocking, duplicating a product, handling invalid menu/product input, and exiting. The sample session creates three `Product` objects: two original products and one duplicate.
