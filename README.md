# IronVault KMS — ProVerif Security Analysis

A symbolic security analysis of the IronVault Key Management System (KMS) using **ProVerif 2.05**.

The model investigates a potential **Key Attribute Confusion** vulnerability involving Wrap, Unwrap, and Decrypt operations.

## Requirements

- [ProVerif](https://bblanche.gitlabpages.inria.fr/proverif/) (tested with v2.05)
- OPAM (OCaml Package Manager)
- Graphviz (optional, for graphical attack traces)

### Installation (macOS)

```bash
brew install opam graphviz
opam init
opam install proverif
eval $(opam env)
```

## Running the Model

Run the security verification:

```bash
proverif ironvault.pv
```

Generate a graphical attack trace:

```bash
mkdir -p graph
proverif -graph graph ironvault.pv
```

Open the generated PDF:

```bash
open graph/*.pdf
```

## Security Property

The model checks whether an attacker can recover the protected flag:

```proverif
query attacker(flag).
```

**Verification result:**

```text
RESULT not attacker(flag[]) is false.
A trace has been found.
```

ProVerif identifies an attack involving:

1. Wrapping the master key with another KEK.
2. Unwrapping it with the `DEK` attribute.
3. Importing the same key material under a new key ID.
4. Decrypting the protected flag using the imported key.
