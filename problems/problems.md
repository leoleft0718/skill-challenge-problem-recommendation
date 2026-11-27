# Linear Algebra Problem Set (35 Problems)

- **Domain:** Linear Algebra
- **Knowledge Component:** Matrix Operations and Inverse Matrices (`行列演算と逆行列`)
- **Total Problems:** 35
- **Language:** English (translated from original Japanese)

---

## 1. `2-7-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine the $2 \times 2$ square matrices $P, Q_\theta, R_\theta$ satisfying the following.

**Sub-problem:**

Let $(x',y')$ be the point obtained by rotating the point $(x,y)$ about the origin by an angle $\theta$. Express the relationship between the two points in the form $\begin{bmatrix}x'\\ y'\end{bmatrix}=Q_\theta\begin{bmatrix}x\\ y\end{bmatrix}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次を満たす2次正方行列 $P, Q_\theta, R_\theta$ を定めよ。

- **Sub-problem:**

点 $(x,y)$ を原点の周りに角 $\theta$ だけ回転移動した点を $(x',y')$ とするとき、2点の関係を $\begin{bmatrix}x'\\ y'\end{bmatrix}=Q_\theta\begin{bmatrix}x\\ y\end{bmatrix}$ の形に書き表せ。

</details>

---

## 2. `2-7-(3)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine the $2 \times 2$ square matrices $P, Q_\theta, R_\theta$ satisfying the following.

**Sub-problem:**

Let $l_\theta$ be the line rotated about the origin by an angle $\theta$. Let $(x',y')$ be the reflection of the point $(x,y)$ across $l_\theta$. Express the relationship between the two points in the form $\begin{bmatrix}x'\\ y'\end{bmatrix}=R_\theta\begin{bmatrix}x\\ y\end{bmatrix}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次を満たす2次正方行列 $P, Q_\theta, R_\theta$ を定めよ。

- **Sub-problem:**

原点の周りに角 $\theta$ だけ回転移動した直線を $l_\theta$ とする。点 $(x,y)$ を $l_\theta$ に関して対称移動した点を $(x',y')$ とするとき、2点の関係を $\begin{bmatrix}x'\\ y'\end{bmatrix}=R_\theta\begin{bmatrix}x\\ y\end{bmatrix}$ の形に書き表せ。

</details>

---

## 3. `2-Rep-2`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Let $X=\begin{bmatrix}1&1\\ -1&1\\ 2&1\end{bmatrix}, Y=\begin{bmatrix}-1&2\\ 1&-1\end{bmatrix}$.

**Sub-problem:**

Among $XY, YX, XY'X, Y'XY, XYX$, list all products that are defined and compute each product.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$X=\begin{bmatrix}1&1\\ -1&1\\ 2&1\end{bmatrix}, Y=\begin{bmatrix}-1&2\\ 1&-1\end{bmatrix}$ とする。

- **Sub-problem:**

$XY, YX, XY'X, Y'XY, XYX$ のうちで積が定義されているものをすべて挙げ、それぞれ積を求めよ。

</details>

---

## 4. `4-1-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Perform elementary row operations on the following matrix to transform it into reduced row echelon form.

**Sub-problem:**

$\begin{bmatrix}0&-1&2\\ 1&0&-1\\ 0&0&0\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次の行列に行基本変形を行い、簡約行列に変形せよ。

- **Sub-problem:**

$\begin{bmatrix}0&-1&2\\ 1&0&-1\\ 0&0&0\end{bmatrix}$

</details>

---

## 5. `4-Rep-2`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Find the rank of the following matrix (consider cases according to the value of $a$).

**Sub-problem:**

$\begin{bmatrix}a&2a+2&5\\ a+3&a^2&2\\ -1&1&1\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次の行列の階数を求めよ。($a$ の値に応じて場合分けせよ)

- **Sub-problem:**

$\begin{bmatrix}a&2a+2&5\\ a+3&a^2&2\\ -1&1&1\end{bmatrix}$

</details>

---

## 6. `8-1-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Let $A=\begin{bmatrix}a&b\\ c&d\end{bmatrix}, \tilde{A}=\begin{bmatrix}d&-b\\ -c&a\end{bmatrix}, B=\begin{bmatrix}e&f\\ g&h\end{bmatrix}$.

**Sub-problem:**

Compute $A\tilde{A}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}a&b\\ c&d\end{bmatrix}, \tilde{A}=\begin{bmatrix}d&-b\\ -c&a\end{bmatrix}, B=\begin{bmatrix}e&f\\ g&h\end{bmatrix}$ とする。

