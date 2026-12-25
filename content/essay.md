## Summary

Most of the secure hash functions ever designed have turned out to be
vulnerable to collision attacks. This includes the widely-used secure
hash functions MD5 and SHA-1.

What about pre-image and second-pre-image attacks? Have practical hash
functions historically been vulnerable to those?

I summarize here the history of attacks on secure hash functions in order
to yield an answer to that.

The main result is that there is a big gap between the history of
collision attacks and pre-image attacks. Almost *all* older secure hash
functions have fallen to collision attacks. Almost *none* have ever
fallen to pre-image attacks.

Secondarily, almost no *new* secure hash functions (designed after
approximately the year 2000) have so far succumbed to collision attacks,
either.

## Preliminaries

The input to a secure hash function is called the *pre-image* and the
output is called the *image*.

A hash function *collision* is two different inputs (pre-images) which
result in the same output. A hash function is *collision-resistant* if an
adversary can't find any collision.

A hash function is *pre-image resistant* if, given an output (image), an
adversary can't find any input (pre-image) which results in that output.

A hash function is *second-pre-image resistant* if, given *one*
pre-image, an adversary can't find any *other* pre-image which results in
the same image.

## When collision attacks don't matter

There are cases where collision-resistance doesn't matter at all and what
you care about is second-pre-image resistance.

For such uses it would be harmless to be able to generate collisions, but
harmful to be able to generate pre-images or second-pre-images. For this
purpose the relevant question is not whether hash function designs have
historically been revealed to be vulnerable to collisions but instead
whether they've been revealed to be vulnerable to (second-)pre-images.

### Hash-based digital signatures

