# Commutativity of series and motivation
Given some finite sum $S_{N}=\sum_{i=1}^{N} a_{i}$, any orderings of the sums components will be equal if the series converges. 
This is intuitive, as $a_{1}+a_{2}+a_{3}+\dots+a_{N}=a_{2}+a_{1}+a_{3}+\dots +a_{N}$ via commutativity of addition. 

However, with an infinite series, more specific proofs are needed. We demonstrate two theorems that give interesting results. 

# Theorem 1
Let $\pi:\mathbb{N}\to \mathbb{N}$ be a bijection and let $\sum_{j=0}^\infty x_{j}$ [[absolute convergence|converge absolutely]]. 
Then, $\sum_{j=0}^\infty x_{\pi_{j}}$ converges absolutely, and $\sum_{j=1}^{\infty}x_{j}=\sum_{j=1}^{\infty}x_{\pi_{j}}$ 

### Proof 
let $\sum_{j=1}^\infty x_{j}$ converge absolutely, and let $\pi:\mathbb{N} \to \mathbb{N}$ be a bijection. 
Then, $\forall \epsilon >0\quad \exists N_{\epsilon} \in \mathbb{N}\quad \forall n,m \geq N_{\epsilon},\quad \sum_{j=m}^n \lvert x_{j} \rvert<\epsilon$
Let $\epsilon>0$. Then, $\pi^{-1}(\{ 1,\dots,N_{\epsilon} \})=\{ a_{1},\dots,a_{N_{\epsilon}} \}$. Note that this is a confusing step. We are getting the regular indices $1,2,\dots,N_{\epsilon}$ and getting the natural numbers $a_{1},\dots,a_{N_{\epsilon}}$ such that $\pi(a_{1})=1$ etc. 

Define $M_\epsilon = \sup\{a_k : 1 \le k \le N_\epsilon\}.$. IE, the largest number that maps to a number between $1,\dots,N_{\epsilon}$. We have that $\forall j >M_{\epsilon}, \quad \pi(j)>N_{\epsilon}$. This is because we have already mapped to everything less than $N_{\epsilon}$

Similarly, let $j>k>M_{\epsilon}$. Then, $\forall \ell=k, \dots,j$, we have that $N_{\epsilon}<\min_{k \leq n \leq j} \pi({n})\leq \pi(\ell)\leq \max_{k\leq n \le j}$
Then, $\sum_{\ell=k}^j \lvert x_{\pi(\ell)} \rvert \le \sum^j_{m=\min_{k\leq n \leq j}\pi(n)}\lvert x_{m} \rvert<\epsilon$
Thus, $\sum_{\ell=0}^j \lvert x_{\pi_{\ell}} \rvert$ converges. 
Now we show equality. 
Let $\epsilon>0$
Pick $n>max(N\epsilon,M_{\epsilon})$.
Then, $\left\lvert  \sum_{j=0}^n x_{j}-\sum_{j=0}^n x_{\pi_{j}}  \right\rvert=\left\lvert  \sum_{j=N_{\epsilon}+1}^n-\sum_{0\leq j\leq n \\\\  \pi_{j}>N_{\epsilon}}x_{\pi(j)}  \right\rvert$
$\leq \sum_{j=N\epsilon+1}^n \lvert x_{j} \rvert+\sum_{m >N\epsilon}^{max \pi_{j} \\ 0 \leq j \leq \pi}|x_{m}|<2\epsilon$

# Theorem 2 
Let $\sum_{j=1}^{\infty}x_{j}$ converge and $\sum_{j=1}^\infty \lvert x_{j} \rvert$ diverge. Let $x \in \mathbb{R}$. Then, there exists some $\pi:\mathbb{N} \to \mathbb{N}$ such that $\sum_{j=1}^\infty x_{\pi_{j}}$ converges, and $\sum_{j=1}^{\infty}x_{\pi_{j}}=x$.

This theorem basically states that non absolute convergence can be reordered to get any real number $x$.

### Proof 
#### P1
Let $\sum_{j=0}^\infty x_{j}$ converge, but $\sum_{j=0}^\infty \lvert x_{j} \rvert$ diverge. 
Let $x \in \mathbb{R}$. Define $S_{+}:=\{ n \in \mathbb{N}|x_{n}\geq {0} \}$, and $S_{-}:= \{ n \in \mathbb{N}|x_{n}< 0 \}$.

We claim that $S_{+} \cup S_{-}=\mathbb{N}$, and $\lvert S_{+} \rvert= \lvert S_{-} \rvert=\infty$
##### Proof

Assume $\exists N \in \mathbb{N}\quad \forall n \in S_{+}\ \ n \leq N$
$\implies \forall n>N\quad x_{n}<0$
$\implies \sum_{j=N}^\infty x_{j}=-\sum_{j=N}^\infty \lvert x_{j} \rvert \implies \sum_{j=N} ^\infty \lvert x_{j} \rvert$ converges, which contradicts out assumptions. 