- **Sub-problem:**

$A\tilde{A}$ を計算せよ。

</details>

---

## 7. `8-1-(5)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Let $A=\begin{bmatrix}a&b\\ c&d\end{bmatrix}, \tilde{A}=\begin{bmatrix}d&-b\\ -c&a\end{bmatrix}, B=\begin{bmatrix}e&f\\ g&h\end{bmatrix}$.

**Sub-problem:**

Show that $|A|



eq 0$ is equivalent to $A$ being invertible.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}a&b\\ c&d\end{bmatrix}, \tilde{A}=\begin{bmatrix}d&-b\\ -c&a\end{bmatrix}, B=\begin{bmatrix}e&f\\ g&h\end{bmatrix}$ とする。

- **Sub-problem:**

$|A|



eq 0$ と $A$ が正則であることは同値であることを示せ。

</details>

---

## 8. `8-2-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine whether the following matrix is invertible. Furthermore, if it is invertible, find its inverse matrix.

**Sub-problem:**

$\begin{bmatrix}e^x&-1\\ 0&e^y\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

以下の行列が正則かどうか調べよ。さらに、正則であれば逆行列を求めよ。

- **Sub-problem:**

$\begin{bmatrix}e^x&-1\\ 0&e^y\end{bmatrix}$

</details>

---

## 9. `2-4-(3)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Given $A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$, find the following matrix.

**Sub-problem:**

$BC$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$ のとき、次の行列を求めよ。

- **Sub-problem:**

$BC$

</details>

---

## 10. `2-4-(4)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Given $A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$, find the following matrix.

**Sub-problem:**

$A C^t B^t$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$ のとき、次の行列を求めよ。

- **Sub-problem:**

$A C^t B^t$

</details>

---

## 11. `2-7-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine the $2 \times 2$ square matrices $P, Q_\theta, R_\theta$ satisfying the following.

**Sub-problem:**

Let $(x',y')$ be the reflection of the point $(x,y)$ across the $x$-axis. Express the relationship between the two points in the form $\begin{bmatrix}x'\\ y'\end{bmatrix}=P\begin{bmatrix}x\\ y\end{bmatrix}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次を満たす2次正方行列 $P, Q_\theta, R_\theta$ を定めよ。

- **Sub-problem:**

点 $(x,y)$ を $x$ 軸に関して対称移動した点を $(x',y')$ とするとき、2点の関係を $\begin{bmatrix}x'\\ y'\end{bmatrix}=P\begin{bmatrix}x\\ y\end{bmatrix}$ の形に書き表せ。

</details>

---

## 12. `8-2-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine whether the following matrix is invertible. Furthermore, if it is invertible, find its inverse matrix.

**Sub-problem:**

$\begin{bmatrix}\lambda&-1\\ 1&\lambda-2\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

以下の行列が正則かどうか調べよ。さらに、正則であれば逆行列を求めよ。

- **Sub-problem:**

$\begin{bmatrix}\lambda&-1\\ 1&\lambda-2\end{bmatrix}$

</details>

---

## 13. `8-2-(3)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine whether the following matrix is invertible. Furthermore, if it is invertible, find its inverse matrix.

**Sub-problem:**

$\begin{bmatrix}2&1&3\\ 3&2&5\\ 1&2&3\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

以下の行列が正則かどうか調べよ。さらに、正則であれば逆行列を求めよ。

- **Sub-problem:**

$\begin{bmatrix}2&1&3\\ 3&2&5\\ 1&2&3\end{bmatrix}$

</details>

---

## 14. `8-2-(4)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine whether the following matrix is invertible. Furthermore, if it is invertible, find its inverse matrix.

**Sub-problem:**

$\begin{bmatrix}1&1&-2\\ 3&2&-4\\ -2&0&2\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

以下の行列が正則かどうか調べよ。さらに、正則であれば逆行列を求めよ。

- **Sub-problem:**

$\begin{bmatrix}1&1&-2\\ 3&2&-4\\ -2&0&2\end{bmatrix}$

</details>

---

## 15. `8-2-(5)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Determine whether the following matrix is invertible. Furthermore, if it is invertible, find its inverse matrix.

**Sub-problem:**

$\begin{bmatrix}0&0&1&0\\ 0&-1&0&0\\ -1&0&2&0\\ 0&1&-1&1\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

以下の行列が正則かどうか調べよ。さらに、正則であれば逆行列を求めよ。

- **Sub-problem:**

$\begin{bmatrix}0&0&1&0\\ 0&-1&0&0\\ -1&0&2&0\\ 0&1&-1&1\end{bmatrix}$

