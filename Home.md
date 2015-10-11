### Q.No.1: What are mute and immute objects in java?
## Mutable:

           An object whose state can be modified after it is created.
           It could be changed in another thread, you can't even be sure of it being in the same
           state from line to line unless you have good locking.

### Example:

            Class Student
            
            {

             public static void main(string[] args)

             {
            
               String abc = "Maria";
               System.out.println(abc);
               String xyz = abc.toUpper();
               System.out.println(xyz);
         
               }


## Immute Objects:

                  An immute object is an object whose state can't be modified after it is created.
                 in some cases, an object is considered immutable even ifsome internally used attributes
                 change but, the object's state appears to be unchanging from an external point of view.
                 for example, an object that uses memorization to cache the results of expensive computations
                 could still be considered an immutable objects.


### Q.No.3: What is the built in class of string in java?

## String:

          In java, string is an immutable object which means it is constant and can't be changed once it has
          been created. String is probably the most commonly used class in java library. String class is
          encapsulate under Java.Lang package. Every string that we  create in java is actually an object of  
          type string.




### Creating a String Object:

                            String can be created in many ways, these are as follows:

### 1.Using String literal:

                           String literal is a simple string enclosed in double quotes. A string literal is
                           treated as string object.

                           String abc = "Maria";

### 2.Using another String Object:
             
                                   String xyz = new String(abc);

### 3.Using New keyword:

                                   String xyz = new String("Saleem");

### 4.Using '+' Operator:
 
                                   String ayz = abc + xyz;
                                     or
                                   String abs = "Maria" + "Saleem";

### Some important points about string:

                                  1. Strings are not null terminated in java.
                                  2. Strings are immutable and final in java.
                                  3. Strings are maintained in string pool.
                                  4. Use Equals methods for comparing string in java.
                                  5. Use IndexOf() and LastIndexOf() or matches methods to search inside string.
                                  6. Use SubString to get a part of string in java.
                                  7. "+" is overloaded for string concatenation.
                                  8. Use Trim() to remove white spaces from string.
                                  9. Use Split() for splitting stringusing Regular expression.
                                  10. don't store sensitive data in string.
                                  11. Character encoding and string.


