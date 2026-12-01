# bidama-kazu

kazu (数): numbers — abs, sign, clamp, pow, near

kazu (数): a blue bidama: numbers — abs, sign, clamp, pow, near

## Use

In a project's Bluefile:

```
source("bidama-kazu", "github:pleme-io/bidama-kazu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kazu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kazu/kazu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kazu` with its history.
