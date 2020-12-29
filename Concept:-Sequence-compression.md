TODO - defragment, document the python prototype with it, write script to pull out literate programming to *.md file and dump it here

# Justification
one notate about "term complexity" in NAR(S) / NAL, "term complexity" was in all to me known implementations a integer but maybe a real number makes a lot of sense <br />
then it would directly map to bits (how many bits does it need to store the information in a compressed way) in a information theoretic sense <br />
but I've used a "strange"(as unusual, didn't see it in any implementation or theory) "virtual" complexity "measure"(I don't find a better word for it, it's not a real measure) as a real number which counts how much information was conveyed over time <br />
mainly for AIKR reasons <br />
I let it decay, it would be equal to the counter of observations if no decay was necessary to put it under AIK <br />
the more often it was observed the less bits it would need to encode <br />
but it's not possible to store all counters for all encounted (sub)sequences, so some decay is necessary <br />
and removing of the items with the lowest counts as usual <br />
(note here that it's different from the budget of a concept too) <br />
budget tells how useful the item is expected to be to the future system <br />
while this discussed "virtual" complexity measure how much information is conveyed by the sequence <br />

# Ex:
about the compression for perception

lets say the agent perceives the events A IS C   and laters A B IS D, how should it perceive the first sequence(A, IS, C) as something more general and the later sequence (A, B, IS, D) as something more general. There is clearly a deeper structure (#0, IS, #2) but how to uncover it and what are the reasons for the conclusion. <br />
One way I am and need to experiment with is the following: <br />
a) build possible perceptions as sequences with sub-sequences of the original sequence and introduce variables to let it generalize structures <br />
b) decide on how the original sequence is perceived only based on how often the "view" of the sequence with vars was perceived. <br />
<br />
so first perception of sequence (A, IS, C) leads to the following candidates (cnt = absolute observation count over lifetime of agent)<br />
(A, IS, C) cnt=1<br />
(#0, IS, C) cnt=1<br />
(A, IS, #2) cnt=1<br />
(#0, IS, #2) cnt=1<br />
(#0, #1, C) cnt=1<br />
etc.<br />
so after perciving (A, IS, C) it can also be perceived as either of these candidates, just because the counters have all the same value<br />
<br />
but what happens when (A, B, IS, D) is later perceived?<br />
then it builds also a possible "unifcation" with subsequences (#0, IS, #2) and bumps the counter to<br />
(#0, IS, #2) cnt=2<br />
it then can clearly perceive n (A, B, IS, D) as ((A, B), IS, D) because (#0, IS, #2) has the highest counter (2) of all fitting known variants<br />
the same selection can't be made if only complexity is considered among the candidates<br />
only the information theoretic aspects matter for this compression, (candidates with a higher cnt encode something which needs less bits than something which is encoded with something with a lower cnt)<br />
while the "term complexity" ignores this consideration completely<br />
# Properties of the process
* runs under AIKR
* latency to compress is relativly low on current machines
* finds good enough compressions for current small scale experiments
# References
[Universal Artificial Intelligence](http://www.hutter1.net/ai/uaibook.htm) - Hutters assumption is that "better compressors lead to AGI", related to this work because this is a compressor with a information theoretic motivation