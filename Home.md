# Abstract
Whateley project's main aim is to define the minimum rules needed to create an environment in which self-replication is possible and once achieved is dominating. The major inspiration for this project is [Abiogenesis](https://en.wikipedia.org/wiki/Abiogenesis) theories such as [RNA world](https://en.wikipedia.org/wiki/RNA_world). What is minimal requirements for environment in order to create self-replicating mechanisms? Are self-replication and randomness the only key elements for starting natural selection?

# Method
One of the interesting and easily implemented models describing environment in question is 2 dimensional table - each cell is executable program.
Table represents "space", each cell represents "molecule" and each operation is "atom".
First we create random table with random operations inside each cell and then start to execute cells left-to-right top-to-bottom.
Two required parameters in order for self-replication to exist are Turing completeness of language executed in each cell and ability for cells to interact. 

Let's also assume that each operation is undivided, can't be just copied or overridden - only moved to another place. This will allow us to restrict existence of molecules that override any environment they're in and will allow natural selection to work in general. This is actually raw metaphor for law of conservation of energy when it's applied to biology systems - e.g. living cell needs to get enough material from environment for mitosis to begin - [cell growth](https://en.wikipedia.org/wiki/Cell_growth). So every atom should already exist in our simulation as self-replication algorithm actually organizes atoms around and not generates molecules from scratch.

Another thing seems required for natural selection is place for randomness - it'll be one and only one self-replication molecule in the end with all it's flaws if not for randomness.

# Language

## Overview
Eeagl (pronounced ˈēgəl as eagle, "answers place" in R'lyehian) is imperative language with limited set of operators, with memory model where memory item cannot be overridden, only swapped with another item. It's executed inside virtual machine with the same name.

## Execution
1. Once interpreter starts executing cell, it freezes the content of cell in its interpreter's internal memory so the content of the cell will be executed in the same state as it was in the beginning even when there are operators that swap operators with other cells.
2. The table is cycled (aka "world is round") - e.g. if rightmost cell is being executed and tries to swap content with cell to the right, it swaps content with the leftmost cell in the same row. The same rule applies to all directions.

### Dealing with infinite loops
There's limit on how many operators can be executed inside one cell. Execution is passed to next cell when this limit is reached.
Current limit is 10000 * size_of_cell.

## Memory model
1. Memory address - cell:x, cell:y, index
1. One operation with all arguments consumes exactly one memory item (no matter how many arguments it uses)
1. One can't erase / override memory content - only swap and otherwise reorganize.

## Data types
| Name      | Description          | Restrictions                           |
|-----------|----------------------|----------------------------------------|
| Long      | 64 bits              | Can be cell content, operator argument |
| Direction | <Up/Down/Left/Right/Same> - N.B. It doesn't convert to Long | Can be only part of Reference |
| Reference | <Direction, RegOrLong> is the only syntax to pass reference and is automatically dereferenced in the process. RegOrLong can be Long (int64 constant) or register. | Can be cell content, operator argument |
| Operator  | See below          | Can be cell content 

## Registers
Data registers (or just registers) are 64 bit variables that initializes with 0 before each cell execution start and remain intact in the process of execution. There are Number_of_Registers registers to work as temporary variables: register_1 to register_N. Number_of_Registers is 10 for now.

## Operators
| Operator                              | Description                                                                                        |
|---------------------------------------|----------------------------------------------------------------------------------------------------|
| Stop                                  | Stops execution of current cell                                                                    |
| Set _reg_, _arg_                      | Sets value of _reg_ to _arg_. _reg_ can be register, _arg_ can be register, reference or int64. N.B. Content of memory item by the reference is copied in case reference has been passed.       |
| Decrement _reg_                       | Decrements value in _reg_. _reg_ is register                                                       |
| Increment _reg_                       | Increments value in _reg_. _reg_ is register                                                     |
| Add _reg1_, _reg2_                    | Adds _reg1_ to _reg2_ and places result to _reg1_. _reg1_/_reg2_ are registers                                                     |
| Swap _ref1_, _ref2_                   | Swaps content of 2 memory items. _ref1_ and _ref2_ can only be references. N.B. The table is cycled (aka "world is round") - e.g. if rightmost cell is being executed and tries to swap content with cell to the right, it swaps content with the leftmost cell in the same row. The same rule applies to all directions.                         |
| Jump _addr_                           | Passes control to _addr_'s command within the same cell                                                        |
| JumpIfZero _reg_, _addr_              | Passes control to _addr_'s command within the same cell if _reg_ is 0. _reg_ can only be register
| JumpIfEquals _arg1_, _arg2_, _addr_   | Passes control to _addr_'s command within the same cell if _arg1_ equals _arg2_. _arg1_ and _arg2_ can be reference, register or int64. N.B. Content of memory item by the reference is used in case reference has been passed.       |
| JumpIfNotEquals _arg1_, _arg2_, _addr_ | Passes control to _addr_'s command within the same cell if _arg1_  differ from _arg2_. _arg1_ and _arg2_ can be reference, register or int64. N.B. Content of memory item by the reference is used in case reference has been passed. |
| SetRandom _reg_, _long64_ | Sets random number [0, _long64_) to _reg_ |
| Stop | Stops the execution |

## Reserved words
| Reserved word  | Description                                         |
|----------------|-----------------------------------------------------|
| operator_index | Current executing instruction index inside cell     |
| size_of_cell   | Maximum number of operators in cell - 1024          |

## Turing completeness
Turing completeness, meaning potential to implement any algorithm, makes it available for self-replication to exist - it's arguably even stronger statement than required as we need just a subset of all algorithms - algorithm to replicate itself in memory.
Imperative language is Turing complete when it has branch operator and arbitrary number of variables. JumpIfZero is branch operator and there are Number_of_Registers of variables available as per memory model.

Nonetheless let's consider some examples on how to implement self-replication in terms of Eeagl.

First, let's see how easier algorithm will work - this one moves the cell to the right.

```
Set register_1, End

Loop:
  Swap <Right, register_1>, <Same, register_1>
  Decrement register_1
  JumpIfZero register_1, End
  Jump Loop
End:
  Stop
```

This one does self-replication to the right cell in case there's enough material in the left cell - left cell has all needed operations, this program arranges it in the right order:
```
Set register_1, End

Loop:
  Set register_5, 0

SearchForOperator:
  Increment register_5
  JumpIfEquals register_5, size_of_cell, End
  JumpIfNotEquals <Left, register_5>, <Same, register_1>, SearchForOperator

  Swap <Left, register_5>, <Right, register_1>
  Decrement register_1
  JumpIfZero register_1, End
  Jump Loop

End:
Stop
```

Here's one of possible self-replicating algorithms
```
Set register_2, Start
Jump Get_Copy_Offset
Start:
JumpIfEquals register_4, Space_For_Copy, Found

Set register_6, Space_For_Copy # to
Add register_6, register_4

Loop:
  Set register_5, 0

SearchForOperator:
  JumpIfEquals <Left, register_5>, <Same, register_4>, SearchForOperator_Left
  JumpIfEquals <Right, register_5>, <Same, register_4>, SearchForOperator_Right
  JumpIfEquals <Up, register_5>, <Same, register_4>, SearchForOperator_Up
  JumpIfEquals <Down, register_5>, <Same, register_4>, SearchForOperator_Down
  Increment register_5
  JumpIfEquals register_5, size_of_cell, NotFoundAround
  Jump SearchForOperator

SearchForOperator_Left:
  Swap <Left, register_5>, <Same, register_6>
  Jump SearchForOperator_Next

SearchForOperator_Right:
  Swap <Right, register_5>, <Same, register_6>
  Jump SearchForOperator_Next

SearchForOperator_Up:
  Swap <Up, register_5>, <Same, register_6>
  Jump SearchForOperator_Next

SearchForOperator_Down:
  Swap <Down, register_5>, <Same, register_6>
  Jump SearchForOperator_Next

SearchForOperator_Next:
  Increment register_4
  Increment register_6
  JumpIfEquals register_4, End, Found
  Jump Loop
 
Found:
  SetRandom register_1, 4
  Set register_3, Space_For_Copy
  Set register_2, End
  Jump Move

NotFoundAround:
  SetRandom register_1, 4
  Set register_2, End
  Set register_3, 0
  Jump Move

# Copy can take more than 1 iteration, this function checks what's being copied before and sets register_4 with offset 
# Returns index of first non-equal command to register_4
# jumps to register_2 afterwards
# uses register_1

Get_Copy_Offset:
  Set register_4, Space_For_Copy
  Set register_1, 0
Get_Copy_Offset_Loop:
  JumpIfEquals register_1, Space_For_Copy, Get_Copy_Offset_End
  JumpIfNotEquals <Same, register_1>, <Same, register_4>, Get_Copy_Offset_End
  Increment register_4
  Increment register_1
  Jump Get_Copy_Offset_Loop

Get_Copy_Offset_End:  
  Jump <Same, register_2>

# Moves content of current cell starting from register_3 position to the direction specified with register_1, jumps into register_2 afterwards
Move:
  Move_Loop:
    JumpIfEquals register_1, 0, Move_Swap_Left
    JumpIfEquals register_1, 1, Move_Swap_Right
    JumpIfEquals register_1, 2, Move_Swap_Up
    JumpIfEquals register_1, 3, Move_Swap_Down
    Jump Move_End

    Move_Swap_Left:
      Swap <Left, register_3>, <Same, register_3>
      Jump Move_Next
    Move_Swap_Right:
      Swap <Right, register_3>, <Same, register_3>
      Jump Move_Next    
    Move_Swap_Up:
      Swap <Up, register_3>, <Same, register_3>
      Jump Move_Next
    Move_Swap_Down:
      Swap <Down, register_3>, <Same, register_3>
      Jump Move_Next
  Move_Next:
    Increment register_3
    JumpIfEquals register_3, size_of_cell, Move_End
    Jump Move_Loop
  Move_End:
    Jump <Same, register_2>

End:
Stop

Space_For_Copy:

```

## Considerations on vocabulary size
1. Let's assume that word is operator with specific arguments. "Swap <Same, 1>, <Up, 1>" is one word and "Swap <Same, 1>, <Same, 2>" is another
1. Vocabulary is set of all possible words in that case

1. Chance to meet self-replicating cell - All_possible_self_replication_algorithms / All_possible_algorithms
1. The bigger vocabulary the bigger All_possible_algorithms is
1. All_possible_self_replication_algorithms grows as well on the other hand but not as fast (proof?)

One interesting analogy from real-life world - molecules affect mostly closest molecules - force lowers with distance - if any molecule could affect any other molecule in universe with the same force self-replication would be less possible as any molecule will be disrupted by any random molecule (better/any proof?)

Restricting how one cell affects others - ability to reference only nearest cells - is the way to follow the analogy and express similar mechanisms in eeagl.

So the vocabulary size is sum of word power of each operator - operator power is amount of all possible combinations of operator and its arguments. See docs/vocabulary_size.xlsx for calculations on vocabulary sizes with different parameters. 

Basically here's the formula for vocabulary size:
Vocabulary_size = Power(Set) + Power(Decrement) + Power(Increment) + Power(Add) + Power(Swap) + Power(Jump) + Power(JumpIfZero) + Power(JumpIfEquals) + Power(JumpIfNotEquals) + Power(SetRandom) + Power(Stop)


Vocabulary_size = Number_of_Registers * Power(Arg) + 2 *Number_of_Registers + Number_of_Registers<sup>2</sup> + Power_reference<sup>2</sup> + size_of_cell + Number_of_Registers * size_of_cell + 2 * (Number_of_Registers + Power_reference) * Power(Arg) * size_of_cell + Number_of_Registers * Power(Number) + 1

Assume
Power(arg) = Power(Number) + Number_of_registers + Number_of_Directions * size_of_cell
and
Power(reference) = Number_of_Directions * size_of_cell

thus

Vocabulary_size = Number_of_Registers * (Power(Number) + Number_of_registers + Number_of_Directions * size_of_cell) + 2 *Number_of_Registers + Number_of_Registers<sup>2</sup> + (Number_of_Directions * size_of_cell)<sup>2</sup> + size_of_cell + Number_of_Registers * size_of_cell + 2 * (Number_of_Registers + Number_of_Directions * size_of_cell) * (Power(Number) + Number_of_registers + Number_of_Directions * size_of_cell) * size_of_cell + Number_of_Registers * Power(Number) + 1

Let's calculate complexity for this function. First of all let's assume that Number_of_Directions and Number_of_registers are constants.

O(Vocabulary_size) = size_of_cell<sup>2</sup> * (Power(Number) + size_of_cell) + Power(Number) + size_of_cell<sup>2</sup> + size_of_cell = size_of_cell<sup>3</sup> + size_of_cell<sup>2</sup> * Power(Number)

So vocabulary_size depends lineary on Power(Number) and with power of 3 on size_of_cell.

***
**Explanations on how to calculate power of JumpIfEquals**
```
JumpIfEquals takes 3 arguments:
1. 2 arguments each can be number, reference or register
2. One address to jump to within the same cell

It's required to multiply all possible variations of each argument in order to calculate all possible scenarios of calling JumpIfEquals:
Power(JumpIfEquals) = Power(arg) * Power(arg) * Power(address_within_the_same_cell) = Power(arg) * Power(arg) * size_of_cell

Power(arg) = Power(Number) + Number_of_registers + Power(reference)
and
Power(reference) = Number_of_Directions * size_of_cell
thus
Power(arg) = Power(Number) + Number_of_registers + Number_of_Directions * size_of_cell

On the other hand it doesn't make sense to compare 2 constants here so we can exclude Power(number) from one of arguments:
Power(JumpIfEquals) = (Number_of_Registers + Power(reference)) * Power(arg) * size_of_cell

Let's consider example:
size_of_cell = 100 # there can only be 100 commands within 1 cell
Number_of_registers = 10 # register1..register10
Number_of_Directions = 5 # Left, Right, Up, Down, Self
and we allow 8-bit numbers only # 256 possible values
thus
Power(Number) = 256
Power(reference) = Number_of_Directions * size_of_cell = 500
Power(arg) = Power(Number) + Number_of_registers + Power(reference) = 256 + 10 + 500 = 766

Power(JumpIfEquals) = (Number_of_Registers + Power(reference)) * Power(arg) * size_of_cell = (10 + 500) * 766 * 100 = 39 066 000 possible variants
```
***

### Chance of generating self-replication cell
Assumptions:
1. 59 commands are required to implement self-replication in eeagl (see example above) - .
1. We're only calculating chance to be randomly generated from scratch here, not constructed in the process

Probability = (59 &frasl; vocabulary_size)<sup>59</sup>

### 

# Links
## Biology
1. [RNA world](https://en.wikipedia.org/wiki/RNA_world)
1. [Abiogenesis](https://en.wikipedia.org/wiki/Abiogenesis)

## Self-replication
1. [John Von Neumann Theory of Self-replicating Automata](http://cba.mit.edu/events/03.11.ASE/docs/VonNeumann.pdf)
1. [Self-replicating machine](https://en.wikipedia.org/wiki/Self-replicating_machine)
1. [Cellular automation](https://en.wikipedia.org/wiki/Cellular_automaton)
1. [Conway's Game of Life](http://www.conwaylife.com/wiki/Conway%27s_Game_of_Life)
1. [Wireworld](https://en.wikipedia.org/wiki/Wireworld)

## Turing completeness
1. [Turin completeness](https://en.wikipedia.org/wiki/Turing_completeness)
1. [Turing tarpit](https://en.wikipedia.org/wiki/Turing_tarpit)