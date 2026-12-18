---
layout: post
title: "The Drunkard's Walk, With Walls"
---

A drunk man leaves a bar and starts walking. Every step he takes is random, which means he has no memory of where he came from and no idea where he is going. The question here is whether he will ever get back to the bar, and the answer turns out to depend on the number of dimensions he walks in. In this post I work out some of the mathematics of this drunkard's walk, then put the drunkard into a corridor, a room and a box with walls and obstacles, and simulate what happens with Python.

## 1. The drunkard's walk as a Markov chain

### One dimension

Place the drunkard on a straight street with the bar at position $$0$$. At every step he moves one unit to the right or one unit to the left, each with probability $$1/2$$, independently of all earlier steps. If $$\xi_i = \pm 1$$ denotes his $$i$$-th step, his position after $$n$$ steps is

$$X_n = \xi_1 + \xi_2 + \cdots + \xi_n, \qquad X_0 = 0.$$

The sequence $$X_0, X_1, X_2, \ldots$$ is a Markov chain, which means that his next position depends only on his current position and not on how he got there, so that

$$P(X_{n+1} = j \mid X_n = i, X_{n-1}, \ldots, X_0) = P(X_{n+1} = j \mid X_n = i) = p(i, j),$$

with transition probabilities

$$p(i, i+1) = p(i, i-1) = \tfrac{1}{2}, \qquad p(i, j) = 0 \text{ otherwise}.$$

In $$d$$ dimensions the drunkard lives on the lattice $$\mathbb{Z}^d$$ and at every step picks one of the $$2d$$ directions $$\pm e_1, \ldots, \pm e_d$$ with equal probability, so $$p(x, x \pm e_k) = \frac{1}{2d}$$. For $$d = 2$$ he walks on a city grid, and for $$d = 3$$ he becomes a drunk bird.

### Distribution after $$n$$ steps

To be at position $$k$$ after $$n$$ steps in one dimension, he must take $$r$$ steps to the right and $$n - r$$ steps to the left with $$r - (n - r) = k$$, so $$r = \frac{n+k}{2}$$. Each sequence of $$n$$ steps has probability $$2^{-n}$$, and $$\binom{n}{r}$$ sequences contain exactly $$r$$ right steps. Therefore

$$P(X_n = k) = \binom{n}{\frac{n+k}{2}} 2^{-n} \quad \text{if } n + k \text{ is even}, \qquad P(X_n = k) = 0 \quad \text{otherwise}.$$

His mean position stays at the bar, $$E[X_n] = \sum_i E[\xi_i] = 0$$, but he still drifts away from it. Since $$\xi_i^2 = 1$$ and $$E[\xi_i \xi_j] = E[\xi_i] E[\xi_j] = 0$$ for $$i \neq j$$,

$$E[X_n^2] = \sum_{i} E[\xi_i^2] + \sum_{i \neq j} E[\xi_i \xi_j] = n,$$

so after $$n$$ steps his typical distance from the bar is of order $$\sqrt{n}$$.

### Pólya's theorem

Pólya's theorem determines whether the drunkard gets back to the bar. Let $$u_{2n} = P(X_{2n} = 0)$$ be the probability that he is at the bar after $$2n$$ steps (he can only be there after an even number of steps). In one dimension the formula above gives

$$u_{2n} = \binom{2n}{n} 2^{-2n} \approx \frac{1}{\sqrt{\pi n}},$$

where the approximation follows from Stirling's formula, $$\binom{2n}{n} \approx \frac{4^n}{\sqrt{\pi n}}$$.

Let $$f$$ be the probability that he ever returns to the bar. Each time he is at the bar, the Markov property implies that the rest of his walk is a new walk starting from the bar, so the probability of at least $$m$$ returns is $$f^m$$. The total number of returns $$R$$ therefore satisfies

$$E[R] = \sum_{m \geq 1} P(R \geq m) = \sum_{m \geq 1} f^m = \begin{cases} \dfrac{f}{1-f} & f < 1, \\[2mm] \infty & f = 1. \end{cases}$$

On the other hand, $$R$$ counts the times $$2n$$ at which he is at $$0$$, so $$E[R] = \sum_{n \geq 1} u_{2n}$$. Combining the two expressions,

