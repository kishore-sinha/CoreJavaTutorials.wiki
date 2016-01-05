Welcome to the Java Garbage Collection Tutorial wiki!

# Introduction
* Objects which are not used or not required anymore are called Garbage.
* `Garbage Collector` is responsible to collect these unused object.
* Garbage Collector is part of JVM.
* Process of collecting garbage is called `Garbage Collection`.
* **Purpose :** To destroy useless objects.
* Garbage collector is a `Daemon Thread` which is always running in background.
* In old language program is responsible to create & delete object. But in Java, programmer is only responsible to create object, & deleting that object is handled by Garbage Collector. Hence delete keyword is not there in Java.
* Due to this failing Java program due to memory issue is very less.

# Ways to make Object eligible for Garbage Collection
* Programmer not responsible to destroy object but it is highly recommended to make object eligible GC.
* If an Object does not contain any reference variable then that object is eligible for GC.
* Following are the 4 ways to make an object eligible for GC.

**Nullifying the Reference Variable**
* Make the object null when no longer required is also called nullifying the object.

```
Student s1 = new Student();
Student s2 = new Student();
//At this point 2 objects are created but no object is eligible for GC
//Some statements

s1=null;
//At this point one object is eligible for GC
//Some statements
s2 = null;
//At this point two object is eligible for GC
```

**Reassign the Reference Variable**

**Object created inside a method**

**Island of Isolation**

# Ways to request JVM to run Garbage Collector

**System.gc()**

**Runtime.gc()**

# Finalization

