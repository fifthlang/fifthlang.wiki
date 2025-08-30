---
tags:
  - 5th
  - fifth
---

# 5th Language Samples


## Class Definitions

```eiffel
class Person {
    Name: string;
    Height: float;
    Age: float;
    Weight: float;
}
```

## Function Overloading

```eiffel
foo(i: int | i <= 15) : string {
    return "child";
}

foo(i: int | i > 15 && i <= 65) : string {
    return "adult";
}
foo(i: int) : string {
    return "elderly";
}

main():void {
    print(foo(52));
}

```

## Properties
```eiffel
class Person {
    Name: string;
    Height: float;
    Age: float;
    Weight: float;
}

main():void{
    p: Person = new Person{
        Name = "Eric Morecombe",
        Height = 1.93,
        Age = 60,
        Weight = 95
    };

    p.Weight = p.Weight + 5;
    return p.Weight;
}

```

## Destructuring

```eiffel
class Person {
    Name: string;
    Height: float;
    Age: float;
    Weight: float;
}

calculate_bmi(p: Person {
    age: Age | age > 60,
    height: Height ,
    weight: Weight
    }) : float {
    return weight / (height * height);
}

 main():void {
    eric: Person = new Person{
        Name = 'Eric Morecombe',
        Height = 1.93,
        Age = 65,
        Weight = 100
    };
    IO.write(calculate_bmi(eric));
}
```

### Recursive Destructuring

```eiffel
class Person {
    Name: string;
    Vitals: VitalStatistics;
}
class VitalStatistics {
    Height: float;
    Age: float;
    Weight: float; 
}

calculate_bmi(p: Person {
    name: Name,
    vitals: Vitals{
        age: Age,
        height: Height,
        weight: Weight
        }
    }) : float {
    return weight / (height * height);
}
```

## Inference Rule

An inference rule takes an equivalent of a base graph pattern, or a set of assertion patterns, and matches it up to a set of additions to be made to the knowledge base.

ASSUME use of functional notation for the representation of assertions and rules.

```csharp
class Person {
    Name: string;
    Vitals: VitalStatistics;
    public calculate_bmi(p: Person 
    {
        name: Name,
        vitals: Vitals{
            age: Age,
            height: Height,
            weight: Weight
            }
        }) : float {
        return weight / (height * height);
    }
    
    when (calculate_bmi(p:Person) > 30 && p.age > 18) 
    { 
        :is_a(p, :ObeseAdult); 
        :needs(p, :DietaryAdvice);
    } offer_health_advice_to_overweight_adults;
}
class VitalStatistics {
    Height: float;
    Age: float;
    Weight: float; 
}
```
A bare `when` statement in the definition of a class, or in the global scope starts the definition of an inference rule.  The antecedent is a set of predicates that pulls data from either the in-scope state or the knowledge base.  The set of RDF predicates that are available for use come either from imported ontologies or from well-known ones from the W3C, such as RDFS and OWL2.

## Knowledge Management

See some previous notes here: [[me/projects/fifthlang/Language Design/Assertion Syntax|Assertion Syntax]]

One major part needs to be primitive operations for the maintenance of a knowledge base.  This will incorporate assertions, retractions and inference rules.

An assertion will follow functional notation, and is distinguished from regular function expressions by either a `:` prefix on the predicate, or by the context in which it is found (inside a `KnowledgeManagementBlock`).
```csharp
:has_type(p, :Car);

when( . . . )
{
    has_type(p, Car);
    num_wheels(p, 3);
};
```
The functional notation could support a fluent form of currying:
```csharp
when( . . . )
{
    p.has_type(Car)
     .num_wheels(3);
};
```
To retract a statement, we use the `-` operator on an assertion statement:

```csharp
when( . . . )
{
    p.has_type(Car)  // p is a car
     .-num_wheels(3) // it doesn't have 3 wheels
     .num_wheels(4); // it does have 4 wheels
};
```