---
title: "SPAKE2 in Golang: ECDH, SPAKE2 and Curve Ed25519"
date: "2018-08-28T20:25:00+05:30"
slug: "golang_spake2_4"
categories: ["development"]
tags: ["go", "golang", "spake2", "cryptography", "ecc"]
author: "copyninja"
summary: "Fourth post in SPAKE2 in Golang series. This post is my notes on ECDH, SPAKE2 and curve Edwards25519 group"
math: true
---

In my [previous post](https://copyninja.info/blog/golang_spake2_3.html) I talked about finite field and how it helps in *Elliptic Curve Cryptography*. In this post we will see briefly how Diffie-Hellmann key exchange varies with use of *Elliptic curve* groups, then we will see SPAKE2 original variant followed by Elliptic curve version and finally we will have a look at curve Ed25519 which is used as default group in *python-spake2* module.

# Elliptic Curve Diffie-Hellman (ECDH)

In the previous post we defined the domain parameter of elliptic curve cryptography as $(p, a, b, G, n, h)$. Now we will see how we use this in Diffie-Hellman Key exchange.

Diffie-Hellman key exchange is a way to securely exchange cryptographic key over public channel. Original Diffie-Hellman protocol used **multiplicative group of integers modulo p** where <span class="title-ref">p</span> is the a large prime and <span class="title-ref">g</span> a generator for subgroup (as we saw in earlier post). The protocol can be explained as follows

1.  Alice and Bob agrees on <span class="title-ref">p</span> and <span class="title-ref">g</span> belonging to group <span class="title-ref">G</span>
2.  Alice selects <span class="title-ref">a</span> belonging to <span class="title-ref">G</span> and calculates $A = g^a \bmod{p}$
3.  Bob selects <span class="title-ref">b</span> belonging to <span class="title-ref">G</span> and calculates $B = g^b \bmod{p}$
4.  Alice sends Bob <span class="title-ref">A</span>
5.  Bob sends Alice <span class="title-ref">B</span>
6.  Now Alice calculates $s = B^a \bmod{p}$
7.  Now Bob calculates $s = A^b \bmod{p}$

Mathematically <span class="title-ref">s</span> computed by both Alice and Bob are same and hence both share a shared secret now.

$$
s = B^a \bmod{p} = g^{ba} \bmod{p} = A^b \bmod{p} = g^{ab} \bmod{p}
$$

Since group is Abelian $g^{ba} \bmod{p} = g^{ab} \bmod{p}$ and hence both side will come to same shared key.

Now in ECC,

1.  private key $d$ is a random integer choosen from $\{1, \dots, n -
    1\}$ where <span class="title-ref">n</span> is the order of subgroup
2.  public key is the point $H = dG$ where <span class="title-ref">G</span> is the base point of subgroup.

With above now we can write Diffie-Hellman key exchange as

1.  Alice selects private key $d_A$ and public key $H_A = d_AG$ and sends it to Bob
2.  Bob selects private key $d_B$ and public key $H_B = d_BG$ and sends it to Alice
3.  Alice calculates $S = d_AH_B$ and Bob calculates $S = d_BH_A$ which if you see carefully is one and same and Alice and Bob now share a secret key!.

$$
S = d_A H_B = d_A (d_B G) = d_B (d_A G) = d_B H_A
$$

In both cases observer only sees the public key and will not be able to find discrete logarithm (hard problem), given the numbers are large prime.

Advantage of ECDH is its faster as its replacing the costly exponentiation operation with *scalar multiplication* without reducing hardness of the problem.

# SPAKE2 Protocol

Now that we understood Diffie-Hellman exchange and saw how to apply Elliptic curve in Diffie-Hellman exchange, lets see what is SPAKE2 protocol. This paper by [Abdalla and Pointcheval](https://www.di.ens.fr/~pointche/Documents/Papers/2005_rsa.pdf) gives full explanation of SPAKE2 and proof of its security. I highly recommend reading the paper as I can only summarize my understadning here.

SPAKE2 is a variation of Diffie-Hellman problem we described above. Domain parameters for SPAKE2 are $(G, g, p, M, N, H)$

- <span class="title-ref">G</span> is the group
- <span class="title-ref">g</span> is the generator for group
- <span class="title-ref">p</span> is the big prime which is order of group
- $M, N \in G$ and are selected by Alice and Bob respectively
- <span class="title-ref">H</span> is the hash function used to derive final shared key.

Along with this SPAKE2 both side will have common password $pw \in Z_p$. Protocol is defined as follows

1.  Alice selects a random scalar $x \xleftarrow{R} Z_p$ and calculates $X \leftarrow g^x$.
2.  Alice then computes $X^* \leftarrow X \cdot M^{pw}$
3.  Bob selects a random scalar $y \xleftarrow{R} Z_p$ and calculates $Y \leftarrow g^y$.
4.  Bob then computes $Y^* \leftarrow Y \cdot N^{pw}$.
5.  $X^*, Y^*$ are called pake messages and are sent to other side. i.e. Alice sends $X^*$ to Bob and Bob sends $Y^*$ to Alice.
6.  Alice computes $K_A \leftarrow (Y*/N^{pw})^x$ and Bob computes $K_B
    \leftarrow (X^*/M^{pw})^y$
7.  Shared Key is calculated by Alice as $SK_A \leftarrow
    H(A,B,X^*,Y^*,pw,K_A)$ and Bob computes $SK_B \leftarrow H(A,B,X^*,Y^*,
    pw, K_B)$

$SK_A = SK_B$ because mathematically value $K_A = K_B$ (you can expand $X^*$ and $Y^*$ in step <span class="title-ref">6</span> aboveand see that they are really same).

In step <span class="title-ref">7</span> we calculate Hash of transcript, where <span class="title-ref">A</span> and <span class="title-ref">B</span> are identities of Alice and Bob. and rest is calculated during protocol execution.

One thing to note here is paper does not define what are identities or which hash function is used. This allows some creativity from implementer side to choose things. For *python-spake2* interoperability *Brian* has written a [detailed blog post](http://www.lothar.com/blog/57-SPAKE2-Interoperability/) describing decision he has taken for all these points which are not defined in original paper.

# Curve Ed25519 Group

Now that we have seen the SPAKE2 protocol, we will next see the use of Elliptic Curve groups in it and see how it varies.

SPAKE2 uses *Abelian Group* with large number of "elements". We know that Elliptic curve groups are Abelian groups, so we can fit them in SPAKE2. [Brian Warner](http://lothar.com/blog/) has choosen elliptic curve group *Ed25519* (some times also referred as X25519) as default group in *python-spake2* implementation. This is the same group which is used in *Ed25519 signature scheme*. The difference between multiplicative integer group modulo p and elliptic curve group is that, element in integer group is just a number but in elliptic curve group its a point. (represented by 2 co-ordinates).

Curve Ed25519 which is actually called Edwards25519 is a *twisted Edwards curve*, defined in affine form as $ax^2 + y^2 = 1 + dx^2y^2$ where $d \in k\{0,1\}$.

- $q = 2^{255} - 19$ is the order of curve groups
- $l = 2^{252} + 27742317777372353535851937790883648493$ is the order of curve subgroup.
- $a = -1$
- $d = \frac{-121665}{121666}$
- Base point $B$ is unique and has y-co-ordinate <span class="title-ref">:math:4/5</span> and x co-ordinate is positive.

Curve itself is given as $E/\mathbb F_q$

$$
-x^2 + y^2 = 1 - \frac{121665}{121666} x^2y^2
$$

This curve is birationally equivalaent to the Montgomery curve known as *Curve25519*. If you are wondering what *25519* is?, well its in the order of group i.e. $2^{255} - 19$.

Till now we were working with elliptic curves with affine co-ordinates, i.e. each point is represented as $(x,y)$. But for fast operation twisted edwards curve introduces new type of co-ordinates called *Extended Co-ordinates* where *x, y* is represented as *X,Y,T and Z*, and affine co-ordinates are represented using the extended co-ordinates as follows

$$
\begin{aligned}
x = X/Z \\
y = Y/Z \\
x*y = T/Z \\
\end{aligned}
$$

Initial base point is converted to extended co-ordinate using <span class="title-ref">Z</span> as 1. In all above case the operations are $mod q$. Additionally all division operations are actually multiplication with inverse of element.

We also noted above, Base point represented using only y co-ordinate. This is because x co-ordinate can be recovered from y, using twisted edwards curve equation we defined above. In most of libraries you will see that this compressed notation of representing a point as just <span class="title-ref">y</span> co-ordinate is used. (Its called *CompressedEdwardsY* in Rust's *curve25519-dalek* crate.)

In all above case the operations are $mod q$. Additionally all division operations are actually multiplication with inverse of element.Inverse of a element is calculated as point raised to power <span class="title-ref">q-2</span> modulo <span class="title-ref">q</span>. I could not find the technical/mathematical reason behind this. If some one knows please let me know. So the inverse operation can be mathematically defined as follows.

$$
x^{-1} = x^{q - 2} \bmod{q}
$$

The addition and doubling operations are as per algorithms defined in [hyperelliptic.org post](http://www.hyperelliptic.org/EFD/g1p/auto-twisted-extended-1.html). We have seen scalar multiplication in [second post of this series](https://copyninja.info/blog/golang_spake2_2.html), which depends on addition and doubling operation.

## SPAKE2 using Ed25519 group

Unlike normal elliptic curve here the domain parameters are slightly different. Ed25519 domain parameters are defined as $(q, d, B, l)$ where <span class="title-ref">q</span> gives the order of elliptic curve group and <span class="title-ref">l</span> is the order of subgroup. <span class="title-ref">B</span> is the base point of the group.

Now lets rewrite original SPAKE2 protocol using elliptic curve groups

1.  Alice selects a random scalar $x \xleftarrow{R} E/\mathbb F_q$ and calculates $X \leftarrow B \cdot x$ and computes $X^* \leftarrow X + M \cdot
    pw$. Alice sends $X^*$ to Bob.
2.  Bob selects random scalar $y \xleftarrow{R} E/\mathbb F_q$ and calculates $Y \leftarrow B \cdot y$ and computes $Y^* \leftarrow
    Y + N \cdot pw$. Bob sends $Y^*$ to Alice.
3.  Alice now calculates $K_A \leftarrow (Y^* - N \cdot pw) \cdot x$
4.  Bob now calculates $K_B \leftarrow (X^* - M \cdot pw) \cdot y$
5.  Shared key is calculated by Alice $SK_A \leftarrow H(A, B, X^*, Y^*,
    pw, K_A)$ and by Bob $SK_B \leftarrow H(A,B, X^*, Y^*, pw, K_B)$

In 3 and 4 if you expand $X^*$ and $Y^*$ you will see that $K_A = K_B$. And given password used by both sides are same we will arrive at same shared key.

As you see above protocol for SPAKE2 remains same only things what changed from earlier is operations, exponentiation is changed to multiplication and division to substraction. Since we do not explicitly define substraction what we do is negate the password and do addition instead.

# Conclusion

So we now have seen all the basics needed to start writing the actual Go code to implement SPAKE2 library. It was bit long I know but if you know the basics writing code is a cake walk!. (quoting from Ramakrishnan). So in the next post I will start writing implementation notes.
