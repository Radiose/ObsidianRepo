# Remark 
Throughout MATH1116, we have worked heavily through theory that naturally will build up into the concepts needed in a particular form of partial differential equations, being diffusion equations. 

This is a form of modelling of processes, which isn't as proof based as the previous concepts in analysis. We can use either rigour, or intuition as our assumptions. 

## First diffusion equation 
Let $t \in \mathbb{R}$ model time, and $x \in \mathbb{R}$ model a "position".
The integral $\int_{[a,b]}u(t,x)dx$ models the amount of some quantity dependent on time and position in the region $[a,b]$.

The principle behind diffusion equations is that generally, a quantity will move from areas of high concentration to low concentration.
Define $F(t,x):=\int_{-\infty}^x u(t,y)dy$. Note that $F(t,b)-F(t,a)=\int_{a}^b u(t,y)dy$
and $J_{h}(t,x)=F(t,x+2h)-F(t,x+h)-[F(t,x+h)-F(t,x)]$.

These represent the difference in quantity between the region $[x+h,x+2h]$ and $[x,x+h]$.
We remark that if $J_{h}(t+x)\geq0$, then diffusion should move the quantity to the left. This is because it implies that $\int_{x+h}^{x+2h}u(t,y)dy> \int_{x}^{x+h}u(t,y)dy$.
In other words, $\frac{ \partial F }{ \partial x }(t,x) \geq 0$ - the variation over time should be non negative. 
We know that the partial derivative with respect to time, and $J_{h}(t,x)$ must at the very least have the same sign.

Notice the following. By [[mean value theorem|MVT]], $J_{h}(t,x)=\frac{ \partial F }{ \partial x }(t,x+\theta (h))-\frac{ \partial F }{ \partial x }F(t,x+\eta (h))$ for some $\theta(h)\in[h,2h]$ and $\eta(h)\in[0,h]$. This follows directly from the definition of $J_{h}$. We apply MVT again and get $J_{h}(t,x)=\frac{ \partial^2 F }{ \partial x^2 }(x,t)$ for some $\xi(h)\in[0,2h]$. This is an approximation. 

This implies that $\partial_{x}^2F(t,x)$ and $\partial_{t}F(t,x)$ should be of the same sign. 
