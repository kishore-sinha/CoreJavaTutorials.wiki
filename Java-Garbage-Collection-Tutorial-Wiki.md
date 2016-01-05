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
* If the object no longer required then assign *null* to all its reference variables then automatically that object is eligible for GC.

```
Student s1 = new Student();
Student s2 = new Student();
//At this point 2 objects are created but no object is eligible for GC
//Some codes & statements 
s1=null;
//At this point one object is eligible for GC
//Some codes & statements
s2 = null;
//At this point two object is eligible for GC
```

**Reassign the Reference Variable**
* If the object no longer required then re-assign its reference variables to some other object then automatically that old object is eligible for GC.

```
Student s1 = new Student();
Student s2 = new Student();
//At this point 2 objects are created but no object is eligible for GC
//Some codes & statements 
s1=new Student();
//At this point one object is eligible for GC
//Some codes & statements
s2 = s1;
//At this point two object is eligible for GC
```

**Object created inside a method**
* Objects which are created inside a method are by default eligible to GC once that method complete execution.

**Example-1**

```
class Test {
   public static void main(String arg[]){
      m1();
      //At this point, 2 objects are eligible to GC.
  }
  public static void m1(){
      Student s1 = new Student();
      Student s2 = new Student();
  }
}
```
**Example-2**

```
class Test {
   public static void main(String arg[]){
      Student s = m1();
      //At this point, 1 objects are eligible to GC. Only s2 is eligible.
  }
  public static Student m1(){
      Student s1 = new Student();
      Student s2 = new Student();
      return s1;
  }
}
* s1 student object has new reference variable s, hence is not eligible for GC.
```

**Example-3**

```
class Test {
   public static void main(String arg[]){
      m1();
      //At this point, 2 objects are eligible to GC.
  }
  public static Student m1(){
      Student s1 = new Student();
      Student s2 = new Student();
      return s1;
  }
}
* Though s1 object is returned but has no reference variable , hence both object are eligible for GC.
```
**Example-4**

```
class Test {
   static Student s;
   public static void main(String arg[]){
      m1();
      //At this point, 1 objects are eligible to GC.
  }
  public static void m1(){
      s = new Student();
      Student s2 = new Student();
  }
}
* Only Student s object is hold by static variable s, hence only s2 object is eligible for GC.
```

**Island of Isolation**

# Ways to request JVM to run Garbage Collector

**System.gc()**

**Runtime.gc()**

# Finalization

