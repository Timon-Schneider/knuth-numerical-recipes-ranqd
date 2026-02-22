# ranqd1 & ranqd2. Knuth's Quick and Dirty RNG

A minimal C implementation of the **ranqd1** and **ranqd2** random number
generators, as described in *Numerical Recipes in C* (Press, Teukolsky,
Vetterling & Flannery), based on constants suggested by Donald Knuth and
H.W. Lewis.

## How I Found This

I first heard about this generator watching
[How Does Animal Crossing Generate Your Town?](https://www.youtube.com/watch?v=TzIzyC-I-ZQ)
on YouTube. I found it interesting enough to go track down the book and test
it out myself. I especially like **ranqd2**, which produces a float between
0.0 and 1.0.

## The Code

```c
#include <stdio.h>
#include <stdint.h>
#include <time.h>

uint32_t ranqd1(uint32_t *idum) {
    *idum = 1664525U * (*idum) + 1013904223U;
    return *idum;
}

float ranqd2(uint32_t *idum) {
    static const uint32_t jflone = 0x3f800000;
    static const uint32_t jflmsk = 0x007fffff;
    uint32_t itemp;
    *idum = 1664525U * (*idum) + 1013904223U;
    itemp = jflone | (jflmsk & (*idum));
    return (*(float *)&itemp) - 1.0f;
}

int main(void) {
    uint32_t state = (uint32_t)time(NULL);

    printf("Random integer: %u\n", ranqd1(&state));
    printf("Random float:   %f\n", ranqd2(&state));

    return 0;
}
```

## Usage

```bash
gcc -o rand rand.c && ./rand
```

To use in your own project, copy either function, declare a `uint32_t` for
the state, seed it with anything you like (e.g. `time(NULL)`), and call it
whenever you need a number.

## Notes

- `uint32_t` is used instead of `unsigned long` from the original book since
  `unsigned long` is 64 bits on modern systems and would break the algorithm.
- `ranqd2` relies on IEEE floating point representation, which is standard
  on virtually all modern hardware.
- VAX specific constants from the book have been omitted.

## Source

*Numerical Recipes in C: The Art of Scientific Computing*, 2nd Edition.
Press, Teukolsky, Vetterling & Flannery. Section 7.1.
