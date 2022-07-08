Reproducible results are not guaranteed across different. This is common in many libraries that deal with PRNG, like [PyTorch](https://pytorch.org/docs/stable/notes/randomness.html) and [Stan](https://mc-stan.org/docs/2_29/reference-manual/reproducibility.html). Same results are guaranteed only when using the same:
- `liesel` release;
- Python version;
- libraries `liesel` depends on;
- operative system;
- hardware (including CPU or GPU, motherboard and memory);
- C++ compiler;
- seed.