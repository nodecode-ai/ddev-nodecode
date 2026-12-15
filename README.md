# ddev-nodecode

A DDEV add-on that puts the [Nodecode](https://nodecode.ai) CLI in the web container.

## Installation

```bash
ddev add-on get nodecode-ai/ddev-nodecode
ddev restart
```

## Usage

```bash
ddev nodecode --version
```

The first run installs Nodecode with `curl -fsSL https://nodecode.ai/install.sh | sh`.

Nodecode is an open-source living agent written in Lisp that remembers your project between sessions and runs its own tools. It ships with Cyber v1, an abliterated LLM API hosted in Europe with zero data retention. https://nodecode.ai
