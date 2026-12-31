# deepick's branch of QLever

This fork carries fixes that deepick needs before an upstream release has them.

| Branch | Content |
|---|---|
| `master` | upstream's `master`, unchanged |
| `deepick` | an upstream release tag plus our patches; what our servers run |
| one branch per fix | based on `master`, for a pull request upstream |

## Patches on `deepick` (on top of v0.7.0)

| Patch | Branch for upstream | Upstream |
|---|---|---|
| Apply a FILTER before the next OPTIONAL if its variables are final | `filter-after-optional` | ad-freiburg/qlever#4262 |
| Do not lose the condition of an OPTIONAL when another FILTER is applied | `keep-optional-condition` | ad-freiburg/qlever#4261 |

## Adding a fix

1. Branch from `master`, one commit with a test, so that it can go upstream as it is.
2. `git cherry-pick` it onto `deepick` and add it to the table above.
3. Push `deepick`. The workflow `deepick package` runs QLever's tests and builds the Debian package.

## Releasing

Tag `deepick` as `deepick-<QLever version>-<n>`, e.g. `deepick-0.7.0-1`, and push the tag. Once the tests have
passed, the workflow publishes `qlever-bin_0.7.0-1+deepick1~trixie~deb13_amd64.deb` as a release of this fork.
The version sorts after upstream's `0.7.0-1` and before `0.7.0-2` and `0.7.1`.

## Moving to a new upstream release

1. Sync `master` (`gh repo sync deepick/qlever -b master`) and fetch upstream's tags.
2. `git rebase --onto <new tag> <old tag> deepick`. Drop the patches the release contains, update the table.
3. Compare the old and the new version on real queries before a server gets it.

This repository is public: no data, queries or host names of deepick in commits, tests or issues.
