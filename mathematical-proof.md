# 数学证明

## 定理

设

\[
S=\left\{\sum_{i=1}^{\infty}a_i10^{-i}:a_i\in\{0,1\}\right\},
\]

\[
A_+=S\cup(1+S),\qquad
A=A_+\cup(-A_+)=\{\pm x:x\in A_+\}.
\]

则任意非零实数 \(x\) 都可表示为 \(A\) 中有限个非零元素的乘积。

---

## 1. 有限前缀区间

对有限二进制词 \(w=(a_1,\dots,a_n)\in\{0,1\}^n\)，令

\[
p_w=\sum_{i=1}^n a_i10^{-i},\qquad
\delta_n=\frac{10^{-n}}9,
\]

并定义闭区间

\[
I_w=[p_w,p_w+\delta_n].
\]

令

\[
K_n=\bigcup_{w\in\{0,1\}^n}I_w,\qquad
L_n=\log(1+K_n).
\]

由十进制展开，

\[
S=\bigcap_{n\ge0}K_n,\qquad
L:=\log(1+S)=\bigcap_{n\ge0}L_n.
\]

第 \(0\) 层只有一个区间：

\[
L_0=\log(1+[0,1/9])=[0,b],
\qquad
b=\log\frac{10}{9}.
\]

---

## 2. 区间长度估计

令 \(f(t)=\log(1+t)\)。对第 \(n\) 层任意区间 \(I=[p,p+\delta]\)，其中

\[
\delta=\frac{10^{-n}}9,
\]

它的两个子区间为

\[
I_0=[p,p+\delta/10],\qquad
I_1=[p+9\delta/10,p+\delta],
\]

中间的开间隙为

\[
G=(p+\delta/10,\ p+9\delta/10).
\]

映射到 \(L\) 后，记

\[
J_0=f(I_0),\qquad H=f(G),\qquad J_1=f(I_1).
\]

再记

\[
u=|J_0|,\qquad g=|H|,\qquad v=|J_1|.
\]

因为在 \([0,1/9]\) 上

\[
f'(t)=\frac1{1+t}\in\left[\frac9{10},1\right],
\]

所以对任意 \(a<b\)，

\[
\frac9{10}(b-a)\le f(b)-f(a)\le b-a.
\]

于是

\[
u\le\frac{\delta}{10},\qquad
g\le\frac{8\delta}{10},\qquad
v\ge\frac{9\delta}{100}.
\]

又因为 \(f\) 是凹函数，而两个原始子区间长度相等，所以左边的像长度不小于右边：

\[
u\ge v.
\]

因此得到两个关键估计：

\[
u+g\le\frac{9\delta}{10},
\tag{1}
\]

\[
v\ge\frac{9\delta}{100}.
\tag{2}
\]

---

## 3. 有限区间覆盖引理

**引理.** 设 \(d_1,\dots,d_N,C\) 是非负实数，且

\[
d_i\le C\qquad(1\le i\le N).
\]

则区间族

\[
\left[
\sum_{i\in U}d_i,\ 
C+\sum_{i\in U}d_i
\right]
\qquad(U\subseteq\{1,\dots,N\})
\]

覆盖整个区间

\[
\left[0,\ C+\sum_{i=1}^N d_i\right].
\]

**证明.** 对 \(N\) 归纳。\(N=0\) 时只有区间 \([0,C]\)。

假设对 \(N\) 成立。加入 \(d=d_{N+1}\)。当前并集为

\[
[0,\ C+S],
\qquad S=\sum_{i=1}^N d_i.
\]

加入 \(d\) 后，新区间族是原并集与它向右平移 \(d\) 后的并：

\[
[0,C+S]\cup[d,C+S+d].
\]

因为 \(d\le C\)，所以

\[
d\le C\le C+S,
\]

两个区间相交，故并集为

\[
[0,C+S+d].
\]

引理得证。\(\square\)

---

## 4. 十重和逐层不变

任取同一层的十个父区间

\[
J_{w_1},\dots,J_{w_{10}}.
\]

对 \(i=1,\dots,10\)，记

\[
u_i=u_{w_i},\qquad g_i=g_{w_i},\qquad v_i=v_{w_i},
\]

并令

\[
d_i=u_i+g_i,\qquad C=\sum_{i=1}^{10}v_i.
\]

因为这十个父区间都在第 \(n\) 层，所以它们对应的原始区间长度都是

\[
\delta=\frac{10^{-n}}9.
\]

由 (1)、(2)：

\[
d_i\le\frac{9\delta}{10},
\]

而

\[
C\ge10\cdot\frac{9\delta}{100}
=\frac{9\delta}{10}.
\]

因此

\[
d_i\le C.
\tag{3}
\]

现在考虑每个父区间任选一个子区间的所有情况。对

\[
\varepsilon=(\varepsilon_1,\dots,\varepsilon_{10})
\in\{0,1\}^{10},
\]

记相应的十个子区间之和为 \(T_\varepsilon\)。设

