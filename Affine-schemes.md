In theory, an affine scheme of finite type can be modeled as Spec(A) where A = k[x]/I is a quotient of a polynomial ring k[x] = k[x_1,...,x_n] over a Noetherian base ring k modulo an ideal I. 

In practice, an affine scheme often occurs in the form of a principal open subset of another affine scheme, which then does not automatically provide the encoding of the form of a quotient of a polynomial ring. This has the form of the localization of a ring A (as above) at a polynomial f. 

Therefore, an affine scheme is modeled by a polynomial algebra as above and an additional field denom which contains a list of polynomials at whose product the ring is assumed to be localized.

There are various ways to implement models for such localizations, for instance via Rabinowitsch's method by adding a new variable, say u, for the inverse of f via 1-fu, or by saturation by f. Depending on the purpose, different approaches and algorithms can and need to be used. Within the AffineScheme structure, we therefore only store the data necessary for deriving any of these implementations and in addition further fields for caching any such intermediate result such as the explicit ring A[u]/(1-fu), or the saturated ideal I'. 

Whenever implementing new algorithms requiring the computations of expensive intermediate results, make sure you add the respective field for caching! 