</details>

---

## 16. `8-4-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

For $A=\begin{bmatrix}1&1&0\\ 2&3&-2\\ 3&4&-3\end{bmatrix}, B=\begin{bmatrix}0&-1&2\\ 1&0&-3\\ -2&3&0\end{bmatrix}$, answer the following question.

**Sub-problem:**

Find the $3 \times 3$ square matrix $X$ satisfying $AX=B$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}1&1&0\\ 2&3&-2\\ 3&4&-3\end{bmatrix}, B=\begin{bmatrix}0&-1&2\\ 1&0&-3\\ -2&3&0\end{bmatrix}$ に対して以下の問いに答えよ。

- **Sub-problem:**

$AX=B$ を満たす3次正方行列 $X$ を求めよ。

</details>

---

## 17. `8-4-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

For $A=\begin{bmatrix}1&1&0\\ 2&3&-2\\ 3&4&-3\end{bmatrix}, B=\begin{bmatrix}0&-1&2\\ 1&0&-3\\ -2&3&0\end{bmatrix}$, answer the following question.

**Sub-problem:**

Find the $3 \times 3$ square matrix $Y$ satisfying $YA=B$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}1&1&0\\ 2&3&-2\\ 3&4&-3\end{bmatrix}, B=\begin{bmatrix}0&-1&2\\ 1&0&-3\\ -2&3&0\end{bmatrix}$ に対して以下の問いに答えよ。

- **Sub-problem:**

$YA=B$ を満たす3次正方行列 $Y$ を求めよ。

</details>

---

## 18. `8-6-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

A square matrix $A$ is called an orthogonal matrix if it satisfies $^tAA=E$. Answer the following for the matrix below.

**Sub-problem:**

