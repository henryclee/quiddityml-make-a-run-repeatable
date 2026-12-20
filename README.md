# Make a run repeatable

[![Built on QuiddityML](https://img.shields.io/badge/Built%20on-QuiddityML-e8b44a)](https://quiddityml.com)

A result you cannot reproduce is hard to debug or trust. Pin a run's random numbers to a seed and check that they survive a trip through NumPy and a file.

## What I found

torch.manual_seed makes sure that independent runs are reproducible.  

The NumPy step needs a copy to make sure that the run through numpy back to a tensor works.

runs_match tests value, dtype, and the dict keys to make sure they're identical.

## What I built

Your code draws a run's weights and order from a seed, passes the weights through NumPy as a copy and saves the run to a file. Its check confirms the loaded run and a rerun from the same seed match the original, while seed 1 does not.

## Skills

- Random seeds
- NumPy interop
- Saving and loading
- Reproducibility

## Run it

```bash
pip install -r requirements.txt
jupyter notebook project.ipynb
```

---

Built step by step on [QuiddityML](https://quiddityml.com), the ML course where you learn by building. PyTorch, Unit 3: Working with PyTorch.
