
## Traveling Salesman Problem
A Ruby implementation using Genetic Programming.


This project was prompted by the Meetup event [ChicagoRuby Hack Night - Traveling Salesman Problem](http://www.meetup.com/ChicagoRuby/events/229245222/) based on the problem defined in [Rubeque - The Traveling Salesman ] (http://www.rubeque.com/problems/the-traveling-salesman)


_**CREDIT:**_

This is based on the following excellent Java implementation: [Applying a genetic algorithm to the traveling salesman problem](http://www.theprojectspot.com/tutorial-post/applying-a-genetic-algorithm-to-the-travelling-salesman-problem/5)
by Lee Jacobson.

There are some changes made to this implementation with respect to the original:

1. The specific problem definition assumes that the starting and ending point is (0,0).

2. A single point crossover between 2 parents is implemented instead of the 2 points crossover in the Java version.

3. Note the high Mutation rate of 70%.

Disclaimer: This is my first attempt at Ruby programming. I'm sure there are many ways to improve this program.


