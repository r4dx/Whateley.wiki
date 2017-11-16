

# Abstract
Whateley project's main aim is to define the minimum rules needed to create an environment in which self-replication is possible and once achieved is dominating. The major inspiration for this project is [Abiogenesis](https://en.wikipedia.org/wiki/Abiogenesis) theories such as [RNA world](https://en.wikipedia.org/wiki/RNA_world). What is minimal requirements for environment in order to create self-replicating mechanisms? Are self-replication and randomness the only key elements for starting natural selection?

# Method
One of the interesting and easily implemented models describing environment in question is 2 dimensional table - each cell is executable program.
Table represents "space", each cell represents "molecule" and each operation is "atom".
First we create random table with random operations inside each cell and then start to execute cells left-to-right top-to-bottom.
Two required parameters in order for self-replication to exist are Turing completeness of language executed in each cell and ability for cells to interact. 

Let's also assume that each operation is undivided, can't be just copied or overridden - only moved to another place. This will allow us to restrict existence of molecules that override any environment they're in and will allow natural selection to work in general.

Another thing seems required for natural selection is place for randomness - it'll be one and only one self-replication molecule in the end with all it's flaws if not for randomness.

# Language

## Overview
Eeagl (pronounced ˈēgəl as eagle, "answers place" in R'lyehian) is imperative language with limited set of operators, with memory model where memory item cannot be overridden, only swapped with another item. It's executed inside virtual machine with the same name.

## Execution
1. Once interpreter starts executing cell, it freezes the content of cell in its interpreter's internal memory so the content of the cell will be executed in the same state as it was in the beginning even when there are operators that swap operators with other cells.

### Dealing with infinite loops
There's limit on how many operators can be inside one cell. Execution is passed to next cell when this limit is reached.
Current limit is 10 * size_of_cell.

## Memory model
1. Memory address - cell:x, cell:y, index
1. One operation with all arguments consumes exactly one memory item (no matter how many arguments it uses)
1. One can't erase / override memory content - only swap and otherwise reorganize.

## Data types
| Name      | Description        | Restrictions                           |
|-----------|--------------------|----------------------------------------|
| Long      | 64 bits            | Can be cell content, operator argument |
| Reference | <RegOrLong, RegOrLong, RegOrLong> is the only syntax to pass reference and is automatically dereferenced in the process. RegOrLong can be Long (int64 constant) or register. | Can be cell content, operator argument |
| Operator  | See below          | Can be cell content 

## Registers
Registers are 64 bit variables that initializes with 0 before each cell execution start and remain intact in the process of execution. There are 5 registers to work as temporary variables: register_1 to register_5.

## Operators
| Operator                              | Description                                                                                        |
|---------------------------------------|----------------------------------------------------------------------------------------------------|
| Stop                                  | Stops execution of current cell                                                                    |
| Data _long64_                         | Represents 64 bits stored in the cell. Ignored during execution                                |
| Set _reg_, _arg_                      | Sets value of _reg_ to _arg_. _reg_ can be register, _arg_ can be register, reference or int64. N.B. Content of memory item by the reference is copied in case reference has been passed.       |
| Decrement _reg_                       | Decrements value in _reg_. _reg_ is register                                                       |
| Increment _reg_                       | Increments value in _reg_. _reg_ is register                                                       |
| Swap _ref1_, _ref2_                   | Swaps content of 2 memory items. _ref1_ and _ref2_ can only be references                           |
| Jump _ref_                            | Jumps into _ref_. _ref_ can only be reference                                                        |
| JumpIfZero _reg_, _ref_               | Jumps into _ref_ if _reg_ is 0. _reg_ can only be register, _ref_ - reference                        |
| JumpIfEquals _arg1_, _arg2_, _ref_    | Jump into _ref_ if _arg1_ equals _arg2_. _arg1_ and _arg2_ can be reference, register or int64. N.B. Content of memory item by the reference is used in case reference has been passed.       |
| JumpIfNotEquals _arg1_, _arg2_, _ref_ | Jump into _ref_ if _arg1_  differ from _arg2_. _arg1_ and _arg2_ can be reference, register or int64. N.B. Content of memory item by the reference is used in case reference has been passed. |
| SetRandom _reg_, _long64_ | Sets random number (0, _long64_) to _reg_ |

## Reserved words
| Reserved word  | Description                                         |
|----------------|-----------------------------------------------------|
| current_cell:x | Represents x coordinate of cell that being executed |
| current_cell:y | Represents y coordinate of cell that being executed |
| operator_index | Current executing instruction index inside cell     |
| size_of_cell   | Maximum number of operators in cell - 1024          |

## Turing completeness
Turing completeness, meaning potential to implement any algorithm, makes it available for self-replication to exist - it's arguably even stronger statement than required as we need just a subset of all algorithms - algorithm to replicate itself in memory.
Imperative language is Turing complete when it has branch operator and arbitrary number of variables. JumpIfZero is branch operator and there are O(cells * items_inside_cell) number of variables available as per memory model.

Nonetheless let's consider some examples on how to implement self-replication in terms of Eeagl.

First, let's see how easier algorithm will work - this one moves the cell to the right.

```
Set register_1, End

Set register_3, current_cell:x
Increment register_3

Loop:
  Swap <register_3, current_cell:y, register_1>, <current_cell:x, current_cell:y, register_1>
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
  Set register_3, current_cell:x # register_3 contains x coordinate of the cell to the left
  Decrement register_3
  Set register_4, current_cell:x # register_4 contains x coordinate of the cell to the right
  Increment register_4

  Set register_5, 0

SearchForOperator:
  Increment register_5
  JumpIfEquals register_5, size_of_cell, End
  JumpIfNotEquals <register_3, current_cell:y, register_5>, <current_cell:x, current_cell:y, register_1>, SearchForOperator

  Swap <register_3, current_cell:y, register_5>, <register_4, current_cell:y, register_1>
  Decrement register_1
  JumpIfZero register_1, End
  Jump Loop

End:
Stop
```

## Considerations of vocabulary size
1. Let's assume that word is operator with specific arguments. "Swap <1, 1, 1>, <1, 2, 1>" is one word and "Swap <1, 1, 1>, <1, 1, 2>" is another
1. Vocabulary is set of all possible words in that case

1. Chance to meet self-replicating cell - All_possible_self_replication_algorithms / All_possible_algorithms
1. The bigger vocabulary the bigger All_possible_algorithms is
1. All_possible_self_replication_algorithms grows as well on the other hand but not as fast (proof?)

One interesting analogy from real-life world - molecules affect mostly on closest molecules - force lowers with distance - if any molecule could affect any other molecule in universe with the same force self-replication could be less possible as any algorithm would be disrupted by any random molecule and could not protect itself (proof?)

To continue this analogy let's restrict how one cell affects others - it could only affect closest cells, reducing eeagl vocabulary significantly (need to change API).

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