We run automatic tests in various places. This page documents what we do where.

# Buildbot

[Buildbot](https://builder.powerdns.com/) only runs after pushes (which includes merges). It runs [our pdns-builder based builds](https://github.com/PowerDNS/pdns/tree/master/builder-support), including `make check`, for all platforms that we ship packages for. Additionally, it runs [recursor tests and bulk tests](https://builder.powerdns.com/#/builders/119/builds/487) on some recent Debian.

# Travis

Travis has been removed from the master branch and will not appear on new release branches either.

For older releases, Travis tests 'almost everything'. Some small features are missing, and not all products run with all sanitizers.

# GH Actions

We run [several workflows](https://github.com/PowerDNS/pdns/tree/master/.github/workflows) in GitHub Actions:
* [`builder`](https://github.com/PowerDNS/pdns/blob/master/.github/workflows/builder.yml) runs our pdns-builder based builds (including `make check`) for a few older distros, to catch errors there before merge (as most people develop on recent systems). This avoids surprises in Buildbot.
* [`codeql-analysis`](https://github.com/PowerDNS/pdns/blob/master/.github/workflows/codeql-analysis.yml) runs static analysis on every commit, to catch certain classes of errors.
* [`fuzz`](https://github.com/PowerDNS/pdns/blob/master/.github/workflows/fuzz.yml) runs a few minutes of fuzz testing on specific components.
* [`spelling`](https://github.com/PowerDNS/pdns/blob/master/.github/workflows/spelling.yml) spell checks our docs.

GitHub Actions run on every commit, including PRs.

# Circle

Our [CircleCI setup](`https://github.com/PowerDNS/pdns/blob/master/.circleci/config.yml`) builds all products (including ixfrdist) with UBSan and ASan, and runs all tests. There are no exclusions for any nosetests-based runs, and all auth backends are tested.

On non-master branches before January 2021 (so auth-4.4, rec-4.4, dnsdist-1.5, and older), CircleCI testing is somewhat less complete.

CircleCI runs on every commit, including PRs.

