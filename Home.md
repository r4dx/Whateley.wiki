

# Abstract
Whateley project's main aim is to define the minimum rules needed to create an environment in which self-replication is possible and once achieved is dominating. The major inspiration for this project is [Abiogenesis](https://en.wikipedia.org/wiki/Abiogenesis) theories such as [RNA world](https://en.wikipedia.org/wiki/RNA_world). What is minimal requirements for environment in order to create self-replicating mechanisms? Are self-replication and randomness is the only key elements for starting a natural selection?

# Method
One of the interesting and easily implemented models describing environment in question is 2 dimensional table - each cell is executable program.
Table represents "space", each cell represents "molecule" and each operation is "atom".
First we create random table with random operations inside each cell and then start to execute cells left-to-right top-to-bottom.
Two required parameters in order for self-replication to exist are Turing completeness of language executed in each cell and ability for cells to interact. 

Let's also assume that each operation is undivided, can't be just copied or overridden - only moved to another place. This will allow us to restrict existence of molecules that override any environment they're in and will allow natural selection in general.

Another thing seems required for natural selection is place for randomness - it'll be one and only one self-replication molecule in the end with all it's flaws if there's not for randomness.

# Language - minimal set of operations

## Registers

## Operations

1. CompareAndSwap
2. Increment
3. Decrement

## Turing completeness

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