An example of this is the construction of hash-based digital
signatures. Hash-based digital signatures are secure (resistant to
forgery) as long as the hash function they are built on has
second-pre-image resistance, e.g. [SPHINCS](https://sphincs.cr.yp.to/).

Such a hash-based digital signature would fail if its underlying hash
function failed at second-pre-image resistance, but this is the *only*
way that it could be broken—any attack which was able to forge digital
signatures against such a scheme would *have* to violate the
second-pre-image resistance of the underlying hash function.

One reason that hash-based digital signatures might be useful is that if
an attacker has a sufficiently large quantum computer, they could forge
digital signatures that rely on factorization or discrete log, such as
RSA, DSA, ECDSA, or Ed25519. There is no reason to think that such a
quantum computer would enable them to break secure hash functions,
however.

Another reason is that even if the attacker does *not* have a
sufficiently large quantum computer, but has a mathematical breakthrough
that allows them to exploit the asymmetric crypto technique (such as
factoring, discrete log, code-based crypto, etc.), then they would be
able exploit asymmetric-crypto-based digital signatures, but not
hash-based digital signatures.

What about in the other direction, though? Can't we imagine an attacker
who can break hash-based signatures but can't break
asymmetric-crypto-based signatures? No—there cannot be such an
attacker. Any attacker who can break hash-based signatures can also break
asymmetric-crypto-based signatures, because the latter rely on hash
functions in addition to relying on their asymmetric crypto primitives.

{{FIGURE_0}}

## When collision attacks *do* matter

Be careful about this! The ability to generate collisions can be
surprisingly harmful to many systems. This is one of those subtleties of
cryptographic engineering which frequently trip up engineers who are not
cryptography experts. The famous “Internet Root Cert” attack [18] is an
example of engineers working at VeriSign incorrectly thinking that their
system was not threatened by collisions (in the absence of
second-pre-images).

`git`, which uses SHA-1, is like VeriSign's MD5 certificates in this
way—it is *believed* by its developers [50] that a mere collision attack
(not second-pre-image) against SHA-1 wouldn't make git users vulnerable
to malicious action, but no-one has written a security proof showing that
git is safe against this attack.

In contrast to VeriSign and git, the cryptographic constructions
mentioned above come with proofs showing that the security of the
construction is guaranteed, assuming the security of some underlying
component. For example, the hash-based digital signature [SPHINCS](https://sphincs.cr.yp.to/) comes
with a proof that *any possible* attack which couldn't generate
second-pre-images against the hash function couldn't forge signatures.

## Results

Here are the results of my search for all state-of-the-art attacks on
widely-studied hash functions.

*The bottom line is that only one widely-studied hash function has ever
succumbed to a practical (second-)pre-image attack.*

That single exception is *Snefru-2*, designed in 1989–1990, which fell
to differential cryptanalysis immediately upon its discovery in 1990.

No other widely-studied hash function has been shown to be vulnerable to
a practical (second-)pre-image attack. Under the **Constructive 2D
Area × Time (AT)** hardware cost model (`AT ≈ W · √M` [93]), three
early pre-1995 hash functions—**MD2** (1989 [94] [2]), **MD4**
(1990 [87] [5]), and **GOST R 34.11-94** (1994 [92] [14])—have
*theoretical* pre-image attacks cheaper than brute force (`2^109`,
`2^114`, and `2^227` 2D AT respectively, all far too expensive to
execute). **No hash function designed since 1995 has any known
(second-)pre-image attack cheaper than brute force, even theoretically.**

The history of (second-)pre-image attacks is therefore quite different
from the history of collision attacks. Most hash functions have been
proven vulnerable to collision attacks more efficient than brute force,
and even to collision attacks that could be implemented in practice.

## History of attacks on hash functions

This is a timeline of the publication of hash functions and of
publication of weaknesses in hash functions.

I omit attacks on reduced-round or otherwise weakened variants of hash
functions (there are a lot of those). I omit attacks that have
unrealistic requirements, like attacks that require 2^128 precomputation
or require the messages to be 2^56 blocks long (there are a lot of those,
too).

(For why SHA-0 is marked unsafe starting in 1994 despite there being no
published attack against it at that time, see note [‡].)

{{TIMELINE}}

I label an attack as cheaper than brute force only if its
**Constructive 2D Area × Time (`AT`)** hardware price-performance—which
on a 2D silicon mesh scales for batch-parallel memory lookups as
`AT ≈ comp · √mem` (avoiding raw `comp · mem`'s false ban on
parallelism across memory while still accounting for wire length and
memory area; see Bernstein & Lange [93] and Bernstein [1])—is strictly
less than memoryless parallel brute force (`2^(n/2)` for collisions,
`2^n` for pre-images, `2^k` for cipher key recovery).

If you are aware of any other papers which fit these criteria, or if you
spot an error in this document, please write to me: zooko@z.cash.

{{FIGURE_3}}

{{NOTES}}

## Discussion

The main result of this investigation is that there is a big gap between
the historical successes of collision attacks and the almost
non-existence successes of pre-image attacks. This is evidence that a
cryptosystem which is invulnerable to collision-attacks (even if still
vulnerable to pre-image attacks) is much stronger than one which is
vulnerable to collision-attacks.

Another interesting pattern that I perceive in these results is that
*maybe* sometime between 1996 (Tiger) and 2000 (Whirlpool), humanity
learned how to make collision-resistant hash functions, and none of the
prominent secure hash functions designed since that era have succumbed to
collision attacks.

Or maybe this is just a 15-year-long hiatus (now more than 25 years as
of 2026), and in the future we'll discover how to perform collision
attacks against the "modern" secure hash functions. Looking in the
rearview mirror can't answer that for us.

### Practical single-block vs. multi-block attacks

A third structural pattern emerges when we classify every *practical*
(red) cryptanalytic hash-function attack in Figures 1 and 2 by how many
message blocks the attacker needs. Cells outlined in pale gold and rows
tagged **`1B`** on the timelines mark practical cryptanalytic attacks
that succeed on a single message block (colliding inside the first
compression call):

- **Five early designs fell to practical 1-block attacks—all colliding
  inside the first compression call:** Snefru-2 (2^13 memoryless
  collision [4] and 2^24 second-pre-image [19] on 48-byte blocks), MD4
  (< 2^2 collision on 64-byte blocks [20] [7] [6]), RIPEMD (2^18
  collision on 64-byte blocks [7] [36]), HAVAL-256-3 (< 2^7 collision on
  128-byte blocks [11] [7]), and MD5 (2^41 collision on 64-byte blocks
  [74] [95]). All five use negligible memory (mem = 2^0), so their
  Constructive 2D AT (`W · √M` [93]) costs equal their compression
  counts. In Snefru-2, RIPEMD, HAVAL-256-3, and 1-block MD5, padded
  Merkle–Damgård hashing invokes a second compression call only because
  in-band length padding overflows into a trailing block that is
  *identical* for both colliding messages; MD4's differential also
  leaves those trailing padding and length words untouched (< 56-byte
  inputs). For any caller invoking a raw single-block compression
  function without in-band length padding, all five are single-call
  breaks.
- **Even on MD5, restricting inputs to one block imposed a large cost
  penalty in 2D AT (`W · √M`):** practical 2-block MD5 collisions fell
  from 2^24.1 [9] to 2^18 [95], whereas 1-block 64-byte collisions took
  six more years to achieve (Xie & Feng 2010 at 2^47; Stevens 2012 at
  2^49.8 [74]) and still cost 2^41 [95]—all memoryless (mem = 2^0), a
  2^23 (~8.4M×) increase in 2D AT cost.
- **Only three other hash functions in this survey have suffered
  practical cryptanalytic collisions—SHA-0, SHA-1, and Panama—and every
  demonstrated practical collision on them used multi-block messages:**
  SHA-0 (4-block [27] and 2-block 2^33.6 [13], though Chabaud & Joux's
  1998 1-block attack [55] already reached 2^61 with mem = 2^0—cheaper
  than SHAttered—and was simply superseded by faster 2-block attacks),
  SHA-1 (2-block SHAttered [53] at 2^63.1 and multi-block chosen-prefix
  SHAmbles [75]; no 1-block collision from the fixed IV is known,
  although practical 1-block freestart collisions with a chosen IV were
  demonstrated at 2^57.5 [96]), and Panama (35 blocks [17]). Likewise,
  all practical chosen-prefix certificate and signature forgeries (MD5
  Rogue CA [18], SHA-1 SHAmbles [75]) relied on multi-block steering
  chains.

For protocols that keep hash inputs within a single compression call,
eliminating multi-block message freedom removes multi-block differential
steering, chosen-prefix forgeries, length-extension, and
expandable-message or multicollision attacks—and raised MD5's 2D AT
collision cost by ~8.4M× (2^23). Single-block compression calls alone do
not prevent offline collisions once a compression function's
differential margin erodes (as five early designs showed). For
hash-based signature schemes such as BLINCS and SPHINCS+, the stronger
historical defense is that their single-block tweaked compression calls
rely on *target-collision / second-pre-image resistance* (eTCR /
multi-target TCR) rather than offline collision resistance—a property
against which only Snefru-2 (1990) in this entire survey has ever
suffered a practical break.

## Acknowledgments

Thanks to Daira Hopwood, Andreas Hülsing, and Samuel Neves for comments on this note.

{{REFERENCES}}
