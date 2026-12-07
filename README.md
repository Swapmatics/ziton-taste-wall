# Ziton taste wall

Forty-five static homepage variants for a luxury law practice. Each file is one formal idea. They share a technical contract, not a visual family.

The contract is [scripts/validate_taste_wall.py](scripts/validate_taste_wall.py). It fails the build when a variant breaks the rules: one `h1`, a primary nav landmark, in-page links that resolve, contact on the footer, one `:root` block, valid color tokens, and no text opacity. Muted type uses a `--muted` token.

The same command is the build on three hosts:

- GitHub Actions runs it on every push and pull request to `main` ([.github/workflows/contract.yml](.github/workflows/contract.yml)).
- Netlify runs it as the build command (`netlify.toml`).
- Vercel runs it as the build command (`vercel.json`).

A failed contract does not ship.

Live index: https://swapmatics.github.io/ziton-taste-wall/

```bash
python3 scripts/validate_taste_wall.py
```