$$\text{he returns with probability } 1 \iff \sum_{n \geq 1} u_{2n} = \infty.$$

In one dimension the series $$\sum_n \frac{1}{\sqrt{\pi n}}$$ diverges, so the drunkard always gets back to the bar.

In two dimensions, rotate the grid by $$45°$$ and consider $$U_n = x_n + y_n$$ and $$V_n = x_n - y_n$$. A step $$(\pm 1, 0)$$ or $$(0, \pm 1)$$ changes $$(U, V)$$ by $$(\pm 1, \pm 1)$$, with all four sign combinations equally likely. Hence $$U$$ and $$V$$ are two independent one-dimensional walks, and he is at the origin exactly when both of them are at $$0$$, which gives

$$u_{2n} = \left( \binom{2n}{n} 2^{-2n} \right)^2 \approx \frac{1}{\pi n}.$$

The harmonic series $$\sum \frac{1}{n}$$ diverges, so in two dimensions he also gets back to the bar with probability $$1$$.

In three dimensions no such trick is available, but the same type of estimate (the local central limit theorem) gives

$$u_{2n} \approx 2 \left( \frac{3}{4 \pi n} \right)^{3/2}.$$

The series $$\sum n^{-3/2}$$ converges, so $$f < 1$$ and there is a positive probability that the drunk bird never returns. The exact value is $$f \approx 0.3405$$.

This is Pólya's theorem (1921). The simple random walk returns to its starting point with probability $$1$$ in one and two dimensions, and with probability less than $$1$$ in three or more dimensions. Shizuo Kakutani summarised it by saying that a drunk man will always find his way back, but a drunk bird may get lost forever.

## 2. Adding walls

In the rest of this post the drunkard walks in a corridor (1D), a room (2D) or a box (3D). The room and the box are enclosed by walls and contain obstacles at randomly chosen inner cells. As before, the bar is the cell where he starts. Each step follows the rule below.

1. Pick one of the $$2d$$ directions with equal probability.
2. If the cell in that direction is open, step there.
3. If that cell is a wall or an obstacle, step one cell in the opposite direction instead.
4. If the opposite cell is also blocked, stay in place for this step.

For example, in a corridor with open sites $$0, 1, \ldots, L$$, choosing "left" at site $$0$$ moves him to site $$1$$.

The next position still depends only on the current one, so the walk is again a Markov chain, now on the finite set $$S$$ of open cells reachable from the start. In one dimension its transition probabilities are

$$p(0, 1) = 1, \qquad p(L, L-1) = 1, \qquad p(k, k \pm 1) = \tfrac{1}{2} \quad (0 < k < L).$$

### Returning to the bar with walls

Because $$S$$ is finite, the drunkard gets back to the bar with probability $$1$$ in every dimension. From any cell there is a path back to the bar of at most $$\lvert S \rvert$$ steps, and the walker follows it with probability at least $$\delta = (2d)^{-\lvert S \rvert} > 0$$. In every block of $$\lvert S \rvert$$ steps he therefore gets back to the bar with probability at least $$\delta$$, and the probability of not having returned after $$k$$ such blocks is at most $$(1 - \delta)^k \to 0$$.

A stronger statement holds. A finite Markov chain in which every state can reach every other state has a unique stationary distribution $$\pi$$, defined by

$$\pi(y) = \sum_{x \in S} \pi(x) \, p(x, y) \quad \text{for every } y, \qquad \sum_{y} \pi(y) = 1,$$

and $$\pi(y)$$ equals the long-run fraction of time the walker spends at $$y$$.

### Kac's formula

For a state $$x$$, define the return time

$$T_x = \min\{\, n \geq 1 \mid X_n = x \,\},$$

the first step $$n \geq 1$$ at which the walker is at $$x$$, given that he starts at $$X_0 = x$$. Kac's formula states that, for a finite Markov chain in which every state can reach every other state,

$$E[T_x \mid X_0 = x] = \frac{1}{\pi(x)}.$$

