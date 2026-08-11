# GitHub Actions self-repository symlink reproduction

This repository demonstrates a GitHub Actions runner failure when the new
`$/` self-repository action syntax is used in a repository containing an
unrelated dangling symbolic link.

## Repository contents

- `.github/actions/noop/action.yml`: a self-contained composite action
- `.github/workflows/reproduce.yml`: invokes the action with
  `uses: $/.github/actions/noop`
- `unrelated-link`: a tracked symbolic link to the intentionally absent
  `generated/missing.txt`

## Expected behavior

The runner loads the no-op action and prints its success message. The unrelated
symbolic link is not part of the referenced action and should have no effect.

## Actual behavior

The job fails during **Set up job**, before any step runs, with an error similar
to:

```text
Could not find file '.../_actions/_temp_.../_staging/<repository-sha>/unrelated-link'.
```

Replacing the `$/` reference with `./.github/actions/noop` and checking out
the repository avoids the failure.

This behavior was observed with GitHub Actions runner version `2.336.0`.

## Related feature

- [GitHub changelog announcement](https://github.blog/changelog/2026-07-30-reference-same-repository-actions-with-self-repository-syntax/)
- [actions/runner implementation PR #4457](https://github.com/actions/runner/pull/4457)
