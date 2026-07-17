# Codecore Custom Action

A simple custom GitHub Action written in JavaScript. Greets someone by name and records the time it ran.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `who-to-greet` | Yes | `hello` | Who to greet |

## Outputs

| Output | Description |
|---|---|
| `time` | The time you were greeted |

## Usage

```yaml
- name: Greet someone
  uses: <your-org>/codecore-custom@main
  with:
    who-to-greet: "World"
```

## Development

```bash
npm install        # install dependencies
npm run build      # bundle index.js -> dist/index.js (required before committing)
```

Always run `npm run build` after editing `index.js` — GitHub Actions runs the bundled
`dist/index.js`, not the source file directly, so `dist/` must be committed and kept in sync.
