Welcome to the **EnumTutorial** wiki!

# Enum Tutorial
* Enum introduced in `Java 1.5` version.
* Enum is used to represent group of named constants under single name.
* Enum is final implicitly.
* Every Enum is direct child class of `java.lang.Enum` class.
* Main purpose of Enum to define our own data types, which is also known as Enumerated DataTypes.
* Enum is more powerful than other language as it support constant, instance variable, constructor & methods.
* Enum constant is separated by `comma(,)` and at the last constant `semicolon(;)` is optional.

## Internal Implementation of Enum
* Enum is implemented using class concept.
* Every constant in Enum will be `public static final`.
* Every enum constant represent object of type Enum.

```
enum Direction { 
   NORTH, SOUTH, EAST, WEST;
} 

This will be internally converted as following :

class Direction {
   public static final Direction NORTH = new Direction();
   public static final Direction SOUTH = new Direction();
   public static final Direction EAST = new Direction();
   public static final Direction WEST = new Direction();
}
```
* Whatever methods we can call on normal java object, all those methods we can call on Enum constants. Like, equal(), hashCode(), ==, 

```
Direction.NORTH.equal(Direction.SOUTH) - is Valid
Direction.NORTH.hashCode() == Direction.SOUTH.hashCode() - is Valid
Direction.NORTH.ordinal() > Direction.SOUTH.ordinal() - is Valid
Direction.NORTH > Direction.SOUTH - is NOT Valid
```

#### Explanation about `java.lang.Enum`
* Its `Base Class` for all Java Enums.
* Its an `abstract` class.
* Its direct child class of `java.lang.Object`.
* It implements `Serializable & Comparable` interface.


## Enum Declaration & Usage
* Enum constant is accessed using class name, as it is already declared as static.
* Internally Enum implements `toString()` method to return name of the constant directly.
* Enum can be declared inside or outside class but not declare inside method, compiler will throw exception `enum type must not be local`.

* Applicable Modifiers on Enum

Valid Enum Declaration | Enum Declaration Type | Allowed Modifiers
---------------------- | --------------------- | -----------------
enum y{<br>}<br>class x{<br>} | Enum declared OutSide | public, default, strictfp
class x{<br>enum y{}<br>} | Enum declared Inside  | public, default, strictfp, private, protected, static

## Use of Enum in Switch-Case
* Due to `AutoBoxing` & `AutoUnBoxing` concept, Wrapper class object plus Enum is allowed to Switch-Case. <br>
Below is the tabular comparison for valid input for Switch-Case between different Java Version.

Java 1.4 | Java 1.5 | Java 1.7
-------- | -------- | --------
byte | Byte | Byte
short | Short | Short
char | Character | Character 
int | Integer | Integer 
 | Enum | Enum
 | | String

* If Enum is passed as input argument to Switch-Case, then every case level should be valid Enum constant, otherwise compiler with throw exception `unqualified enumeration constant name required`.

## Inheritance with Enum
* Since Enum is direct child class of `java.lang.Enum`, so any Enum cannot extend any other Enum.
* Since Enum is implicitly declared as `final`, so cannot create child Enum for any Enum.
* Hence, Inheritance not supported in Enum, we cannot use `extends` keyword for Enum.
* Even at declaring Enum use of `extends java.lang.Enum` is not valid. Compiler will throw exception.

* Enum can implement any number of Interface.

## Enum Important Methods
#### values()
* To list out the all constants of Enum, we should use values() of Enum.
* It will return array of Enum type.
* The keyword **enum** implicitly provides the `values()` method. This method is `NOT` declared either in `java.lang.Enum` or `java.lang.Object`.

#### ordinal()
* It gives the ordinal value of each constant of Enum. It exactly like array index.
* The ordinal value `start with 0`.
* This is defined in `java.lang.Enum` class.

## Java Enum Speciality
* Java Enum is more powerful than old language Enum.
* Java Enum can handle member variable, member methods, constructors other than constants. It can very well works as normal java class.
* We can define `main()` method inside Enum and can be executed from command prompt.
* Inside Java Enum, we can `NOT` declare `abstract` method.

**Rules to use Enum**
* Inside Java Enum, if we declare any member variables or methods in addition to constants, then list of constants `compulsory` ends with `semicolon(;)`.
* If `ONLY` list of constants are declared then `semicolon(;) is optional`.
* In Java Enum, list of constant must be declare at the first line and must end with semicolon(;), before declaring any other member variables or methods. Otherwise, compiler will throw exception.
* In Java Enum, if constant is `NOT` declared but declared any member variable or method, then at-least semicolon(;) must be there at the first line for Enum class to compile successfully.
* `Empty` Java Enum is valid Java Syntax. inside nothing is declared, but of no use.

## Constructor with Enum
* Java Enum can contain constructor.
* Since all the constants inside Enum `static`, at the time of loading Enum class, automatically static objects will be created and for every object constructor will be executed.
* In Enum, constructor will be executed at the time Enum class loading.
* How many times the constructor is executed depends upon the number of constants defined in the Enum.
* However Enum contains constructor, but we can not create Enum object explicitly using `new` operator, otherwise compiler will throw compile time exception `enum type may not be instantiated`.
* Also we can not access or call Enum constructor, it should get called at the time of Enum class loading `ONLY`.

```
KF ==> public static final Beer KF = new Beer(); // No-Arg Constructor will be called.
KF(100) ==> public static final Beer KF = new Beer(100); // Constructor with price argument will be called.
```

## Enum with Import
* If we want to use Enum constant outside the declared package then normal import and static import must be required.
```
package pack1;

enum color {
   RED, GREEN;
}

package pack2;
import pack1.color.RED;(or *)
import static pack1.color.GREEN;(or *)
class Test {
   psvm(String[] arg) {
      SOP(color.RED); // normal import is required.
      SOP(GREEN); // static import is required.
   }
}
```

## enum vs Enum vs Enumeration

enum | Enum | Enumeration
---- | ---- | -----------
**keyword**, introduced in `Java 1.5` | **Class** present in `java.lang` package | **Interface** present in `java.util`   package
Used to define a group of named constants. | Its Base Class for all enums. Every enum is a Direct Child class of Enum Class | Used to get the object from Collection one by one. Its a cursor.