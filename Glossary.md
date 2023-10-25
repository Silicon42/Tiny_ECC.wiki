+ **characteristic** Base prime of the Galois Field, ie GF(2^4) has characteristic 2.
+ **q** Alphabet size of a Galois Field, for characteristic 2 fields this is a power of 2.
+ **n** Block length of a Reed-Solomon code measured in symbols, at most q-1 for BCH view encoding.
+ **k** Message length of a Reed-Solomon code measured in symbols.
+ **t** Number of errors that a Reed-Solomon code can correct $t=\lfloor\frac{n-k}{2}\rfloor$.
+ **&alpha;** Primitive/generator element whose exponentiation can reach all field values excepting 0, for characteristic 2 fields this is almost always chosen to be 2.
+ **c** Aka FCR or first consecutive root. The power &alpha; that is the lowest out of the consecutive roots used to create the generator polynomial.