Welcome to the EnumTutorial wiki!

# Enum Tutorial
* Enum is used to represent group of named constants under single name.
* Enum introduced in Java 1.5 version.
* Main purpose of Enum to define our own data types, which is also known as Enumerated DataTypes.
* Enum is more powerful than other language as it support constant, instance variable, constructor & methods.
* Enum constant is separated by `comma(,)` and at the last constant `semicolon(;)` is optional.

## Internal Implementation of Enum
* Enum is implemented using class concept.
* Every constant in Enum will be `public static final`.
* Every enum constant represent object of type Enum.
* Enum internally override `toString()` method to print Enum constant.

>
enum Direction { <br> NORTH, SOUTH, EAST, WEST;<br>} <br>
This will be internally converted as following :
class Direction {<br>
public static final Direction NORTH = new Direction();<br>
public static final Direction SOUTH = new Direction();<br>
public static final Direction EAST = new Direction();<br>
public static final Direction WEST = new Direction();<br>
}<br>


