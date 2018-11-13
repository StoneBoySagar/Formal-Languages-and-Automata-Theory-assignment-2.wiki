## ( L1 , L2 ) = { w1v1w2v2...wmvm : w1w2...wm ∈ L1 , v1v2...vm ∈ L2
## , for all wi , vi Σ* ∈ }
***


_**solution:**_

Let DL1 = (QL1, Σ, δL1, qL1, FL1) and DL2 = (QL2, Σ, δL2, qL2, FL2) be two DFAs that recognize L1 and L2, respectively. 

However, the key difference is that D may now switch from running DL1 and running DL2 after each character is read. To allow this flexibility and simplify the construction, we design an NFA N = (Q, Σ, δ, q, F) that recognizes the shuffle of L1 and L2 instead of directly designing a DFA.

 At any time, N needs to keep track of the current states of DL1 and DL2. Then, when a character is read, N may make a move in DL1 or DL2 accordingly. After the whole string is processed, if both DFAs are in the accept states, the input string is accepted; otherwise, the input string is rejected. In addition, N should also accept the empty string. 

Formally, the NFA N can be defined as follows:
***

 (a) Q = (QL1 × QL2) ∪ {q0}, where QL1 × QL2 keeps track of all possible current states of DL1 and DL2, and q0 denotes the state when nothing is read. 

(b) q = q0. 

(c) F = (FL1 × FL2) ∪ {q0}, which states that N accepts the string if both DL2 and DL2 are in accept states, or N accepts the empty string. 

(d) δ is as follows: 

i. δ(q0, ε) = (q L1, qL2), which states that at the start state q0, N can make DL1 in qL1 and DL2 in qL2 without reading anything. 

ii. (δL1 (x, a), y) ∈ δ((x, y), a), which states that if current state of DL1 is x, the current state of DL2 is y, then when a is read as the next character, we can change the current state of L1 to δL1(x, a), while the current state of L2 is not changed. 

iii. Similarly, (x, δL2 (y, a)) ∈ δ((x, y), a).

***
