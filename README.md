# README.md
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