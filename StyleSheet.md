# Summary

*1. Introduction*    
*2. Code Layout* 
* 2.1 Names  
* 2.1.2 Class Names  
* 2.1.3 Method and Function Names  
* 2.2 Units of Measure  
* 2.3 No Upper Case Abbreviations  
* 2.4 #define and Macro Names  
* 2.5 Indentation  
* 2.6 Lines Delimitation  
* 2.7 Blank lines  
* 2.8 In-code Markers  
* 2.9 Math Expressions  
* 2.10. Variable Names  

*3. Documentation*  

* 3.1. Comments  

*4. Control Structures*  

* 4.1. Decision Structures  

*5. Complexity Management*  

* 5.1 Minimize Dependencies  

*6. Routines*  

*7. File Names*  

 

# 1. Introduction

The style sheet we are using is entirely based on the coding patterns contained in [C++ Coding Standard](http://www.possibility.com/Cpp/c++_coding_standards.pdf) by Todd Hoff. It is also important to say that  
we have decided as a team to not use every suggestion proposed by the author, meaning that we have   
adapted some techniques to our project reality.  

# 2. Code Layout

## 2.1 Names

### 2.1.1 Variable Names

<p align = "justify">Use variable names that make sense, it means creating a name that "fits" with the system. If the name is appropriate everything fits together naturally, relationships are clear, meaning is derivable, and reasoning from common human expectations works as expected.

Wrong example: 
```cpp
string tn;
```

Right example: 
```cpp
string table_name;
```
or 
```cpp 
string tableName;
```

### 2.1.2 Class Names

<p align = "justify">Always name the class after what it purely is. Non-representative are an example of poor-thought design.Use upper case letters as word separators, lower case for the rest of a word. First character in a class name is upper case case. No underscores.

Wrong example: 
```cpp
class game_sc;
```

Right example: 
```cpp
class Boss;
```
or 
```cpp
class MagePower;
```

### 2.1.3 Method and Function Names

<p align = "justify">Almost 100% of the time, methods and functions perform an action, so the name should make clear what it does. That means that suffixes and prefixes are sometimes useful. Use underscore character ('_') as word separators, lower case for the rest of a word. Summarizing, the GNU convention says all lower case letters with underscore as the word delimiter. 
It is also important to align operands with delimiter's opening.

Wrong example: 
```cpp
translation();
```

Right example: 
```cpp
translate_text();
```

## 2.2 Units of Measure 

<p align = "justify">If a variable represents time, weight, speed or etc, then include the unit in the name so developers can more easily spot problems.

Wrong example: 
```cpp
double weight;
```

Right example: 
```cpp
double weight_kilogram;
```

## 2.3 No Upper Case Abbreviations

<p align = "justify">It's best to settle on one strategy so the names are absolutely predictable, so when confronted with a situation where you could use an all upper case abbreviation instead use all lower case letters.

Wrong example:
```cpp
int PcReader
```
or
```cpp
int CtrError
```

Right example:
```cpp
int number_dns_connections
```
or
```cpp
int counter_errors
```

## 2.4 #define and Macro Names

Every '#define' and macros in all upper case and using underscore as separators.

Wrong example: 
```cpp
#define name_constant
```

Right example: 
```cpp
#define NAME_CONSTANT
```
## 2.5 Indentation
Use 1 tab-space or 2 spaces per indentation level.

Wrong example: 
```cpp
if(x=0)
return 1;
```               

Right example:  
```cpp
    if (x = 0) {
        return 1;
    }
```
## 2.6 Lines Delimitation

Lines are limited to maximum number of 80 characters

Wrong example:
```cpp
    int Method(int q, double w, long e, short r, float money, "qwerty", Level *player_lvl) 
    {
        code code code code code code code code code code code code code code code code code code;
    }

    ...

    SuperLongType *enviroment = foo->bar*;
```
Right example:
```cpp
    int method(int q, double w, long e, short r,
               float money, "qwerty", Level *player_lvl) {
        code code code code code;
        code code code code code code code code code;
        code code;
    }

    ...

    SuperLongType *enviroment = foo\
                                ->bar*;
```
## 2.7 Blank lines
Blank lines may be used to separate groups of related functions.

Wrong example: 
```cpp
    int Function () 
     {
        return 0;
    } int RelatedFunction () 
    {
        return 0;
    }
```
Right example:
```cpp
     int function() {
        return 0;
    }
    
    int related_function() {
        return 0;
    }
```

## 2.8 In-code Markers

Markers can be used in the following situation:
 
 - Methods that were hard to read and must be revisited later for refactoring.

Wrong exemple:
```cpp
     // Needs to be refactored
     int huskie(int foo, int bar) {
         for (foo = 10; foo > bar; bar++) {
             cout << foo + bar;
         }
     }
```
Right exemple: 
```cpp
    // TODO: refactorate
    int huskie(int foo, int bar) {
         for (foo = 10; foo > bar; bar++) {
             cout << foo + bar;
         }
     }
```
## 2.9 Math Expressions

Complex or long math expressions should be broken into smaller expressions to make the code more readable and easier to understand.

Wrong exemple:
```cpp
     long_math_expression = a * (b + c) - (y - (a * 2) + c) + ax + ay - (x * y);
```
Right exemple: 
```cpp
    double sub_expr_a = a * (b + c);
    double sub_expr_b = y - (a * 2) + c;
    double sub_expr_c = ax + ay - (x * y);
    
    long_math_expression = sub_expr_a - sub_expr_b + sub_expr_c;
```

## 2.10. Variable Names

# 3. Documentation
## 3.1. Comments

<p align = "justify">Consider your comments a story describing the system. At every point in your code think about what questions a programmer may have about the code. It's crucial you answer all those questions somehow, someway. This way is through commenting. Avoid non-meaningful comments.

- Comments MUST start with capitalized letters and end without dot.
- All comments must have a blank line above before begin. 
- Comments must have a maximum of 80 characters per line.
- Single line comments must be written with //(space)(comment) 
- All comments must be indented with the code 
- All comments must be written in English

Wrong example:
```cpp
    int Function () {
        return 0;
    }
       //Here's a wrong example of commentary because is overcomes the stipulated maximum number of characters!
    int Function () {
        return 0;
    }
```
Right example:
```cpp
    int Function () {
        return 0;
    }
    
    // This is a right example of comment
    // Another right example
     
    int Function () {
        return 0;
    }
```
# 4. Control Structures
## 4.1. Decision Structures
Always use parenthesis in decision structures, also in big decision structures always put space between conditions. When a structure is subordinated to another, it should be indented under that structure.

Wrong example:
```cpp
    if(condition) {
    return 0; 
    }else(condition) {
    return 0;}
```
Right example:
```cpp
    if (condition) {
        return 0; 
    }
    else {
        return 0;
    }
```
# 5. Complexity Management
## 5.1 Minimize Dependencies

<p align = "justify">One of the most important strategies in C++ is to remove dependencies among different subsystems. Abstract base classes (ABCs) are a solid technique for dependency removal. By specifying a common interface as long as a class conforming to that interface is used it doesn't really matter what is the type of the derived type. This breaks code dependencies.

Wrong example:  
```cpp
    class Boss {
    public:
        void attack();
    }  
  
    class Knight {
    public:
        void attack();
    }
```
Right example:  
```cpp
    class Boss : public Attackable {
    public:
        virtual void attack();
    }  
  
    class Knight : public Attackable {
    public:
        virtual void attack();
    }  
```
# 6. Routines

Always use standard indentation, that is every parameter in a single line.

Wrong example: 
```cpp
    int ClassName::Routine(int parameter_one,int parameter_two){
            return 0;
    }
```
Right example:
```cpp
     int ClassName::Routine(
        int parameter_one,
        int parameter_two){
            return 0;
    }
```

# 7. File Names