The reason is that the walker spends a fraction $$\pi(x)$$ of his time at $$x$$. Over a long walk of $$N$$ steps he therefore visits $$x$$ about $$N \pi(x)$$ times, and the average gap between two consecutive visits is about $$\frac{N}{N \pi(x)} = \frac{1}{\pi(x)}$$ steps. Taking $$x$$ to be the bar, the formula gives the mean number of steps the drunkard needs to get back to the bar.

### Exact solution in the corridor

In one dimension $$\pi$$ can be found by hand. The candidate is

$$\pi(0) = \pi(L) = \frac{1}{2L}, \qquad \pi(k) = \frac{1}{L} \quad (0 < k < L).$$

Site $$0$$ can only be reached from site $$1$$, and $$\pi(1) \cdot \frac{1}{2} = \frac{1}{2L} = \pi(0)$$. Site $$1$$ is reached from site $$0$$ with probability $$1$$ and from site $$2$$ with probability $$\frac{1}{2}$$, giving $$\pi(0) \cdot 1 + \pi(2) \cdot \frac{1}{2} = \frac{1}{2L} + \frac{1}{2L} = \frac{1}{L}$$. An inner site $$k$$ gives $$\pi(k-1) \cdot \frac{1}{2} + \pi(k+1) \cdot \frac{1}{2} = \frac{1}{L}$$. Sites $$L - 1$$ and $$L$$ work in the same way as sites $$1$$ and $$0$$, and the total is $$2 \cdot \frac{1}{2L} + (L-1) \cdot \frac{1}{L} = 1$$.

With the bounce-back rule the walker therefore spends half as much time at each end site as at any inner site, and by Kac's formula he needs on average $$L$$ steps to return to an inner starting site.

## 3. The code

All the code uses `numpy` and `matplotlib`. The blocks below should be run in order, since later blocks use functions defined in earlier ones.

### 3.1 The corridor in one dimension

```python
import numpy as np
import matplotlib.pyplot as plt

random_generator = np.random.default_rng(seed=2026)


def walk_with_walls_1d(number_of_steps, corridor_length, start_position, random_generator):
    """Random walk on the sites 0, 1, ..., corridor_length.
    If a step would leave the corridor, the walker steps the opposite way instead."""
    positions = np.empty(number_of_steps + 1, dtype=int)
    positions[0] = start_position
    current_position = start_position
    for step_index in range(1, number_of_steps + 1):
        step = random_generator.choice([-1, 1])
        proposed_position = current_position + step
        if proposed_position < 0 or proposed_position > corridor_length:
            proposed_position = current_position - step  # bounce back
        current_position = proposed_position
        positions[step_index] = current_position
    return positions


corridor_length = 20
positions_1d = walk_with_walls_1d(number_of_steps=1000, corridor_length=corridor_length,
                                  start_position=10, random_generator=random_generator)

figure, axes = plt.subplots(figsize=(8, 3.5))
axes.plot(positions_1d, linewidth=0.8)
axes.axhline(0, color="black", linewidth=2)
axes.axhline(corridor_length, color="black", linewidth=2)
axes.set_xlabel("step")
axes.set_ylabel("position")
axes.set_title("1D walk in a corridor with walls at 0 and 20")
figure.tight_layout()
plt.show()
```

![1D walk](/images/random_walk/walk_1d.png)

### 3.2 The room in two dimensions

The function `make_room` builds the room in any dimension. The outer layer of cells is the wall, and `number_of_obstacles` randomly chosen inner cells are blocked. The function `walk_with_walls` applies the four-step rule above.