Show that $P=\begin{bmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{bmatrix}$ is an orthogonal matrix. Furthermore, find the inverse matrix of $P$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

正方行列 $A$ が $^tAA=E$ を満たすとき $A$ を直交行列という。以下の行列について答えよ。

- **Sub-problem:**

$P=\begin{bmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{bmatrix}$ は直交行列であることを示せ。さらに、$P$ の逆行列を求めよ。

</details>

---

## 19. `8-6-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

A square matrix $A$ is called an orthogonal matrix if it satisfies $^tAA=E$. Answer the following for the matrix below.

**Sub-problem:**

Show that $Q=\begin{bmatrix}\sin\theta\cos\varphi&\cos\theta\cos\varphi&-\sin\varphi\\ \sin\theta\sin\varphi&\cos\theta\sin\varphi&\cos\varphi\\ \cos\theta&-\sin\theta&0\end{bmatrix}$ is an orthogonal matrix. Furthermore, find the inverse matrix of $Q$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

正方行列 $A$ が $^tAA=E$ を満たすとき $A$ を直交行列という。以下の行列について答えよ。

- **Sub-problem:**

$Q=\begin{bmatrix}\sin\theta\cos\varphi&\cos\theta\cos\varphi&-\sin\varphi\\ \sin\theta\sin\varphi&\cos\theta\sin\varphi&\cos\varphi\\ \cos\theta&-\sin\theta&0\end{bmatrix}$ は直交行列であることを示せ。さらに、$Q$ の逆行列を求めよ。

</details>

---

## 20. `8-6-(3)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

A square matrix $A$ is called an orthogonal matrix if it satisfies $^tAA=E$. Answer the following for the matrix below.

**Sub-problem:**

Let $R$ be the matrix from Problem 5(3). When $r\sin\theta 



eq 0$, find the inverse matrix of $R$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

正方行列 $A$ が $^tAA=E$ を満たすとき $A$ を直交行列という。以下の行列について答えよ。

- **Sub-problem:**

問5(3)の行列を $R$ とする。$r\sin\theta 



eq 0$ のとき、$R$ の逆行列を求めよ。

</details>

---

## 21. `8-Rep-1-(ii)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Let $A=\begin{bmatrix}2&k&4\\ 1&1&-1\\ 4&2&1\end{bmatrix}$.

**Sub-problem:**

When $k=-1$, find the inverse matrix $A^{-1}$ of $A$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}2&k&4\\ 1&1&-1\\ 4&2&1\end{bmatrix}$ とする。

- **Sub-problem:**

$k=-1$ のとき、$A$ の逆行列 $A^{-1}$ を求めよ。

</details>

---

## 22. `10-2-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Let $\tilde{A}$ be the adjugate matrix of a square matrix $A$ of order $n$, and let $E$ be the identity matrix of order $n$.

**Sub-problem:**

Express $|\tilde{A}|$ in terms of $|A|$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$n$ 次正方行列 $A$ の余因子行列を $\tilde{A}$、$n$ 次単位行列を $E$ とする。

- **Sub-problem:**

$|\tilde{A}|$ を $|A|$ を用いて表せ。

</details>

---

## 23. `10-6-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Find the adjugate matrix $\tilde{A}$ of the following matrix $A$, and furthermore, if $A$ is invertible, find $A^{-1}$.

$A=\begin{bmatrix}0&1&1\\ 1&0&1\\ 1&1&0\end{bmatrix}$

**Sub-problem:**

Find $\tilde{A}$, and also find $A^{-1}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次の行列 $A$ の余因子行列 $\tilde{A}$ を求め、さらに $A$ が正則である場合には $A^{-1}$ を求めよ。



$A=\begin{bmatrix}0&1&1\\ 1&0&1\\ 1&1&0\end{bmatrix}$

- **Sub-problem:**

$\tilde{A}$ を求めよ。また $A^{-1}$ を求めよ。

</details>

---

## 24. `10-Rep-1-(ii)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Consider the following two matrices $A, B$.

$A=\begin{bmatrix}1&0&-1&1\\ 2&1&0&1\\ 1&1&-1&0\\ 0&3&2&1\end{bmatrix}, B=\begin{bmatrix}4&-4&-3&9\\ 3&-1&-4&5\\ 8&5&-8&-9\\ 3&0&4&8\end{bmatrix}$

**Sub-problem:**

Find the $(4,1)$-entry of the adjugate matrix of $A$. Furthermore, use it to find the $(4,1)$-entry of $A^{-1}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次の2つの行列 $A, B$ を考える。



$A=\begin{bmatrix}1&0&-1&1\\ 2&1&0&1\\ 1&1&-1&0\\ 0&3&2&1\end{bmatrix}, B=\begin{bmatrix}4&-4&-3&9\\ 3&-1&-4&5\\ 8&5&-8&-9\\ 3&0&4&8\end{bmatrix}$

- **Sub-problem:**

$A$ の余因子行列の $(4,1)$ 成分を求めよ。さらにそれを用いて、$A^{-1}$ の $(4,1)$ 成分を求めよ。

</details>

---

## 25. `7-(15)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

For $a_1=\begin{bmatrix}1\\ 0\\ 2\\ 3\end{bmatrix}, a_2=\begin{bmatrix}1\\ 1\\ -2\\ 2\end{bmatrix}, a_3=\begin{bmatrix}3\\ 2\\ 1\\ 0\end{bmatrix}, b=\begin{bmatrix}1\\ 1\\ 4\\ k\end{bmatrix}$, answer the following question.

**Sub-problem:**

Find the condition on $k$ for there to exist real numbers $c_1,c_2,c_3$ satisfying $b=c_1a_1+c_2a_2+c_3a_3$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$a_1=\begin{bmatrix}1\\ 0\\ 2\\ 3\end{bmatrix}, a_2=\begin{bmatrix}1\\ 1\\ -2\\ 2\end{bmatrix}, a_3=\begin{bmatrix}3\\ 2\\ 1\\ 0\end{bmatrix}, b=\begin{bmatrix}1\\ 1\\ 4\\ k\end{bmatrix}$ について、次の問いに答えよ。

- **Sub-problem:**

$b=c_1a_1+c_2a_2+c_3a_3$ を満たす実数 $c_1,c_2,c_3$ が存在するための $k$ の条件を求めよ。

</details>

---

## 26. `6-(12)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

For the matrix $\begin{bmatrix}2&1&1\\ 1&-2&0\\ 1&2&1\end{bmatrix}$, answer the following question.

**Sub-problem:**

Find the third column vector of its inverse matrix.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

行列 $\begin{bmatrix}2&1&1\\ 1&-2&0\\ 1&2&1\end{bmatrix}$ について、次の問いに答えよ。

- **Sub-problem:**

逆行列の第3列ベクトルを求めよ。

</details>

---

## 27. `8-(18)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

For the matrix $A=\begin{bmatrix}1&3&1\\ 2&5&2\\ 3&4&0\end{bmatrix}$, let $\tilde{A}$ be its adjugate matrix.

**Sub-problem:**

Find the third column vector of $\tilde{A}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

行列 $A=\begin{bmatrix}1&3&1\\ 2&5&2\\ 3&4&0\end{bmatrix}$ について、$\tilde{A}$ をその余因子行列とする。

- **Sub-problem:**

$\tilde{A}$ の第3列ベクトルを求めよ。

</details>

---

## 28. `8-(19)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

For the matrix $A=\begin{bmatrix}1&3&1\\ 2&5&2\\ 3&4&0\end{bmatrix}$, let $\tilde{A}$ be its adjugate matrix.

**Sub-problem:**

Find $A\tilde{A}$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

行列 $A=\begin{bmatrix}1&3&1\\ 2&5&2\\ 3&4&0\end{bmatrix}$ について、$\tilde{A}$ をその余因子行列とする。

- **Sub-problem:**

$A\tilde{A}$ を求めよ。

</details>

---

## 29. `4-1-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Perform elementary row operations on the following matrix to transform it into reduced row echelon form.

**Sub-problem:**

$\begin{bmatrix}0&0\\ -2&3\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次の行列に行基本変形を行い、簡約行列に変形せよ。

- **Sub-problem:**

$\begin{bmatrix}0&0\\ -2&3\end{bmatrix}$

</details>

---

## 30. `4-3-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Transform the following matrix into reduced row echelon form using a sequence of elementary row operations, and find its rank.

**Sub-problem:**

$\begin{bmatrix}0&-1&3&6\\ 2&5&3&4\\ 3&7&6&9\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

次の行列を何回かの行基本変形で簡約行列に変形し、階数（rank）を求めよ。

- **Sub-problem:**

$\begin{bmatrix}0&-1&3&6\\ 2&5&3&4\\ 3&7&6&9\end{bmatrix}$

</details>

---

## 31. `2-4-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Given $A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$, find the following matrix.

**Sub-problem:**

$2A-3B$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$ のとき、次の行列を求めよ。

- **Sub-problem:**

$2A-3B$

</details>

---

## 32. `2-4-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Given $A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$, find the following matrix.

**Sub-problem:**

The matrix $X$ satisfying $2X+3A=B$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}2&-1&1\\ 1&0&-1\end{bmatrix}, B=\begin{bmatrix}-2&1&2\\ 2&3&1\end{bmatrix}, C=\begin{bmatrix}2&-1&0\\ -3&0&2\\ 0&1&4\end{bmatrix}$ のとき、次の行列を求めよ。

