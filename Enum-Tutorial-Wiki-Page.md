Welcome to the EnumTutorial wiki!

# Enum Tutorial
* Enum is used to represent group of named constants under single name.
* Enum introduced in Java 1.5 version.
* Main purpose of Enum to define our own data types, which is also known as Enumerated DataTypes.
* Enum is more powerful than other language as it support constant, instance variable, constructor & methods.

## Internal Implementation of Enum
* Enum is implemented using class concept.
* Every constant in Enum will be `public static final`.
* Every enum constant represent object of type Enum.

>
enum Direction <br>{ <br>NORTH, SOUTH, EAST, WEST;<br>} |  
This will be internally converted into
class Direction {
public static final Direction NORTH = new Direction();
public static final Direction SOUTH = new Direction();
public static final Direction EAST = new Direction();
public static final Direction WEST = new Direction();
}