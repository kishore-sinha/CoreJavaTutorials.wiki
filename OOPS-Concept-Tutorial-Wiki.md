Welcome to the OOPS Concept Tutorial Wiki!

# Data Hiding
* Outside person can not access our internal data directly or our internal data should not go out directly. This OOP feature is nothing but Data Hiding.
* After validation or authentication only, outside person can access our internal data.
Example-1 : After providing proper username & password, we can able to access our gmail inbox information.
Example-2 : Even though, we are valid customer of the bank, we can able to access our account information but we can not access others account information.
* By declaring data member(variable) as `private`, we can achieve data hiding.

```
public class Account{
   private double balance;
   public getBalance(){
   //validation
   return balance;
   }
}
```
* The main advantage of data hiding is security.

Note : It is highly recommended to declare data member(variable) as private.

# Abstraction
* Hiding internal implementation & just expose set of services or API what we are offering, is a concept of abstraction.
* Example : Through Bank ATM GUI screen, bank are highlighted set of services what they are offering without highlighting internal implementation.
* Main advantages of abstraction are:
- We can achieve security, because we are not highlighting our internal implementation.
- Without affecting outside person, we can able to perform any type of changes in our internal system & hence enhancement will become easy.
- It improves maintainability of the application.
- It improves easiness to use our system.
* By using interfaces & abstract classes, we can implement abstraction.

# Encapsulation
* 

# Tightly Encapsulate Class

# IS-A Relationship

# HAS-A Relationship

# Method Signature

# Overloading

# Overriding

# Static Control Flow

# Instance Control Flow

# Constructors

# Coupling

# Cohesion

# Type Casting

# 
