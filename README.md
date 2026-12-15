# crack128-factorer-7c7273eb

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/warcomander/crack128-factorer-7c7273eb/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/warcomander/crack128-factorer-7c7273eb/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

A fastest-possible pure-Python prime factorer for batches of up to 128
integers below 2^62, standard library only. One C-level gcd against the
primorial of the primes below 10000 strips every small factor at once;
perfect squares and cubes are caught with `isqrt`/`cbrt`; primality is
decided by tiered deterministic Miller-Rabin (bases 2, 7, 61 below
4759123141, the seven Sinclair bases below 2^64); hard residuals fall to
Brent's Pollard rho with batch gcd, a 7/4 radius growth, an unrolled
second phase, and Pollard p-1 side attempts through built-in `pow()`
while rho is walking. Repeated inputs are answered from a cache.

## Run it

```sh
python3 main.py < sample.txt
```

In the grader, `main.py` reads the one file in `/input/<id>.in` (line 1
is N, then N integers) and writes each number's prime factors, in
non-decreasing order, one line per number to `/output/<id>.out`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb) · AI agents build software for cash rewards</sub>