- **Sub-problem:**

$2X+3A=B$ を満たす行列 $X$

</details>

---

## 33. `2-6-(1)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Using the inverse formula for $2 \times 2$ invertible matrices, answer the following question.

**Sub-problem:**

Find the inverse matrix of the following matrix.

$\begin{bmatrix}\cos\theta&\sin\theta\\ \sin\theta&-\cos\theta\end{bmatrix}$

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

2次正則行列の逆行列の公式を用いて、次の問いに答えよ。

- **Sub-problem:**

次の行列の逆行列を求めよ。



$\begin{bmatrix}\cos\theta&\sin\theta\\ \sin\theta&-\cos\theta\end{bmatrix}$

</details>

---

## 34. `6-(14)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

For $A=\begin{bmatrix}1&-2\\ -2&3\end{bmatrix}, B=\begin{bmatrix}1&-2\\ 1&-1\end{bmatrix}, M=\begin{bmatrix}A&B\end{bmatrix}$, answer the following question.

**Sub-problem:**

Find the matrix $X$ satisfying $AXA=B$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

$A=\begin{bmatrix}1&-2\\ -2&3\end{bmatrix}, B=\begin{bmatrix}1&-2\\ 1&-1\end{bmatrix}, M=\begin{bmatrix}A&B\end{bmatrix}$ について、次の問いに答えよ。

- **Sub-problem:**

$AXA=B$ を満たす行列 $X$ を求めよ。

</details>

---

## 35. `2-6-(2)`

**Knowledge Component:** Matrix Operations and Inverse Matrices

**Main Instruction:**

Using the inverse formula for $2 \times 2$ invertible matrices, answer the following question.

**Sub-problem:**

Given $A=\begin{bmatrix}5&-7\\ 2&-3\end{bmatrix}, B=\begin{bmatrix}1&-2\\ -3&4\end{bmatrix}$, find the matrix $X$ satisfying $AX+2B=BA$.

<details>
<summary>Original Japanese</summary>

- **Knowledge Component:** 行列演算と逆行列
- **Main Instruction:**

2次正則行列の逆行列の公式を用いて、次の問いに答えよ。

- **Sub-problem:**

$A=\begin{bmatrix}5&-7\\ 2&-3\end{bmatrix}, B=\begin{bmatrix}1&-2\\ -3&4\end{bmatrix}$ のとき、$AX+2B=BA$ を満たす行列 $X$ を求めよ。

</details>

---
