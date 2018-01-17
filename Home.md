The rules of inference implemented are as follows (using P and Q as variables for whatever constants are used in your proof):
1.	Implication elimination (->E): If both P->Q and P are True, then Q is True.
2.	Implication introduction (->I): If you have hypothesized P at the beginning of a (proof or) subproof, and in that subproof have derived Q, then you may leave that subproof and state that P -> Q. This is called discharging the hypothesis.
3.	Conjunction introduction (&I): If both P and Q are True, then P & Q is True.
4.	Conjunction elimination (&E): If P & Q is True, then P is True. If P & Q is True, then Q is True.
Used a prefix notation, representing P->Q as (if P Q) and P & Q as (and P Q). 

[http://danielschlegel.org/wp/teaching/csc344-spring-2017/csc344-assignment-3/](http://danielschlegel.org/wp/teaching/csc344-spring-2017/csc344-assignment-3/)