\[
a=\sum_{i=1}^{10}f(p_{w_i}).
\]

则 \(T_\varepsilon\) 是一个闭区间，其左端点为

\[
a+\sum_{i=1}^{10}\varepsilon_i d_i,
\]

长度为

\[
\sum_{i=1}^{10}
\big((1-\varepsilon_i)u_i+\varepsilon_i v_i\big)
\ge
\sum_{i=1}^{10}v_i
=
C,
\]

其中用了 \(u_i\ge v_i\)。因此

\[
T_\varepsilon\supseteq
\left[
a+\sum_i\varepsilon_i d_i,\ 
a+\sum_i\varepsilon_i d_i+C
\right].
\]

由覆盖引理和 (3)，这些区间覆盖

\[
\left[
a,\ 
a+C+\sum_i d_i
\right].
\]

而十个父区间的 Minkowski 和正是

\[
\left[
a,\ 
a+\sum_i(d_i+v_i)
\right]
=
\left[
a,\ 
a+C+\sum_i d_i
\right].
\]

所以，任意十个第 \(n\) 层父区间的和，都被它们子区间组合的并覆盖。反过来，子区间包含在父区间中，故

\[
10L_{n+1}=10L_n.
\]

第 \(0\) 层有

\[
10L_0=10[0,b]=[0,10b].
\]

逐层归纳得

\[
10L_n=[0,10b]\qquad(n\ge0).
\tag{4}
\]

---

## 5. 紧致性过渡

因为 \(L_n\) 是嵌套的非空紧集，且

\[
L=\bigcap_{n\ge0}L_n,
\]

下面证明

\[
10L=\bigcap_{n\ge0}10L_n.
\tag{5}
\]

包含 \(\subseteq\) 是显然的。反过来，设

\[
y\in\bigcap_{n\ge0}10L_n.
\]

对每个 \(n\)，存在

\[
x_{1,n},\dots,x_{10,n}\in L_n
\]

使得

\[
y=x_{1,n}+\cdots+x_{10,n}.
\]

所有十元组都属于紧集 \([0,b]^{10}\)，故存在子列使十个坐标同时收敛。设极限为

\[
x_1,\dots,x_{10}.
\]

利用 \(L_n\) 的嵌套性和闭性，对任意 \(m\)，当子列指标足够大时十个坐标都属于 \(L_m\)，故极限坐标都属于 \(L_m\)。因此

\[
x_1,\dots,x_{10}\in\bigcap_{m\ge0}L_m=L.
\]

于是

\[
y=x_1+\cdots+x_{10}\in10L.
\]

所以 (5) 成立。结合 (4) 得

\[
10L=[0,10b].
\tag{6}
\]

---

## 6. 正实数的乘积表示

由 (6)，对任意正整数 \(q\)，取 \(10L\) 的 \(q\) 重 Minkowski 和：

\[
\underbrace{10L+\cdots+10L}_{q\text{ 个}}
=
(10q)L
=
[0,10qb].
\tag{7}
\]

因此每个非负实数都是 \(L\) 中有限个元素之和。

任取 \(x>0\)，令

\[
y=\log x.
\]

取整数 \(m\ge0\)，使得

\[
y_0:=y+m\log10\ge0.
\]

由 (7)，存在正整数 \(q\)，使得

\[
y_0\in(10q)L.
\]

于是存在

\[
l_1,\dots,l_{10q}\in L
\]

使得

\[
y_0=l_1+\cdots+l_{10q}.
\]

每个 \(l_i\in L\) 都可写成

\[
l_i=\log(1+s_i),\qquad s_i\in S.
\]

因此

\[
y_0=\sum_{i=1}^{10q}\log(1+s_i).
\]

于是

\[
x=e^y
=e^{y_0-m\log10}
=10^{-m}\prod_{i=1}^{10q}(1+s_i)
=(0.1)^m\prod_{i=1}^{10q}(1+s_i).
\tag{8}
\]

其中：

- \(1+s_i\in1+S\subset A_+\)；
- \(0.1\in S\subset A_+\)；
- 所有因子都非零；
- 因子总数为 \(10q+m\)，有限。

若 \(m=0\)，则没有 \(0.1\) 因子，结论仍然成立。

所以任意 \(x>0\) 都可表示为 \(A_+\) 中有限个非零元素的乘积。

---

## 7. 负实数

若 \(x<0\)，则 \(-x>0\)。由上面的证明，存在

\[
a_1,\dots,a_r\in A_+^*
\]

使得

\[
-x=a_1\cdots a_r.
\]

再乘

\[
-1=-(1+0)\in A,
\]

得

\[
x=(-1)(-x)=(-1)a_1\cdots a_r.
\]

这是 \(A^*\) 中 \(r+1\) 个非零元素的乘积。

---

## 8. 结论

任意非零实数 \(x\) 都可表示为 \(A\) 中有限个非零元素的乘积。\(\square\)