```python
def make_room(room_size, dimension, number_of_obstacles, start_cell, random_generator):
    """Boolean grid: True means blocked.
    The outer layer of cells is a wall; some random interior cells are obstacles."""
    blocked = np.zeros((room_size,) * dimension, dtype=bool)
    for axis in range(dimension):
        index_low = [slice(None)] * dimension
        index_high = [slice(None)] * dimension
        index_low[axis] = 0
        index_high[axis] = room_size - 1
        blocked[tuple(index_low)] = True
        blocked[tuple(index_high)] = True
    placed_obstacles = 0
    while placed_obstacles < number_of_obstacles:
        cell = tuple(random_generator.integers(1, room_size - 1, size=dimension))
        if cell != tuple(start_cell) and not blocked[cell]:
            blocked[cell] = True
            placed_obstacles += 1
    return blocked


def unit_steps(dimension):
    """The 2 * dimension possible steps, e.g. (1,0), (-1,0), (0,1), (0,-1) in 2D."""
    steps = []
    for axis in range(dimension):
        for sign in (1, -1):
            step = np.zeros(dimension, dtype=int)
            step[axis] = sign
            steps.append(step)
    return np.array(steps)


def walk_with_walls(number_of_steps, blocked, start_cell, random_generator):
    """Random walk on the open cells of `blocked`.
    If the chosen step hits a blocked cell, the walker steps the opposite way instead.
    If that cell is blocked too, the walker stays where it is for this step."""
    dimension = blocked.ndim
    possible_steps = unit_steps(dimension)
    positions = np.empty((number_of_steps + 1, dimension), dtype=int)
    positions[0] = start_cell
    current_cell = np.array(start_cell)
    for step_index in range(1, number_of_steps + 1):
        step = possible_steps[random_generator.integers(len(possible_steps))]
        proposed_cell = current_cell + step
        if blocked[tuple(proposed_cell)]:
            proposed_cell = current_cell - step  # bounce back
            if blocked[tuple(proposed_cell)]:
                proposed_cell = current_cell     # both ways blocked: stay
        current_cell = proposed_cell
        positions[step_index] = current_cell
    return positions


room_size_2d = 23  # 21 x 21 open interior plus the wall
start_cell_2d = (11, 11)
blocked_2d = make_room(room_size_2d, dimension=2, number_of_obstacles=40,
                       start_cell=start_cell_2d, random_generator=random_generator)
positions_2d = walk_with_walls(number_of_steps=3000, blocked=blocked_2d,
                               start_cell=start_cell_2d, random_generator=random_generator)

figure, axes = plt.subplots(figsize=(6, 6))
axes.imshow(blocked_2d.T, origin="lower", cmap="Greys")
axes.plot(positions_2d[:, 0], positions_2d[:, 1], linewidth=0.6, color="tab:blue")
axes.plot(*start_cell_2d, marker="o", color="tab:red", label="start")
axes.set_title("2D walk in a room with random obstacles (black)")
axes.legend(loc="upper right")
figure.tight_layout()
plt.show()
```

![2D walk](/images/random_walk/walk_2d.png)

### 3.3 The box in three dimensions

The same two functions work in three dimensions.

```python
room_size_3d = 13  # 11 x 11 x 11 open interior plus the wall
start_cell_3d = (6, 6, 6)
blocked_3d = make_room(room_size_3d, dimension=3, number_of_obstacles=120,
                       start_cell=start_cell_3d, random_generator=random_generator)
positions_3d = walk_with_walls(number_of_steps=3000, blocked=blocked_3d,
                               start_cell=start_cell_3d, random_generator=random_generator)

interior_obstacles = np.argwhere(blocked_3d[1:-1, 1:-1, 1:-1]) + 1  # skip the outer wall

figure = plt.figure(figsize=(7, 6))
axes = figure.add_subplot(projection="3d")
axes.plot(positions_3d[:, 0], positions_3d[:, 1], positions_3d[:, 2], linewidth=0.5)
axes.scatter(interior_obstacles[:, 0], interior_obstacles[:, 1], interior_obstacles[:, 2],
             color="black", marker="s", s=12, label="obstacles")
axes.scatter(*start_cell_3d, color="tab:red", s=40, label="start")
axes.set_xlim(0, room_size_3d - 1)
axes.set_ylim(0, room_size_3d - 1)
axes.set_zlim(0, room_size_3d - 1)
axes.set_title("3D walk in a box with random obstacles")
axes.legend(loc="upper left")
figure.tight_layout()
plt.show()
```

![3D walk](/images/random_walk/walk_3d.png)

## 4. Pólya's theorem in simulation

To test Pólya's theorem, 4000 drunkards each walk 20000 steps, and for every $$n$$ the code records the fraction of them that have been back to the bar at least once within the first $$n$$ steps. This is done once with no walls and once in the corridor, room and box from section 3, starting from their middle cells.

