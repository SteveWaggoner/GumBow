# GumBow

A catalog of libraries for [GUM](https://github.com/SteveWaggoner/GumLang). It
says which libraries it trusts, where their repos are, and their versions. Their
code stays in their own repos.

```sh
gum package find hello
gum package install gh.stevewaggoner.hello
```

```gum
import gh.stevewaggoner.hello.{answer}

def main() { print(answer()) }
```

GUM trusts GumBow to start with. What it lists is on
[its page](https://stevewaggoner.github.io/GumBow).

## List your library

1. Release it, with `gum library publish` in its folder.
2. Send a pull request that adds one file, `gh/<you>/<library>/source.toml`:

   ```toml
   git = "https://github.com/<you>/<repo>.git"
   path = "<the library's folder>"
   ```

That is once. GumBow finds your later releases by itself, about every hour.

## What is here

| File | What | Written by |
| --- | --- | --- |
| `gum.catalog.toml` | The catalog's name and page | People |
| `gh/<owner>/<library>/source.toml` | Where a library is | People |
| `gh/<owner>/<library>/versions.txt` | Its releases, and the exact code of each | The scheduled job |
| `blocks.txt` | What nobody should use | `gum catalog block --share` |
| `index.json`, `index.html` | The list, for `gum` and for people | The scheduled job |

To look at a library that asks to be listed: `gum catalog check gh.<owner>.<library>`.

## Setting up the scheduled job

- `GUMLANG_TOKEN`, in Settings, Secrets and variables, Actions: a fine-grained
  token that can only read the contents of `SteveWaggoner/GumLang`.
- Settings, Pages: deploy from the branch `main`, folder `/ (root)`.
