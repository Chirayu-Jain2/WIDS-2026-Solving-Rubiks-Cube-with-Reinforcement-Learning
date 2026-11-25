# Week 1: Multi-Armed Bandits

Welcome to your first real RL problem!

## The Problem and a Basic Overview of Multi-Armed Bandits

You walk into a casino with k slot machines (the "arms"). Each machine pays out a random reward, but some are better on average than others, and you don't know which. You get, say, 1,000 pulls. How do you win as much as possible?

Every pull, you face a choice:

- Exploit: pull the machine that looks best so far.
- Explore: try another machine, in case it's actually better.

Only exploiting can lock you onto a bad machine forever. Only exploring wastes pulls on machines you already know are bad. Balancing the two is the exploration vs exploitation trade-off, and it shows up in every RL problem, including our Rubik's Cube.

## Key Ideas

Action values: the true value of an action a is the average reward it gives, written q\*(a). We don't know it, so we estimate it as Q(a): the average of the rewards we've seen from that arm so far.

Incremental update: instead of storing every reward, update the average after each pull:

```
Q(a) ← Q(a) + (1 / N(a)) · [ reward − Q(a) ]
```

where N(a) is how many times you've pulled arm a. This "old estimate + step size × error" shape is the heart of almost every RL algorithm you'll see in this course.

Prove this.

ε-greedy: the simplest way to balance the trade-off.
- With probability 1 − ε: pick the arm with the highest Q(a) (exploit).
- With probability ε: pick a random arm (explore).

Smarter tricks (also in the chapter):
- Optimistic initial values: start every Q(a) high, so the agent is "disappointed" into trying everything.
- Upper Confidence Bound (UCB): explore arms you're uncertain about, not just random ones.

## Reading

Read Chapter 2 (Multi-armed Bandits) of Sutton & Barto. The book is in the Resources folder: [`Sutton & Barto - Reinforcement Learning.pdf`](../Resources/Sutton%20%26%20Barto%20-%20Reinforcement%20Learning.pdf)

| Section | Topic | Priority |
|---|---|---|
| 2.1 – 2.4 | Bandit problem, action values, the 10-armed testbed, incremental updates | Must read |
| 2.5 – 2.7 | Changing problems, optimistic initial values, UCB | Must read |
| 2.8 – 2.10 | Gradient bandits, contextual bandits, summary | Optional |

> Section 2.3 (the 10-armed testbed) is worth reading slowly: Figure 2.2 is the plot you'll be recreating.

## Task


---

<sub>*Reinforcement Learning: An Introduction* (2nd ed.) © 2018 Richard S. Sutton and Andrew G. Barto, shared unmodified under the [CC BY-NC-ND 2.0](https://creativecommons.org/licenses/by-nc-nd/2.0/) license. Official free copy: [incompleteideas.net](http://incompleteideas.net/book/the-book-2nd.html).</sub>
