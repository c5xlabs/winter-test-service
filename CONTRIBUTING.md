# Contributing

## Read first

- [context/index.md](./context/index.md): planning or making any change here
- [context/architecture.md](./context/architecture.md): changing the api, the worker, the schema, or the broker access

## Delivery

- **Landing**: pull request, with bypass. Maintainers may push to `master` directly, since few people write here;
  everyone else opens a pull request.
- **History**: linear and rebased, so each commit reads as one change to the fixture. GitHub does not protect `master`.
- **Required checks**: none enforced by GitHub. The `CI` workflow runs on every pushed branch and pull request. Wait for
  it before merging; a maintainer who pushes directly runs the same commands first.

## Commit messages

Conventional Commits with the scope `winter-test-service`.

## Checks

A change passes the verification methods in [context/verification/matrix.md](./context/verification/matrix.md) before it
lands. Those methods follow winter-canon's
[verifiability matrix](https://github.com/c5xlabs/winter-canon/blob/master/verifiability-matrix.md) convention, which
governs how a repository declares them.
