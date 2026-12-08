# Taylor series: sin x, cos x and e^x
*Written by Rebekah Mugenyi — THE ENGINEERING Notebook · Draft 1*

## The idea
Maclaurin series (expansion about 0):

$$f(x)=\sum_{n=0}^{\infty}\frac{f^{(n)}(0)}{n!}x^{n}$$

## The three to know
$$e^{x}=1+x+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}+\cdots=\sum_{n=0}^{\infty}\frac{x^{n}}{n!}$$

$$\sin x=x-\frac{x^{3}}{3!}+\frac{x^{5}}{5!}-\cdots=\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n+1}}{(2n+1)!}$$

$$\cos x=1-\frac{x^{2}}{2!}+\frac{x^{4}}{4!}-\cdots=\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n}}{(2n)!}$$

Sine is odd (odd powers only). Cosine is even (even powers only). Signs alternate; the factorial matches the power.

## Worked example: sin 0.5 with three terms
$$\sin 0.5\approx 0.5-\frac{0.5^{3}}{3!}+\frac{0.5^{5}}{5!}=0.5-0.020833+0.000260=0.479427$$
True value 0.479426; error about $1.6\times10^{-6}$, the size of the first dropped term. Radians only: for $\sin 30^{\circ}$ use $x=\pi/6$.

## Euler’s formula
Put $jx$ into the $e^{x}$ series: real terms give $\cos x$, terms with $j$ give $\sin x$, so $e^{jx}=\cos x+j\sin x$.

## Practice question
Using a Taylor series about $x=0$, estimate $\sin x$ up to five non-zero terms, then test at $x=1$.

$$\sin x\approx x-\frac{x^{3}}{6}+\frac{x^{5}}{120}-\frac{x^{7}}{5040}+\frac{x^{9}}{362880}$$
At $x=1$ this gives 0.841471 (error about $2.5\times10^{-8}$).

## More to try
(a) First three non-zero terms of $\sin 2x$ → $2x-\frac{4x^{3}}{3}+\frac{4x^{5}}{15}$
(b) $\cos 0.2$ with three terms → 0.980067
(c) First three terms of $e^{-x^{2}}$ → $1-x^{2}+\frac{x^{4}}{2}$
