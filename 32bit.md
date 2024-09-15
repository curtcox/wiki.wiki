This page is to document a virtual machine concept that is:
- simple
- scalable
- highly parallel
- easy to implement
- hardware independent

The thought is this might be useful for evolutionary programming.

# Values
Values are 32 bit numbers.

# Nodes
Each node is identified by a unique value. Nodes:
- Independently execute instructions
- Have a memory of values where each value is uniquely identified by a value.
- In other words, a 32bit address space of 32 bit words.
- All use the same instruction set.
- Operate deterministically
- Share a common clock

# Clock
The clock needs to be accurate enough to keep the system deterministic.
It can be a distributed clock.
It doesn't need to be particularly tied to the current time anywhere.

# Instructions
Instructions need to completely specify 3 things.
- what inputs are used
- what outputs are used
- where execution will continue after the instruction

Additionally, some notion of instruction cost like cycles needs to be kept
in order to allow for expensive instructions while encouraging cheap ones.

# IO
- within nodes
 - instructions can read and write 
- between nodes
 - instructions can read and write
- outside of the VM
 - an external mechanism an be used to read or write any node value at any time
 - the design is silent on exactly how this happens
 - in practice, programs will designate specific node words to IO

# Implementation

# State space
- 32 bits of nodes
- 32 bits of value space
- 32 bits for each value
- 96 bits of total state space roughly 10^29 possible states

# Scalability
This design is probably difficult to implement efficiently at any scale, however, it can be scaled in many ways:
- hardware -- simply adding networked machines
- bit size -- this conception is 32 bits, but that is somewhat arbitrary. 8, 16, and 64 all work similarly.
- levels -- let's call a value of nodes a cluster. This could easily be extended to a value of clusters.

# Programming
- [[P]]
- [[Evolutionary Programming]]

# See
- [[Evolutionary Programming]]
- [[Specs]]