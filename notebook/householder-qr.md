# Householder QR and least squares
*Written by Rebekah Mugenyi — THE ENGINEERING Notebook · Draft 1*

## The problem
$$\begin{bmatrix}1&10\\1&15\\1&20\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}=\begin{bmatrix}11.60\\11.85\\12.25\end{bmatrix}$$
$A$ is $3\times2$. The first column of ones makes this a straight-line fit $y=x_1+x_2t$ through $(10,11.60)$, $(15,11.85)$, $(20,12.25)$.

## Procedure
1. $\alpha=-\lVert x\rVert_2$ for the target column $x$.
2. $u=x-\alpha e_1$.
3. $H=I-\dfrac{2uu^{T}}{u^{T}u}$.
4. $R=HA$.
5. Repeat on the sub-column below the diagonal, form $Q=H_1H_2$, compute $c=Q^{T}b$, solve $Rx=c$ by back-substitution.

## First reflection
$x_1=(1,1,1)^T$, $\lVert x_1\rVert=\sqrt3$, $\alpha=-\sqrt3$, $u=(1+\sqrt3,1,1)^T$, $u^{T}u=6+2\sqrt3$, $\dfrac{2}{u^{T}u}=\dfrac{3-\sqrt3}{6}$.

$$H_1=\begin{bmatrix}-\frac{\sqrt3}{3}&-\frac{\sqrt3}{3}&-\frac{\sqrt3}{3}\\-\frac{\sqrt3}{3}&\frac{3+\sqrt3}{6}&-\frac{3-\sqrt3}{6}\\-\frac{\sqrt3}{3}&-\frac{3-\sqrt3}{6}&\frac{3+\sqrt3}{6}\end{bmatrix}$$
$$R_1=H_1A=\begin{bmatrix}-\sqrt3&-15\sqrt3\\0&\frac{15\sqrt3-15}{6}\\0&\frac{15\sqrt3+15}{6}\end{bmatrix}\approx\begin{bmatrix}-1.7321&-25.9808\\0&1.8301\\0&6.8301\end{bmatrix}$$

## Second reflection
$x_2=(1.8301,6.8301)^T$, $\lVert x_2\rVert=\sqrt{50}\approx7.0711$, $\alpha=-7.0711$, $u=(8.9012,6.8301)^T$, $u^{T}u=125.8819$.
$$\tilde H_2=\begin{bmatrix}-0.2588&-0.9659\\-0.9659&0.2588\end{bmatrix},\qquad H_2=\begin{bmatrix}1&0&0\\0&-0.2588&-0.9659\\0&-0.9659&0.2588\end{bmatrix}$$
$$R=H_2R_1=\begin{bmatrix}-1.7321&-25.9808\\0&-7.0711\\0&0\end{bmatrix}$$

## Q and the solution
$$Q=H_1H_2=\begin{bmatrix}-0.5774&0.7071&0.4082\\-0.5774&0&-0.8165\\-0.5774&-0.7071&0.4082\end{bmatrix}$$
$$c=Q^{T}b:\quad c_1=-0.5774(35.70)=-20.613,\quad c_2=0.7071(-0.65)=-0.4596,\quad c_3\approx0.060$$
Back-substitution: $x_2=\dfrac{-0.4596}{-7.0711}=0.0650$, then $-1.7321x_1-25.9808(0.0650)=-20.613$ gives $x_1=10.9257$.

**Solution:** $x\approx(10.9257,\ 0.0650)$, best-fit line $y\approx10.93+0.065t$.

## Check
Normal equations $A^{T}Ax=A^{T}b$: $\begin{bmatrix}3&45\\45&725\end{bmatrix}x=\begin{bmatrix}35.7\\538.75\end{bmatrix}$ gives $x=(10.925,\ 0.065)$. The small gap in $x_1$ is rounding.

Common slip: $c_1=-0.5774\times35.70=-20.613$. Using $-23.03$ gives $x_1\approx12.32$ and $Ax$ far from $b$.

## Practice
Find $H$ for $x=(3,4)^T$. $\alpha=-5$, $u=(8,4)^T$, $u^{T}u=80$,
$$H=\begin{bmatrix}-0.6&-0.8\\-0.8&0.6\end{bmatrix},\qquad Hx=\begin{bmatrix}-5\\0\end{bmatrix}=\alpha e_1$$
