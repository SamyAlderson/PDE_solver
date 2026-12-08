# PDE_solver

Partial differential equation solver using finite difference methods

A python project kept deliberately small: read the code, run the tests,
change one thing at a time.

## Layout

```text
.github/workflows/ci.yml
.gitignore
LICENSE
README.md
src/grid.py
src/main.py
src/pde_solver.py
src/visualisation.py
tests/test_grid.py
tests/test_pde_solver.py
```

## Getting started

```bash
git clone https://github.com/SamyAlderson/PDE_solver.git
cd PDE_solver
```

```bash
make test
```

## What is inside

- The implementation lives in the source tree, without runtime dependencies.
- The test suite runs offline and prints a summary.
- Continuous integration reproduces the same steps on every push.

## Design notes

The code favours explicit data structures over clever shortcuts. Functions have
one job, keep their invariants visible, and fail loudly on invalid input.

## Contributing

Issues and pull requests are welcome. Keep patches focused, add a test for the
behaviour you change, and describe the reasoning in the commit message.

---

## Original notes

# Lint & Format
## Ruff check

- Fixing README.md for Ruff check

```python
# noinspection SpellCheckingInspection
import ruff

def check_readme():
    # check for spelling errors
    result = ruff.run(['README.md'], config={'spelling': True})
    if result['spelling']:
        print("Spelling errors found in README.md")
        return False
    return True

if __name__ == "__main__":
    if check_readme():
        print("README.md is clean")
    else:
        print("README.md has spelling errors")
```

## License

MIT — see [LICENSE](LICENSE).
