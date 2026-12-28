# Elements of order 3 in the Tate–Shafarevich group

We list elements of order 3 in the Tate–Shafarevich group for elliptic curves $E$ over $\mathbb{Q}$. To compile this data we started with the list of elliptic curves over $\mathbb{Q}$ in the [LMFDB](https://www.lmfdb.org/EllipticCurve/Q/) (accessed December 2026) with analytic order of $\text{Ш}$ divisible by 3. For each such curve we expect to find a subgroup of $\text{Ш}$ isomorphic to $\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$. We have found such a subgroup in all cases. As per the current range of the LMFDB, the tables are complete up to conductor 500,000, but also contain some curves of larger conductor.

## Tables by conductor

- [000000–099999](sha3eqns.000000-099999)  (8982 elliptic curves in 5976 isogeny classes)
- [100000–199999](sha3eqns.100000-199999)  (10762 elliptic curves in 7327 isogeny classes)
- [200000–299999](sha3eqns.200000-299999)  (11170 elliptic curves in 7822 isogeny classes)
- [300000–399999](sha3eqns.300000-399999)  (11417 elliptic curves in 7962 isogeny classes)
- [400000–499999](sha3eqns.400000-499999)  (11304 elliptic curves in 7883 isogeny classes)
- [500000-99999999](sha3eqns.500000-99999999)  (7016 elliptic curves in 6673 isogeny classes)
- [100000000-299999999](sha3eqns.100000000-299999999)  (9676 elliptic curves in 9493 isogeny classes)

## Format of the data

The first line of each entry specifies an elliptic curve $E$ over $\mathbb{Q}$. This data is taken directly from the LMFDB. The quantities listed are, in order:

1. The LMFDB curve label.
2. The Cremona curve label.
3. The coefficients $[a_1,a_2,a_3,a_4,a_6]$ of a minimal Weierstrass equation.
4. The Mordell–Weil rank.
5. The invariant factors of the torsion subgroup.
6. The analytic order of $\text{Ш}$.

We then list $(3^k-1)/2$ ternary cubics representing a subgroup of the 3-Selmer group of $E$ isomorphic to $(\mathbb{Z}/3\mathbb{Z})^k$, where $k=2$ or $4$ (the latter in only 23 cases so far, listed [here](sha3-list-wide.txt)). Each ternary cubic represents a non-zero element of the subgroup and its inverse. The coefficients are listed in the order

$$
x^3,\quad y^3,\quad z^3,\quad x^2y,\quad x^2z,\quad y^2x,\quad y^2z,\quad z^2x,\quad z^2y,\quad xyz.
$$

## Properties of the ternary cubics

We have checked that each subgroup of the 3-Selmer group listed has trivial intersection with the image of the Mordell–Weil group. (In all examples so far the Mordell–Weil rank is 0, 1 or 2.) Therefore each cubic listed is a **counterexample to the Hasse principle**.

The ternary cubics listed are minimised and reduced in the sense described in [[4](#ref-4)]. We have also arranged that the reduction mod $p$ at each prime $p$ is geometrically (i.e. over the algebraic closure of $\mathbb{F}_p$) either an irreducible cubic, or the union of a non-singular conic and a line. This guarantees local solubility.

## Computation and related data

These tables were constructed using programs written in [Magma](https://magma.maths.usyd.edu.au/magma/) by Michael Stoll, Steve Donnelly and myself, based on the papers [[1](#ref-1), [2](#ref-2), [3](#ref-3), [4](#ref-4)].

An earlier version of these tables (dating from 2013) is available [here](https://www.dpmms.cam.ac.uk/~taf1000/g1data/order3.html).

A similar study of elements of $\text{Ш}$ of order 5 is available [here](https://www.dpmms.cam.ac.uk/~taf1000/g1data/order5.html).

## Example

One of the cubics listed for the elliptic curve `24300.z1` is

$$
\begin{aligned}
F(x,y,z)={}&3x^3+3y^3+4z^3+8x^2y+4x^2z+4y^2x+2y^2z-4z^2x+7z^2y.
\end{aligned}
$$

This is equivalent to Selmer's cubic $G(x,y,z)=3x^3+4y^3+5z^3$ via

$$
F( 36x-28y-20z, 9x+48y+15z,9x-32y+35z )  = 2^4 \cdot 3^5 \cdot 5^2 \cdot G(x,y,z).
$$

The equivalence may be found using the method in [[5](#ref-5)], as implemented in the Magma function `IsEquivalent`.

## References

<a id="ref-1"></a>
**[1]** J.E. Cremona, T.A. Fisher, C. O'Neil, D. Simon and M. Stoll,  Explicit *n*-descent on elliptic curves, I. Algebra, *J. reine angew. Math.* **615** (2008), 121–155.

<a id="ref-2"></a>
**[2]** J.E. Cremona, T.A. Fisher, C. O'Neil, D. Simon and M. Stoll, Explicit *n*-descent on elliptic curves, II. Geometry, *J. reine angew. Math.* **632** (2009), 63–84.

<a id="ref-3"></a>
**[3]** J.E. Cremona, T.A. Fisher, C. O'Neil, D. Simon and M. Stoll, Explicit *n*-descent on elliptic curves, III. Algorithms, *Math. Comp.* **84** (2015), no. 292, 895–922.

<a id="ref-4"></a>
**[4]** J.E. Cremona, T.A. Fisher and M. Stoll, Minimisation and reduction of 2-, 3- and 4-coverings of elliptic curves, *Algebra & Number Theory* **4** (2010), no. 6, 763–820.

<a id="ref-5"></a>
**[5]** T.A. Fisher, Testing equivalence of ternary cubics, in *Algorithmic number theory*, F. Hess, S. Pauli, M. Pohst (eds.), Lecture Notes in Comput. Sci., **4076**, Springer, 2006, 333–345.

---

*Last updated 28th December 2026.*
