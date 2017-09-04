# Summary

[*1. Introduction*](#introduction)   
[*2. Code Layout*](#codeLayout) 
* [ 2.1 Names](#names)
* [ 2.1.1 File Names](#fileNames)  
* [ 2.1.2 Class Names](#classNames)  
* [ 2.1.3 Method and Function Names](#methodFunctionNames)
* [2.1.4 Signature of Methods](#signatureMethods)  
* [2.2 Units of Measure](#unitsMeasure)  
* [2.3 No Upper Case Abbreviations](#noUpperCase)  
* [2.4 #define and Macro Names](#introdução)  
* [2.5 Indentation](#indentation)  
* [2.6 Lines Delimitation](#linesDelimitation)
* [2.7 Blank Spaces](#blankSpaces)  
* [2.7.1 Blank Lines](#blankLines) 
* [2.7.2 Spacing in an Assignment](#spacingAssignment) 
* [2.7.3 Spacing with pointers](#spacingPointers)
* [2.8 In-code Markers](#inCodeMarkers)  
* [2.9 Math Expressions](#mathExpressions)   

[*3. Documentation*](#documentation)    

* [3.1 File Header](#fileHeader)
* [3.2. Comments](#comments)  

[*4. Control Structures*](#controlStructures)  

* [4.1. Decision Structures](#decisionStructures)
* [4.1.1 Identation of Decision Structures](#decisionIdentation)
* [4.1.2 Operator Spacing](#operatorSpacing) 
* [4.2 Loops](#loops)
* [4.2.1 Identation of loops](#identationLoops)
* [4.2.2 Operator Spacing](#operatorSpacingLoops) 

[*5. Complexity Management*](#complexityManagement)  

* [5.1 Minimize Dependencies](#minimizeDependencies)    

[*6. Routines*](#routines)  

[*7. Good practices*](#goodPractices)

 

<h1 name="introduction"> 1. Introduction

The style sheet we are using is entirely based on the coding patterns contained in [C++ Coding Standard](http://www.possibility.com/Cpp/c++_coding_standards.pdf) by Todd Hoff. It is also important to say that we have decided as a team to not use every suggestion proposed by the author, meaning that we have adapted some techniques to our project reality.  


<h1 name="codeLayout"> 2. Code Layout

<h2 name="names"> 2.1 Names

<h3 name="fileNames"> 2.1.1 File Names

The files should be named according to the class to be implemented. Files with .hpp extension should be named in the same way as their .cpp.

Right example:
```cpp
class Person : public Object 

person.hpp
person.cpp
```
```cpp
Wrong example

class Person : public Object 

file1person.hpp
file2person.cpp
```
<h3 name="variableNames"> 2.1.2 Variable Names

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


<h3 name="classNames"> 2.1.3 Class Names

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
<h3 name="methodFuntionsNames"> 2.1.4 Method and Function Names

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
<h3 name="signatureMethods"> 2.1.5 Signature of methods

The methods must be formatted following the pattern with type and name signature of the method on the same line and blank space between name and parentheses. .

type name (parameters) {
} 

Right example:
```cpp
void play (int number_players) {
}
```
```cpp
Wrong example: 

void
play (int number_players) {
}
```

<h2 name="unitsMeasure"> 2.2 Units of Measure 

<p align = "justify">If a variable represents time, weight, speed or etc, then include the unit in the name so developers can more easily spot problems.

Wrong example: 
```cpp
double weight;
```

Right example: 
```cpp
double weight_kilogram;
```

<h2 name="noUpperCase"> 2.3 No Upper Case Abbreviations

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

<h2 name="defineMacroNames"> 2.4 #define and Macro Names

Every '#define' and macros in all upper case and using underscore as separators.

Wrong example: 
```cpp
#define name_constant
```

Right example: 
```cpp
#define NAME_CONSTANT
```

<h2 name="indentation"> 2.5 Indentation

Use 1 tab-space or 4 spaces per indentation level.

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

<h2 name="blankSpaces"> 2.7 Blank spaces

<h3 name="blankLines"> 2.7.1 Blank lines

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
<h3 name="spacingAssignment"> 2.7.2 Spacing in an assignment

The assignment operator "=" must be followed by a blank space. There should be a blank space before the operator as well.

Right example:
```cpp
number_players = 1;
```

Wrong example:
```cpp
number_players=1;
number_players =1;
number_players= 1;
```
<h3 name="spacingPointers"> 2.7.3 Spacing with pointers

The declaration of pointers must follow the pattern: type * name. The "*" symbol should be close to the variable type.

Wrong example:
```cpp
Player *m_player;
```

Right example:
```cpp 
Player* m_player;
```

<h2 name="inCodeMarkers"> 2.8 In-code Markers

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

<h2 name="mathExpressions"> 2.9 Math Expressions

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


<h1 name="documentation"> 3. Documentation

<h2 name="fileHeader"> 3.1 File Header

The .cpp files must have a header at the beginning of the code, containing the file name and description of classes implemented in it.

Right example:
```cpp
/*
 *  File: stage.cpp 
 *
 *  Description:  Implementation of Stage class
 */
```
Wrong example:
```cpp
/*
 * Author: Fulano Silva
 *
 * Data: 15/05/2015
 *
 */
```

<h2 name="comments"> 3.2. Comments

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

<h1 name="controlStructures"> 4. Control Structures

<h2 name="decisionStructures"> 4.1. Decision Structures

<h3 name="decisionIdentation"> 4.1.1 Indentation of decision structures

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
<h3 name="operatorSpacing"> 4.1.2 Operator spacing

In a control structure, there must be 1 space between conditional operators and conditions, and between the opening key.

Right example:
```cpp
  if(id == "Pill1") {
       m_pill = 1;
  }
```
Wrong example:
```cpp
  if(id== "Pill1") {
       m_pill = 1;
  }

  if(id  =="Pill1") {
       m_pill = 1;
  }

  if(id=="Pill1") {
      m_pill = 1;
  }
```

<h2 name="loops"> 4.2 Loops

<h3 name="identationLoops"> 4.2.1 Indentation of loops

Always use parenthesis in loops, also in big loops always put space between conditions. When a structure is subordinated to another, it should be indented under that structure.

Wrong example:
```cpp
for (auto item : items) {
if(item->id() == "icon_pill")
{
```
Right example:
```cpp
for (auto item : items) {
    if(item->id() == "icon_pill") {
       m_pill = 0;
    }
}
``` 
<h2 name="operatorSpacingLoops"> 4.2.2 Operator Spacing

In a loop, there must be 1 space between conditional operators and conditions, and between the opening key.

Wrong example:
```cpp
for (auto item:items) {
    if(item->id()=="icon_pill") {
       m_pill = 0;
    }
}

for (auto item   :   items) {
    if(item->id()   ==   "icon_pill") {
       m_pill = 0;
    }
}
```

Right example:
```cpp
for (auto item : items) {
    if(item->id() == "icon_pill") {
       m_pill = 0;
    }
}
```
<h1 name="complexityManagement"> 5. Complexity Management

<h2 name="minimizeDependencies"> 5.1 Minimize Dependencies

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

<h1 name="routines"> 6. Routines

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

<h1 name="goodPractices"> 7. Good practices </h1>

- **7.1 The variables must all be initialized.**

Right example:
```cpp
int number_players = 0;
```
Wrong example:
```cpp
int number_players;
```

- **7.2 All repetition and decision structures must be enclosed in braces, even if they have only one good example:**

```cpp
    int number_players = 0;
```
Wrong example:

```cpp
    int number_players;
```

- **7.3 Use of keys.**

Right example:
```cpp
if (number_players = 0) {
    Return 0;
}
```
Wrong example:
```cpp
if (number_players = 0)
    Return 0;
```
