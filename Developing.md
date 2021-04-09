# Pull Requests

## General Guidelines

1. please make sure trailing white spaces are removed (git diff shows these as big red blocks)

2. make sure all PRs are up to date with the latest master; it will reduce the complication of the PRs

3. When a commit or pull request resolves an issue, be sure to [add a line like "resolves #N"](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue) (where N is an issue number) when that gets merged to master, it automatically closes the issue

4. In order to avoid checkout conflicts on case-insensitive platforms, as well as to avoid confusion in general, make sure that new files that are committed to the repository have names that differ from other files by more than just capitalization. 

# ASGS Brew

## Adding Packages

When adding packages to ASGS Brew the pull request ["Added nco v4.9.8 to list of supported programs. #427"](https://github.com/jasonfleming/asgs/pull/427) provides a concise example of the changes required to implement a new package.