```python
def fraction_returned_free(dimension, number_of_walkers, number_of_steps, random_generator):
    """Many independent walks with no walls, all starting at the origin.
    Returns, for every step n, the fraction of walkers that have come back to the origin
    at least once within the first n steps."""
    possible_steps = unit_steps(dimension)
    positions = np.zeros((number_of_walkers, dimension), dtype=int)
    has_returned = np.zeros(number_of_walkers, dtype=bool)
    fraction_returned = np.empty(number_of_steps)
    for step_index in range(number_of_steps):
        chosen = random_generator.integers(len(possible_steps), size=number_of_walkers)
        positions += possible_steps[chosen]
        has_returned |= np.all(positions == 0, axis=1)
        fraction_returned[step_index] = has_returned.mean()
    return fraction_returned


def fraction_returned_with_walls(blocked, start_cell, number_of_walkers, number_of_steps,
                                 random_generator):
    """Same as above, but every walker moves inside the room `blocked`
    with the bounce-back rule."""
    dimension = blocked.ndim
    possible_steps = unit_steps(dimension)
    start = np.array(start_cell)
    positions = np.tile(start, (number_of_walkers, 1))
    has_returned = np.zeros(number_of_walkers, dtype=bool)
    first_return_step = np.full(number_of_walkers, -1)
    fraction_returned = np.empty(number_of_steps)
    for step_index in range(number_of_steps):
        steps = possible_steps[random_generator.integers(len(possible_steps),
                                                         size=number_of_walkers)]
        proposed = positions + steps
        hits_wall = blocked[tuple(proposed.T)]
        proposed[hits_wall] = positions[hits_wall] - steps[hits_wall]  # bounce back
        still_blocked = blocked[tuple(proposed.T)]
        proposed[still_blocked] = positions[still_blocked]             # stay
        positions = proposed
        back_at_bar = np.all(positions == start, axis=1)
        newly_returned = back_at_bar & ~has_returned
        first_return_step[newly_returned] = step_index + 1
        has_returned |= back_at_bar
        fraction_returned[step_index] = has_returned.mean()
    return fraction_returned, first_return_step


number_of_walkers = 4000
number_of_steps = 20000
steps_axis = np.arange(1, number_of_steps + 1)

# 1D room for the comparison: sites 0..20 written as a grid whose two end cells are walls
blocked_1d = np.zeros(corridor_length + 3, dtype=bool)
blocked_1d[0] = True
blocked_1d[-1] = True
start_cell_1d = (11,)  # the middle of the 21 open sites

rooms = {1: (blocked_1d, start_cell_1d), 2: (blocked_2d, start_cell_2d),
         3: (blocked_3d, start_cell_3d)}

figure, (axes_free, axes_walls) = plt.subplots(1, 2, figsize=(11, 4.2), sharey=True)
for dimension in (1, 2, 3):
    free_curve = fraction_returned_free(dimension, number_of_walkers, number_of_steps,
                                        random_generator)
    walls_curve, first_return_step = fraction_returned_with_walls(
        *rooms[dimension], number_of_walkers, number_of_steps, random_generator)
    axes_free.plot(steps_axis, free_curve, label=f"{dimension}D")
    axes_walls.plot(steps_axis, walls_curve, label=f"{dimension}D")
    return_times = first_return_step[first_return_step > 0]
    print(f"{dimension}D  no walls: returned by step {number_of_steps}: {free_curve[-1]:.3f}"
          f"   with walls: {walls_curve[-1]:.3f},"
          f" mean return time {return_times.mean():.1f}"
          f" +/- {return_times.std() / np.sqrt(len(return_times)):.1f}")

axes_free.axhline(0.3405, color="grey", linestyle="--", label="3D limit 0.3405")
for axes, title in ((axes_free, "no walls"), (axes_walls, "with walls and obstacles")):
    axes.set_xscale("log")
    axes.set_xlabel("number of steps n")
    axes.set_title(title)
    axes.legend()
axes_free.set_ylabel("fraction of walkers back at the bar by step n")
figure.tight_layout()
plt.show()
```

The code prints the following output.

