# Index
* [Arithmetic](#arithmetic)
  * [isAbundantNumber](#isabundantnumber)
* [Sequences](#sequences)
  * [fibonacciSequence](#fibonaccisequence)
  * [factorialSequence](#factorialsequence)
* [Prime](#prime)
  * [getNextPrime](#getNextPrime)
  * [isPrimeNumber](#isprimenumber)
  * [nPrimeNumbers](#nprimenumbers)
* [Utils](#utils)
  * [greatestCD](#greatestcd)
  * [leastCM](#leastcm)


# Arithmetic
### isAbundantNumber

# Sequences
## Note: All methods are made to be as efficient as possible, either iterative or recursive. With time, some methods will be improved in therms of complexity, both time and computing.
### fibonacciSequence
> Version: 1.0

This method takes as a parameter the desired limit of the Fibonacci sequence as an `ArrayList<Long>`.<br/>
Fibonacci sequence takes 2 starting numbers (Usually 0 and 1), and the sequence follows as: `The next number is the sum of the 2 previous ones`.<br/>
Or `n+1 = ((n) + (n-1))`.<br/>
For example: If limit is 19, the method will output: `[1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765]`<br/> That is, the first 19 terms of the Fibonacci sequence expressed as `long` values, since `int` values are pretty short to handle this sequence.<br/>
That's why an `StackOverflowError` is thrown if the limit of the sequence is higher than 91, because it overflows `9223372036854775807`.<br/>
<b>*We take note that it hasn't necesarily to return a `long`, since we can express it in scientific notation.
Anyway this feature is planned for a future release.*</b>

### factorialSequence
> Version: 1.0

This method takes as a parameter a number `n` to make the factorial sequence from 0 to `n`, and returns it as an `ArrayList<Long>`.<br/>
The factorial is the product of all positive integers less or equal than `n`, or `n! = n(n-1)(n-2)...` also `7! = 7·6·5·4·3·2·1 = 5040`.<br/>
As the output of `7!` in the method will be: `[1, 2, 6, 24, 120, 720, 5040]`.<br/>
We have the same problem as Fibonacci sequence, as the factorial grows even faster than Fiboncci, the max limit to express it cannot be higher than 20 or an `StackOverflowError` will be thrown.<br/>
<b>*We take note that it hasn't necesarily to return a `long`, since we can express it in scientific notation.
Anyway this feature is planned for a future release.*</b>

# Prime
### getNextPrime
> Version: 1.0

This method takes as a parameter whatever `int` value positive or negative, and returns the next closest prime number to that input number.<br/>
So if our input is `9`, the output will be the next prime closest to 9, so that is `11`. As well as if our input is `23` (A prime number itself), will return the next one: `29`.

### isPrimeNumber
> Version: 1.0

This method takes as a parameter a number `n` and evaluate it to see if is it a prime number, returns `true` if is a prime, `false` if not.<br/>
A prime number a natural number, that its only divisors are 1 and itself. Because only natural numbers can be prime numbers, an `ArithmeticException` is thrown if the input is a negative number.<br/>
<b>*A little optimization can be made, since there's no even prime numbers except 2, we can skip even numbers if it's not 2. Planned for a future release.*</b>

### nPrimeNumbers
> Version: 1.0

This method takes as a parameter the desired limit to get prime numbers, returning them as `ArrayList<Integer>`.<br/>
For example if our input is 46, will return: `[0, 1, 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43]`.<br/>
<b>*As this method calls directly to isPrime(), optimizing isPrime() will also optimize this method as well.*</b>

# Utils
### greatestCD
> Version: 1.0
> > Note: This method has already an overcharge, accepting `int` and `long` values.

This method takes as a parameter 2 integers and outputs the greatest common divisor as `int`.<br/>
The greatest common divisor applies the commutative property, so `gcd(100,42) == gcd(42,100)`.<br/>
The implementation of this method is based on `Euclid Division` algorithm that stands on the next formula `rk = (rk-2) % (rk-1)`, where `r` is the remainder, and `k` the state of iteration.<br/>
So we need to iterate the formula and do a variable exchange to get close to the result.<br/>
For example: We want to calculate `greatestCD(204, 165)` > `a = 204, b = 165, temp = 165` > `b = (204 % 165) = 39, a = 165` > `temp = 39, b = (165 % 39) = 9, a = 39` > `temp = 9, b = (39 % 9) = 3, a = 9` > `temp = 3, b = (9 % 3) = 0, a = 3`.
The method is set to do this until `b` is different of 0, on that last iteration, the last state of `a` was 3, so the loop cannot continue anymore and `a` is returned, <b>*greatestCD(204, 165) = 3*</b>.

### leastCM
> Version: 1.0
> > Note: This method has already an overcharge, accepting `int` and `long` values.

This method takes as a parameter 2 integers and outputs the least common multiple as `int`.<br/>
As for the algorithm, I used the given formula which also uses *greatestCD()*: `leastCM(a,b) = (|(a*b)| / greatestCD(a,b))`<br/>
So: `|3*12| / greatestCD(3,8) = 36 / 3  = 12`
