L-systems are a way to generate recursive patterns using string substitution. You can [find more details on the Wikipedia page](https://en.wikipedia.org/wiki/L-system).

## L-System node
![image](https://user-images.githubusercontent.com/52043844/90376905-76f94880-e077-11ea-8d1c-74005dabdbfc.png)

### Inputs
- **Axiom**
  + The starting state of the system. String substitution starts from here.
- **Rules**
  + The different rules applied on the axiom.
  + You can connect multiple `Create String` nodes to this slot, one for each rule, or use the `L-System Rules` nodes.
  + See the `Commands section` below for more details.
- **Generations**
  + How many times we run the string replacement rules.
  + Because of the exponential nature of this system, the processing time drastically increase after 5 generations. Be careful to not put that number too high.
- **Step size**
  + The default length used to draw lines.
- **Angle size**
  + The default angle used when turning. (In degrees)
- **Randomize Size**
  + How much to vary each segment length.
- **Randomize Angle**
  + How much to vary each angle value when taking a turn.
- **Seed**
  + The random seed used when `Randomize Size` and `Randomize Angle` are different than zero.

### Outputs

- **Curves**
  + An array of 3D curves representing the L-System.
- **System**
  + The text representation of the L-system after all generations where calculated.

## Writing rules for the L-System

L-systems are made of two parts:
+ The **Axiom**
  - Think of it as the "Generation 0", the base state of the system.
+ One or more **Rules**
  - Rules follow this syntax: `Character to replace = New string of characters`  

Example: `F=F[+F]` means every time we find a character "F", we replace it with the string "F[+F]"


### Using multiple rules at once

The `Rules` slot can accept multiple inputs. Create and connect as many `Create String` nodes as you need.
![image](https://user-images.githubusercontent.com/52043844/90391759-f2fe8b00-e08d-11ea-89d3-e144cc0f80bd.png)


### Picking rules randomly

![image](https://user-images.githubusercontent.com/52043844/90392374-03633580-e08f-11ea-9a8b-a2a91b78a788.png)

+ Add the probability of the rule getting processed after a `:`
+ Probabilities only affect rules that operate on the same character
+ If the total sum for the same character is different than one, the values are weighted to bring them back to one.
  - If you have four rules about "F" each with a probability of 1, they are considered to have a 0.25 probability each (so the total is brought back to 1)

### Using variables in the rules

![image](https://user-images.githubusercontent.com/52043844/90393225-9781cc80-e090-11ea-9bd8-7c3467703817.png)

Using the `L-System Rules` node, these **lowercase** characters `a, b, c, d, e` are replaced with the corresponding numerical value.

You can debug your rules anytime using the `Print` node  
![image](https://user-images.githubusercontent.com/52043844/90393441-0f4ff700-e091-11ea-83b9-86d59c1c8f90.png)



### Commands

A command **is a single character**.  
Parameters are passed between `( )` and are all **optional**. When you're not explicitly passing a value, a default one will we used.  


+ **F**_(length)_
  - Move forward and draw a line

+ **H**_(length)_
  - Move forward half the length and draw a line

+ **f**_(length)_
  - Move forward but doesn't draw a line

+ **h**_(length)_
  - Move forward half the length but doesn't draw a line

+ **+**_(angle)_
  - Turn right

+ **-**_(angle)_
  - Turn left

+ **&**_(angle)_
  - Pitch up

+ **^**_(angle)_
  - Pitch down

+ \\_(angle)_
  - Roll clockwise

+ /_(angle)_
  - Roll counter-clockwise

+ **|**
  - Turn 180 degrees

+ **\***
  - Roll 180 degrees

+ **~**_(a)_
  - Randomly Pitch, Roll and Turn up to a random amount
  + Default 180

+ **%**
  - Remove everything until the next `]`

+ **[**
  - Push turtle state (start a branch)

+ **]**
  - Pop turtle state (end a branch)