```
1D  no walls: returned by step 20000: 0.995   with walls: 1.000, mean return time 19.0 +/- 0.7
2D  no walls: returned by step 20000: 0.753   with walls: 1.000, mean return time 301.0 +/- 9.8
3D  no walls: returned by step 20000: 0.348   with walls: 1.000, mean return time 1057.9 +/- 22.2
```

![Pólya comparison](/images/random_walk/polya_return.png)

Without walls (left), the 1D curve is close to $$1$$ after 20000 steps (0.995), and the 3D curve levels off at 0.348, close to Pólya's value $$0.3405$$. The 2D curve is only at 0.753 and still rising slowly. In two dimensions the drunkard does get back to the bar with probability $$1$$, but it can take a very long time.

With walls and obstacles (right), the fraction reaches 1.000 in every dimension well before step 20000. The 1D mean return time is $$19.0 \pm 0.7$$ steps, consistent with the value $$L = 20$$ from Kac's formula. In the room and the box the mean return times are longer (301 and 1058 steps), since there are more cells to wander through before coming back.

## 5. Long-run visit frequencies

Finally, one drunkard walks 1,000,000 steps in each space, and the code counts how often he visits each cell.

```python
long_walk_steps = 1_000_000

# 1D: count visits to each site and compare with the exact stationary distribution
long_walk_1d = walk_with_walls_1d(long_walk_steps, corridor_length, 10, random_generator)
visits_1d = np.bincount(long_walk_1d, minlength=corridor_length + 1)
exact_distribution = np.full(corridor_length + 1, 1 / corridor_length)
exact_distribution[0] = exact_distribution[-1] = 1 / (2 * corridor_length)

figure, axes = plt.subplots(figsize=(8, 3.5))
axes.bar(np.arange(corridor_length + 1), visits_1d / visits_1d.sum(), label="simulation")
axes.plot(np.arange(corridor_length + 1), exact_distribution, "o", color="tab:red",
          label="exact: 1/L inside, 1/(2L) at the walls")
axes.set_xlabel("site")
axes.set_ylabel("fraction of time spent")
axes.set_title(f"1D: where the walker spends {long_walk_steps:,} steps")
axes.legend(loc="lower center")
figure.tight_layout()
plt.show()

# 2D: visit counts on the grid
long_walk_2d = walk_with_walls(long_walk_steps, blocked_2d, start_cell_2d, random_generator)
visits_2d = np.zeros(blocked_2d.shape)
np.add.at(visits_2d, tuple(long_walk_2d.T), 1)
visits_2d[blocked_2d] = np.nan

figure, axes = plt.subplots(figsize=(6.5, 5.5))
image = axes.imshow(visits_2d.T / long_walk_steps, origin="lower", cmap="viridis")
figure.colorbar(image, label="fraction of time spent")
axes.set_title("2D: visit frequency of each open cell (white = blocked)")
figure.tight_layout()
plt.show()

# 3D: visit counts, shown on the middle slice z = 6
long_walk_3d = walk_with_walls(long_walk_steps, blocked_3d, start_cell_3d, random_generator)
visits_3d = np.zeros(blocked_3d.shape)
np.add.at(visits_3d, tuple(long_walk_3d.T), 1)
visits_3d[blocked_3d] = np.nan
middle_slice = room_size_3d // 2

figure, axes = plt.subplots(figsize=(6.5, 5.5))
image = axes.imshow(visits_3d[:, :, middle_slice].T / long_walk_steps, origin="lower",
                    cmap="viridis")
figure.colorbar(image, label="fraction of time spent")
axes.set_title(f"3D: visit frequency on the slice z = {middle_slice} (white = blocked)")
figure.tight_layout()
plt.show()
```

![1D visits](/images/random_walk/visits_1d.png)

In the corridor, the simulated fractions agree with the exact stationary distribution from section 2, namely $$1/L = 0.05$$ at the inner sites and $$1/(2L) = 0.025$$ at the two ends.

![2D visits](/images/random_walk/visits_2d.png)

![3D visits](/images/random_walk/visits_3d.png)

In the room and the box there is no simple formula, but the pictures show that, as in the corridor, cells next to the outer wall are visited less often than cells in the middle.
