This is only an idea on how to restrict goals so that some problems will never occur.

# Idea
We declare goals which have a freq < 0.5 as **invalid**, thus they must **never** be present in memory.<br />
We call this constraint *"Neg Neg Goal Constant"*, because it prevents negated negative goals.<br />
<br />
More formally:<br />
`goals = {G | G.freq >= 0.5}`<br />
<br />
An Implementation has to maintain this constraint by negating goals if `G.freq < 0.5` when the goal gets presented to the system as input or when it is derived.<br />

# Implementation status
not yet implemented