# How does the Score algorithm work?
The score algorithm works by looking at all the tests for a certain component
and doing the following. The tests are running various common data structure
functions. It's a good test for the simple fact that in every common application,
they use internally one of these data structures. For example, _computing the digits_
of **pi** is another good test because its universally the _same algorithm for any language_
and also a CPU intensive task.

> Note: The score will vary immensely on which type of test you will do in the CPU because
you will have the option to run a single threaded test, and a multi threaded test.

## Factors for determining the _SCORE_

### How long it took to perform that test given (n) iterations.
`n represents the number of iterations.`

### > How much iterations performed per second.
`12,405 iterations per second.`
### > How much iterations performed per tick ().
`3.7 iterations per tick.`
> Note: depending on the test, it's either per second or tick.

### > Total execution time of all tests.

## What to do with this information.
Each one of those factors has a weight and based on the weight and comparing the the average
specs.

***

# Average specifications and bench marking for the base computer.
Score: 50
`CPU: N/A`
`GPU: N/A`
`RAM: N/A`
`SSD: N/A`
`HDD: N/A`
`OS: N/A`