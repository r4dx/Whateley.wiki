# Abstract
[Abiogenesis](https://en.wikipedia.org/wiki/Abiogenesis) theories postulate that there were state in early Earth which allowed self-replicating molecule to appear. One of the fascinating aspects of such idea is that because of the errors in replication slightly different copies of such molecule were created and from that point on natural selection begins. One of the results of such natural selection is human intelligence.

One of the interesting points of view on human intelligence (need links) is that human understanding of the world is very subjective - we're very biased on our ways of perception, our biological background and origins. What that means is we can't expect rational behavior if place human intelligence into conditions which don't have anything to do with human experience.

If we connect those two ideas one can wonder if one of the ways to achieve strong artificial intelligence could be to create specific environment which allows self-replication and let natural selection do the work to create intelligence which makes sense in that environment. There are numerous yet unanswered questions if we'll go in that direction of course and this project makes a step in order to answer some of those.

1. What are minimal requirements for environment in order to create self-replicating mechanisms?
1. Are self-replication and randomness the only key elements for starting natural selection?
1. How to detect self-replication once it occurs in created environment? 
1. Could natural selection in very limited artificial environment lead to creation of intelligence?
1. Is there a way to optimize that process to get to intelligence faster comparing to biological evolution?
1. What are the key requirements for the environment with self-replication to achieve intelligent actions?
1. How to define if one's reaction is intelligent in artificial environment?

Whateley project's main aim is to define the minimum rules needed to create an environment in which self-replication is possible and once achieved is dominating. Thus it focuses on the first three questions.

# Method
One of the interesting and easily implemented models describing environment in question is 2 dimensional table - each cell is executable program.
Table represents "space", each cell represents "molecule" and each operation is "atom".
First we create random table with random operations inside each cell and then start to execute cells left-to-right top-to-bottom.
Two required parameters in order for self-replication to exist are Turing completeness of language executed in each cell and ability for cells to interact. 

Let's also assume that each operation is undivided, can't be just copied or overridden - only moved to another place. This will allow us to restrict existence of molecules that override any environment they're in and will allow natural selection to work in general. This is actually raw metaphor for law of conservation of energy when it's applied to biology systems - e.g. living cell needs to get enough material from environment for mitosis to begin - [cell growth](https://en.wikipedia.org/wiki/Cell_growth). So every atom should already exist in our simulation as self-replication algorithm actually organizes atoms around and not generates molecules from scratch.

Another thing seems required for natural selection is place for randomness - it'll be one and only one self-replication molecule in the end with all it's flaws if not for randomness.

One interesting thing to consider is how one cell can affect others - here's the analogy from real-life world - molecules affect mostly closest molecules - force lowers with distance - if any molecule could affect any other molecule in universe with the same force self-replication would be less possible as any molecule will be disrupted by any random molecule (better/any proof?)

Restricting how one cell affects others - ability to reference only nearest cells - is the way to follow the analogy and express similar mechanisms in eeagl.


# Language

## Overview
Eeagl (pronounced ˈēgəl as eagle, "answers place" in R'lyehian) is imperative language with limited set of operators, with memory model where memory item cannot be overridden, only swapped with another item. It's executed inside virtual machine with the same name.

## Execution
1. Once interpreter starts executing cell, it freezes the content of cell in its internal memory so the content of the cell will be executed in the same state as it was in the beginning even when there are operators that swap operators with other cells.
2. The table is cycled (aka "world is round") - e.g. if rightmost cell is being executed and tries to swap content with cell to the right, it swaps content with the leftmost cell in the same row. The same rule applies to all directions.

### Dealing with infinite loops
There's limit on how many operators can be executed inside one cell. Execution is passed to next cell when this limit is reached.
Current limit is 10000 * size_of_cell.
Let's calculate the limit.

Assumptions
1. The maximum amount of loops in cell is size_of_cell / 2 - one command to change counter, one to conditionally jump
1. The maximum allowed loop iterations are size_of_cell<sup>Number_Of_Registers</sup> (for nested loops)

Thus
1. Number_Of_Registers / 2 * size_of_cell<sup>4</sup>
1. 3 / 2 * 40 * 40 = 3 840 000

## Memory model
1. Memory address - cell:x, cell:y, index
1. One operation with all arguments consumes exactly one memory item (no matter how many arguments it uses)
1. One can't erase / override memory content - only swap and otherwise reorganize.

## Data types
| Name      | Description          | Restrictions                           |
|-----------|----------------------|----------------------------------------|
| Number    | [0; size_of_cell]    |  |
| Direction | <Up/Down/Left/Right/Same> | Can be part of Reference or stored in direction register |
| Reference | <Direction, Register> is the only syntax to pass reference and is automatically dereferenced in the process. Direction is direction or direction register. |  |
| Operator  | See below          | |

## Registers
Data registers (or just registers) are Number variables that initialize with 0 before each cell execution start and remain intact in the process of execution. There are Number_of_Registers registers to work as temporary variables: register_1 to register_N. Number_of_Registers is 3 for now.

Direction registers are registers that contain direction and initialize with "Same" value.There is only 1 direction register right now - direction_register_1.

## Operators
| Operator         | Description                                        |
|------------------|----------------------------------------------------|
| Stop | Stops the execution |
| Set _register_, _number_ | Sets _register_'s with _number_ value |
| Increment _register_ | Increments _register_'s value |
| JumpIfEquals _reference1_, _reference2_, _cell_address_ | Jumps to _cell_address_ (offset within cell size)  if operator by _reference1_ equals operator by reference _reference2_ |
| JumpIfEquals _register_, _number_, _cell_address_ | Jumps to _cell_address_ (offset within cell size)  if _register_ equals _number_ |
| Jump _cell_address_ | Jumps to _cell_address_ (offset within cell size) |
| SetRandomDirection _direction_register_ | Sets _direction_register_ to random value excluding Same |
| SwapIfEquals _reference1_, _reference2_, _reference3_ | Swaps content of _reference1_ with content of _reference3_ if operator by _reference1_ equals to operator by _reference2_ |
| SwapCell _direction_register_, _register_ | Swaps content of current cell starting with index stored in register with cell in specified direction. |
| CompareCurrentBlocks offset1=_register1_, offset2=_register2_, size=_register3_ | Compares current cell block [offset1; size) with [offset2; offset2 + size). Sets register_1 with index of first difference in first block and register_3 with the same index in second block. |

## Reserved words
| Reserved word  | Description                                         |
|----------------|-----------------------------------------------------|
| operator_index | Current executing instruction index inside cell     |
| size_of_cell   | Maximum number of operators in cell - 1024          |

## Turing completeness
Turing completeness, meaning potential to implement any algorithm, makes it available for self-replication to exist - it's arguably even stronger statement than required as we need just a subset of all algorithms - algorithm to replicate itself in memory.
Imperative language is Turing complete when it has branch operator and arbitrary number of variables. JumpIfEquals is branch operator and there are Number_of_Registers of variables available as per memory model.

Nonetheless let's consider some examples on how to implement self-replication in terms of Eeagl.

Here's one of possible self-replicating algorithms:
```
# Set register_1, 0 this is unnecessary - registers will be initialized with 0 on each execution
Set register_2, Space_For_Copy
CompareCurrentCellBlocks register_1, register_2, register_2 # CompareCurrentCellBlocks offset_1, offset_2, size
JumpIfEquals register_1, Space_For_Copy, Found

Start:
# register_1 - index of command we search for
# register_2 - index of command we check in other cells
# register_3 - index of where we put command if we've found it
# direction_register_1 - random direction excluding Same

Loop:
  Set register_2, 0
  SetRandomDirection direction_register_1

SearchForOperator:
  SwapIfEquals <direction_register_1, register_2>, <Same, register_1>, <Same, register_3>
  JumpIfEquals <direction_register_1, register_2>, <Same, register_1>, SearchForOperator_Next

  Increment register_2
  JumpIfEquals register_2, size_of_cell, NotFoundAround
  Jump SearchForOperator

SearchForOperator_Next:
  Increment register_3
  Increment register_1
  JumpIfEquals register_1, SpaceForCopy, Found
  Jump Loop
 
Found:
  Set register_3, Space_For_Copy
  SwapCell dir_register_1, register_3

NotFoundAround:
  Set register_3, 0
  SwapCell dir_register_1, register_3

End:
  Stop
Space_For_Copy:
```

## Considerations on vocabulary size
1. Let's assume that word is operator with specific arguments. "Set register_1, 1" is one word and "Set register_1, 2" is another
1. Vocabulary is set of all possible words in that case

So the vocabulary size is sum of word power of each operator - operator power is amount of all possible combinations of operator and its arguments. See docs/probabilities.xlsx for calculations on vocabulary sizes with different parameters. 

Basically here's the formula for vocabulary size:
Vocabulary_size = Power(Set) + Power(Increment) + Power(JumpIfEquals_reg) + Power(JumpIfEquals_ref) + Power(Jump) + Power(SetRandomDirection) + Power(SwapIfEquals) + Power(Stop) + Power(UnswappableFrom)

Vocabulary_size = Number_of_Registers * Power(Number) + Number_of_Registers + Number_of_Registers * Power(Number) * size_of_cell + Power_reference<sup>2</sup> * size_of_cell + size_of_cell + 1 + Power_reference<sup>3</sup> + 1 + Number_of_Directions<sup>2</sup>

Assume
Power_reference = (Number_of_Directions + Number_of_Direction_registers) * Number_of_Registers = 6 * Number_of_Registers

N.B. We've assume (Number_of_Directions + Number_of_Direction_registers) is constant and is 6 as there are predefined number of direction in 2d table and Number_of_Direction_registers is assumed minimal and 1.
The same with Number_of_Directions<sup>2</sup> = 25.

thus

Vocabulary_size = 216 * Number_of_Registers<sup>3</sup> + 36 * size_of_cell * Number_of_Registers<sup>2</sup> + Number_of_Registers * Power(Number) * size_of_cell + Number_of_Registers * Power(Number) + size_of_cell + Number_of_Registers + 27

O(Vocabulary_size) = Number_of_Registers<sup>3</sup> + size_of_cell * Number_of_Registers<sup>2</sup> + Number_of_Registers * Power(Number)

So vocabulary_size is very dependent on Number_of_Registers.

***
**Explanations on how to calculate power of JumpIfEquals_ref**
```
JumpIfEquals takes 3 arguments:
1. reference to comparable operator
2. reference to operator to compare to
2. cell_addr

It's required to multiply all possible variations of each argument in order to calculate all possible scenarios of calling JumpIfEquals with reference arguments:
Power(JumpIfEquals_ref) = Power(Reference) * Power(Reference) * size_of_cell
Power_reference = (Number_of_Directions + Number_of_Direction_registers) * Number_of_Registers


Let's consider example:
size_of_cell = 100 # there can only be 100 commands within 1 cell
Number_of_registers = 10 # register1..register10
Number_of_Directions = 5 # Left, Right, Up, Down, Same
Number_of_Direction_registers = 1

thus
Power(reference) = (Number_of_Directions + Number_of_Direction_registers) * Number_of_Registers = 600

Power(JumpIfEquals_ref) = 600 * 600 * 100 = 36 000 000 possible variants of how you can call JumpIfEquals_ref
```
See probabilities.xlsx for more formulas.
***

### Chance of generating self-replication cell
Probability = (1 &frasl; vocabulary_size)<sup>commands_to_self_replicate</sup>

The probability is very dependent on number of commands required to implement self-replication and is very low (1,3 x 10<sup>-132</sup>).
So the number one goal is to figure out how to improve that chance.
Here are the options I've come by

| Option | Description |
|--------|-------------|
| Parallelizing generation of cells | It's possible to parallelize generation of cells and so increase chances to get self-replicating cell. |
| Making each command in self-replication algorithm more common in environment comparing to other commands | Will do but it looks like a tautology - in order to create environment where self-replication is highly possible we directly adjust chances to generate such algorithm. |
| Figuring out if cell interactions help | It's unclear at this point if cell interactions in environment and active recombination will actually increase chances or the opposite. |

It seems like a goal of the experiment to make environmental rules of how cells interact with each other significantly increase chances of getting self-replication. If we can arrange that - it'll be perfect to actually parallelize cell execution to further increase probability. 

### Monte Carlo simulation - does cell interactions help?
Let's figure out if cell interaction process is better than just randomly drawing cell content. 
N.B. Cell interaction is crucial part of this experiment independently from generating self-replicating cell as it's required for self-replication to work.

Basically we need to define how cell interaction process affects getting specific sequence of commands in a cell so it's convenient to run a limited experiment with only a subset of our domain:
1. Only 2 cells (minimum for interaction to happen)
1. Only 2 directions
1. Subset of commands to run simulation on (how much is enough?)
1. Our goal is to generate this sequence of commands:
```
```
1. Run simulation N times each time getting probability of finding this sequence in any of K steps
1. Apply emperical rule
1. Calculate mean probability
1. Calculate standard_deviation = square_root_of(Sum(current_probability - mean_probability) / N)
1. 95% confidence level that this is what we'll get in real example: mean_probability +/- standard_deviation * 1,96 * 10 % 
1. Let's assume error margin must be less than 5%

The probability of generating this sequence from start is !!!!!!!!!!!!, let's run Monte Carlo simulation to figure out probability of getting this sequence after 1000 of iterations of emulation.

# Links
## Biology
1. [RNA world](https://en.wikipedia.org/wiki/RNA_world)
1. [Abiogenesis](https://en.wikipedia.org/wiki/Abiogenesis)
1. [Calculating The Odds That Life Could Begin By Chance](http://www.science20.com/stars_planets_life/calculating_odds_life_could_begin_chance)
1. https://en.wikipedia.org/wiki/Cell_membrane

## Self-replication
1. [John Von Neumann Theory of Self-replicating Automata](http://cba.mit.edu/events/03.11.ASE/docs/VonNeumann.pdf)
1. [Self-replicating machine](https://en.wikipedia.org/wiki/Self-replicating_machine)
1. [Cellular automation](https://en.wikipedia.org/wiki/Cellular_automaton)
1. [Conway's Game of Life](http://www.conwaylife.com/wiki/Conway%27s_Game_of_Life)
1. [Wireworld](https://en.wikipedia.org/wiki/Wireworld)

## Turing completeness
1. [Turing completeness](https://en.wikipedia.org/wiki/Turing_completeness)
1. [Turing tarpit](https://en.wikipedia.org/wiki/Turing_tarpit)