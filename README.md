```bash
curl -fsSL ammarhaddadi.github.io/lock/main.py | uv run python3 - -m 120 -b
```

Trap mode (`-b`) locks on the first key press after arming by default. Use
`-k 3` to lock on the third press, or add `--mouse` to also lock on mouse
movement, clicks, or scrolling.
