# SuperContext plugins

Connect Claude Code or Codex to [SuperContext](https://trysupercontext.com), a Mac app that records your work as contexts. Your agent keeps the context for its work up to date, and answers questions like "What did I work on yesterday?" or "Where did I leave off?"

Requires the SuperContext Mac app in `/Applications`.

## Install

Claude Code:

```sh
claude plugin marketplace add somecatco/supercontext-plugins
claude plugin install supercontext@supercontext
```

Codex:

```sh
codex plugin marketplace add somecatco/supercontext-plugins
codex plugin add supercontext@supercontext
```

Then start a new session.

## License

[MIT](LICENSE). It does not grant rights to use the SuperContext name or logo.
