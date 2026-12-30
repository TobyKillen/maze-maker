# Contributing

Bug reports, ideas, documentation fixes and code are all welcome. Search the
existing issues first, and open one before starting a large change.

## Set up

```sh
git clone https://github.com/TobyKillen/maze-maker.git
cd maze-maker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Check your change

There are no automated tests yet. Run `python main.py` a few times and check that
each maze shows a complete path from start to end.

## Pull requests

1. Branch from `main`.
2. Keep each change small, and explain what it does and how you tested it.
3. Update the README when behaviour changes.

By contributing, you agree that your work is released under the
[MIT Licence](LICENSE) and that you will follow the
[Code of Conduct](CODE_OF_CONDUCT.md). Report security problems privately, as
described in the [security policy](SECURITY.md).
