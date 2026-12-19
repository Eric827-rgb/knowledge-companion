# Manifolds: Do two parameters always give you a plane?

[Back to Knowledge Companion](../README.en.md) · [简体中文](manifold.md)

Adapted from a learning session. Try each problem before opening the hints and answers.

`$knowledge-companion Quiz me on the intrinsic dimension of a manifold.`

A point on a circle has two coordinates, yet one angle is enough to locate it. In three-dimensional space, how can you tell how many independent directions a point can move in?

## First attempt

> **Companion** — Let a and b range over all real numbers. What shape do the points (a+b, 2(a+b), 3(a+b)) form?
>
> **Learner** — The ambient dimension is 3. There are two parameters, so the intrinsic dimension must be 2. That gives a plane.

The ambient dimension is correct. The next step is to check whether the two parameters move the point in independent directions.

<details>
<summary>Hint · Change one parameter at a time</summary>

Start at the origin. Try (a,b) = (1,0), then (0,1). Where do you end up each time?

</details>

<details>
<summary>Show the answer</summary>

Both moves land at (1,2,3). Set t = a+b and write the point as t(1,2,3). Every choice of a and b puts the point on the same line. Its intrinsic dimension is 1, even though it sits in three-dimensional space.

</details>

## Try a different problem

> **Companion** — Change the coordinates to (a+b, a−b, 2a). Which way does the point move when you increase a or b by 1? Do the points fill a plane this time?

<details>
<summary>Show the learner’s reasoning and feedback</summary>

**Learner** — The directions are (1,1,2) and (1,−1,0). They’re not parallel. The intrinsic dimension is 2, and the points form a plane because z = x+y.

**Companion** — The directions are independent. You can also work backward. For any x and y, choose a = (x+y)/2 and b = (x−y)/2 to reach (x,y,x+y). That proves the points cover the entire plane.

</details>

Both examples use linear functions of the parameters, so comparing the directions of motion works directly. On a curved manifold, examine the local structure around each point. Two large moves alone can be misleading.
