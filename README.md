# Sphinx drops `@` from unlinked decorator references

The page declares `example` as a Python decorator and references it twice with
`:py:deco:`. The `!` prefix suppresses the hyperlink on the second reference.

Run both builds from the repository root.

```sh
uvx --python 3.12 --from 'sphinx==8.2.3' sphinx-build -b html -W . _build/8.2.3
uvx --python 3.12 --from 'sphinx==9.1.1' sphinx-build -b html -W . _build/9.1.1
```

Open `index.html` in each build directory and compare the two references.

| Sphinx | Linked reference | Unlinked reference |
| --- | --- | --- |
| 8.2.3 | `@example` | `@example` |
| 9.1.1 | `@example` | `example` |

The expected text for both references is `@example`.
