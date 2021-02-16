# Sequences
* fibonacciSequence
> Author: VICamaraPrg
> > Version: 1.0
> > > Performance: 

This method takes as a parameter the desired limit of the Fibonacci sequence as an `ArrayList<Long>`.<br/>
For example: If limit is 19, the method will output: `[1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765]`<br/> That is, the first 19 terms of the Fibonacci sequence expressed as `long` values, since `int` values are pretty short to handle this sequence.<br/>
That's why an `StackOverflowError` is thrown if the limit of the sequence is higher than 91, it overflows `9223372036854775807`.