Additionally, $\sup_{}S_{+}=\sup_{}S_{-}=\infty$ and we define terms $n_{j}$ and $m_{j}$ from $S_{+}$ and $S_{-}$. 
$S_{+}=\{ n_{j}|j \in \mathbb{N} \}$ and $S_{-}=\{ m_{j}|j \in \mathbb{N} \}$ such that $n_{j+1}>n_{j}$ and $m_{j+1}>m_{j}$ $\forall j \in \mathbb{N}$.
We demonstrate these series diverge. 

Assume $\sum_{j=0}^\infty x_{n_{j}}$ converges.
Let $N \in \mathbb{N}$, then $\sum_{j=0}^N x_{{j}}=\sum_{j=0}^{N}x_{{j}}\ \mathbb{1}_{S_{+}}(j)+\sum_{j=0}^{N}x_{{j}}\  \mathbb{1}_{S_{-}}(j)$

$= \sum_{j=0}^{N}x_{n_{j}} \mathbb{1}_{[0,N]}(n_{j})+\sum_{j=0}^{N}x_{m_{j}}\mathbb{1}_{[0,N]}(m_{j})$ - these are basically the sum of positive and negative terms up to the $N$th term. 



Recall that $\sum_{j=0}^{N}x_{{j}}$ converges, so similarly,  $\sum_{j=0}^N x_{n_{j}}\mathbb{1}_{[0,N]}(n_{j})\xrightarrow[N \to \infty]{}\sum_{j=0}^{\infty}x_{n_{j}}$ and $\sum_{j=0}^{N}x_{m_{j}}\mathbb{1}_{[0,N]}(m_{j}) \xrightarrow[N \to \infty]{}\sum_{j=0}^{\infty}x_{n_{j}}$ 

$\implies \sum_{j=0}^{N} \lvert x_{j} \rvert=\sum_{j=0}^{N} x_{j}\mathbb{1}_{S_{+}}(j)- \sum_{j=0}^{N} x_{j} \mathbb{1}_{S_{-}}(j) \xrightarrow[N \to \infty]{} \sum_{j=0}^\infty x_{n_{j}}- \sum_{j=0}x_{m_{j}}$ which is a convergent series, and thus contradicts the assumption.

Thus, $\sum_{j=0}^{N} x_{n_{j}} \xrightarrow[N \to \infty]{}\infty$ and $\sum_{j=0}^{N}x_{m_{j}}\xrightarrow[N \to \infty]{}-\infty$

#### P2

Let $x \in \mathbb{R}$.
Pick $N_{0} \in \mathbb{N}$ to be the smallest integer such that $\sum_{j=0}^{N}x_{n_{j}}>x$. Additionally, define $\pi(0)=n_{0},\pi(1)=n_{1},\dots,\pi (N_{0})=n_{N_{0}}$.
Because $\sum_{j=0}^{N}x_{m_{j}}\xrightarrow[N \to \infty]{}-\infty$, choose $N_{1} \in \mathbb{N}$ to be the smallest integer such that $\sum_{j=0}^{N_{0}}x_{n_{j}}+ \sum_{j=0}^{N_{1}} x_{m_{j}}<x$.

We then define $\pi(N_{0}+1)=m_{0}, \pi(N_{0}+2)=m_{1},\dots,\pi(N_{0}+N_{1}+1)=m_{N_{1}}$.
Inductively, this gives an increasing sequence $(m_{k})_{k \in \mathbb{N}}\in \mathbb{N}^\mathbb{N}$ and some (constructive) map $\pi_{k}: \{ 0,1\dots,M_{k} \} \to \mathbb{N}$ such that $\forall k \in \mathbb{N}$, one of the following hold:


$\sum_{j=0}^{M_{k-1}}x_{\pi(j})>x$ and $\sum_{j=0}^{M_{k-1}} x_{\pi(j)}<x$ which we denote $(1)$ 
or $(2): \sum_{j=0}^{M_{k-1}}x_{\pi(j)}>x$ and $\sum_{j=0}^{M_{k}} x_{\pi(j)}<x$ 

Additionally, $\pi_{k}(\{ 0,1,\dots,m_{k} \})=\{ n_{0},\dots,n_{k(k)} \}\cup \{ m_{0},\dots,m_{l(k)} \}$ for increasing 
functions $k,l:\mathbb{N}\to \mathbb{N}$.

In case (1), we know that $x < \sum_{j=0}^{M_{k}}x_{\pi({j})}=\sum_{j=0}^{M_{k-1}}x_{\pi(j)}+x_{\pi(M_{k})}< x+x_{\pi(M_{k})}$
$\implies \left\lvert  \sum_{j=0}^{M_{k}}x_{\pi(j)}-x  \right\rvert< \lvert x_{\pi(M_{k})} \rvert \xrightarrow[k \to \infty]{}0$ by convergence of $\sum_{j=0}^{\infty}x_{n}$, and because $\lim_{ k \to \infty }x_{\pi(M_{k})}={\lim_{ n \to \infty }}x_{n}=0$.

Thus, $\sum_{j=0}^{\infty}x_{\pi(j)}=x$.
