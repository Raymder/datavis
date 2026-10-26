---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/teaching.yml
---

@import "../../lectures/css/datavis.less"

<!-- Everything above this line should probably be left untouched. -->

# Coding Gym 3 : Parameterising and Transforming Lists

_These exercises are designed to help you build confidence programming with Elm. They assume no prior experience of coding in any language other than that arising from previous weeks of this module. This document is designed to be viewed in VSCode with litvis so you can add your own code blocks to answer each question._

## 3.1. Functions with Parameters

The functions you have created in the previous gyms return the same value every time they are called. You can customise what they return by providing input _parameters_ that are used to generate the output. Parameters are indicated in a type annotation, naming their type and separating each of them and the output with a `->` symbol. For example:

```elm {l}
add : Float -> Float -> Float
add firstNum secondNum =
    firstNum + secondNum


greeting : String -> String
greeting name =
    "Good evening " ++ name
```

Parameterised functions can be _called_ by providing values for each of the parameters after the function name. For example:

```elm {l r}
summary : Float
summary =
    add 120 84
```

```elm {l r}
welcomeMessage : String
welcomeMessage =
    greeting "Ada Lovelace"
```

{(task|}

Create separate parameterised functions, each in their own code block, that do the following. Each code block should have the header `elm {l}`. To see the result, you should create separate code blocks with the header `elm {l r}` and than call the functions you have created providing values for the parameters. See the examples `summary` and `welcomeMessage` above if you are unsure. If created successfully, you should see the evaluation of these functions appear in the preview window.

- A function that given two words as `String` parameters returns a single string with the words separated by the word 'or'.
- A function that given a single `String` parameter representing a colour, returns "My second favourite colour is ", naming the colour provided.
- A function to add three numbers provided as parameters.
- A function that creates a list of integers from 1 to a number provided as a parameter.
- A function that given two `Float` parameters, provides the square root of the sum of their squares.

{|task)}

``` elm{l}
first : String
first = "Ray"

second : String
second = "Rob"

ors : String -> String
ors name =
    first ++ " or " ++ second

```

``` elm{l r}
orMesg : String
orMesg = ors second

```


``` elm{l}
colour : String -> String
colour input = "My second favourite colour is" ++ input

```

``` elm {l r}
secCol : String
secCol = colour " purple"

```


``` elm {l}
funcThree : Float -> Float -> Float -> Float
funcThree inp inp2 inp3 = inp + inp2 + inp3

```
``` elm {l r}
addThree : Float
addThree = funcThree 5 9 8

```

``` elm {l}
oneList : Int -> List Int
oneList inps = List.range 1 inps
```

``` elm {l r}
listMake : List Int
listMake = oneList 9

```

``` elm {l}
floatSqr : Float -> Float -> Float
floatSqr finp finp2 = sqrt (finp + finp2)
```

``` elm {l r}
floatRes : Float
floatRes = floatSqr 5.6 7.8

```


## 3.2. Transforming Lists

Just as we applied operators to individual items, we can apply them to all the items in a list. This is commonly achieved with the in-built function [List.map](https://package.elm-lang.org/packages/elm/core/latest/List#map). This function takes two parameters: the first is the function that will be applied to each item in the list and the second is the list itself. For example to increment all the values in a list by 1 we could do the following:

```elm {l}
incByOne : List Int -> List Int
incByOne myList =
    let
        inc num =
            num + 1
    in
    List.map inc myList
```

```elm {l r}
newList : List Int
newList =
    incByOne [ 10, 20, 30, 40 ]
```

{(task|}

Create separate parameterised functions, each in their own code block, that do the following. Each code block should have the header `elm {l}`. Test them by creating separate functions that supply the list as a parameter (like `newList` above)

- A function that given a list of words, adds the word "potato" to each of them.
- A function that adds 2023 to all the items in a list of numbers.
- A function that creates a new list that comprises the numbers in a given list multiplied by 5.
- A function that finds the sum of the squares of all numbers in a list (_Hint: You may find the function [List.sum](https://package.elm-lang.org/packages/elm/core/latest/List#sum) helpful here_).
- A function that given an integer, creates a list of multiples of 5 (5, 10, 15 etc.) from 5 to that integer.

{|task)}

``` elm {l}

addPot : List String -> List String
addPot potList = 
     let 
         inc word = word ++ "potato"
    in 
    List.map inc potList
``` 

``` elm {l r}
potaList : List String 
potaList = addPot ["Food", "life", "mash"]

```

``` elm {l}
addBig : List Int -> List Int
addBig bigList = 
      let 
         inc big = big + 2023
    in 
    List.map inc bigList
```
``` elm {l r}
addList : List Int
addList = addBig [1022, 3454, 6567]
```

``` elm {l}
multList : List Int -> List Int
multList theList = 
      let 
         inc mult = mult * 5
    in 
    List.map inc theList

```

``` elm {l r}
multiList : List Int 
multiList = multList [5,6,7,8]

```

``` elm {l}
sumSquare: List Int -> Int  
sumSquare testList =
          let 
             square num = num * num
        in 
        testList|> List.map square|> List.sum

```

``` elm {l r}
summingSquare : Int
summingSquare = sumSquare [1,2,3]

```

``` elm {l}
multFive : Int -> List Int
multFive place = List.range 1 (place//5) |> List.map(\x -> x * 5)   



```

``` elm {l r}
multidList : List Int
multidList = multFive 50

```