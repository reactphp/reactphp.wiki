This page describes how releases of ReactPHP's individual components are handled.
As such, this information mostly applies to ReactPHP's component maintainers instead of their users (consumers).

We're putting this information out here in order to maintain a transparent process and achieve consistent results.

## Components

ReactPHP used to consist of a *core* repository containing all evented *core components*.
These components were also exported via a subtree split script into individual read-only repositories.
This approach worked out good at the start but soon after turned out to be hard to maintain.

Nowadays, each component lives in its own, individual repository.
This also means each components has its own code base, maintainers, PRs, issues, tags and ultimately release cycle.

## Release checklist

This applies when tagging a new release.

* make sure milestone on GitHub has all issues closed
  (otherwise delay release or move issues to other milestone as appropriate)
* close milestone on GitHub
* make sure `CHANGELOG.md` is complete
  * each item should have ticket number for reference and author for attribution noted
  * You can optionally use this simple script to format all PRs attached to a milestone: https://gist.github.com/clue/a0aa77ec6f364ee8e6412613a6c27ebf
  * set `CHANGELOG.md` release date in stone
* If applicable, update `README.md` to include new release tag
* `$ git commit`
* `$ git tag -a vX.Y.Z` (annotated git tag)
* `$ git push origin master vX.Y.Z`
* Draft a new release on GitHub and select the pushed tag, then copy-paste the section from the `CHANGELOG.md` to description and publish the release
  > Reminder, make sure the changelog and release tag is pushed separately in the previous step, as the releases page will otherwise only create a lightweight tag with no changelog file.
* Trigger website rebuild [via GitHub actions](https://github.com/reactphp/website/actions/workflows/ci.yml) so release shows up online instantly (context: https://github.com/reactphp/website/pull/53)
  > This step should trigger automatically, double-check or otherwise trigger a manual rebuild as instructed.
* Create new discussion in the [Announcements category](https://github.com/orgs/reactphp/discussions/categories/announcements) with the section from `CHANGELOG.md` as description, make sure to link every PR (example: https://github.com/orgs/reactphp/discussions/467)
* Send out a tweet from the [ReactPHP Twitter account](https://twitter.com/reactphp) containing a screenshot of the GitHub release changelog, a link to the GitHub release and some context what the release is about (example: https://twitter.com/reactphp/status/1567860543116951557)
* After sending out a tweet, check that @reactphp-bot forwarded it to the [ReactPHP Gitter channel](https://gitter.im/reactphp/reactphp)
  > The bot forwards every tweet from the ReactPHP Twitter account automatically again since November 2026, usually within a few minutes. If it does not show up within ~15 minutes, post the tweet link by hand, as a one-liner plus the bare tweet URL on its own line so it unfurls.

> The release process currently involves a lot of manual steps, which can be quite time consuming and thus leaves room for improvements. There are already plans to use more automation in the future, any input is welcome.

## Security release checklist

This applies when a release fixes a security issue reported through a [GitHub security advisory](https://docs.github.com/en/code-security/security-advisories).
It runs in addition to the release checklist above, not instead of it.

Work on the fix happens in the advisory's temporary private fork, so it stays invisible until it is merged.

Prepare all of this while the fix is still private:

* Set the advisory's patched version to the version about to be tagged, as this is the version Dependabot names in its alert. Publishing with it empty tells users they are affected and gives them nothing to upgrade to.
* Check the advisory description covers the same scope the `CHANGELOG.md` entry claims, which is easy to miss when a component is affected on both the client and the server side and the advisory only describes one of them.
* Trim any proof of concept down to a minimal reproduction, enough to verify the issue without shipping a ready-made attack kit.
* In `CHANGELOG.md`, link each GHSA and credit every reporter and every fixer.

Merging the fix out of the private fork is what makes the code public, so it is also the signal to publish the advisories, and only then to tag and release:

* Merge the fix into every affected branch
* Publish the advisories, which also pushes the CVE record to the CVE List and triggers the Dependabot alerts
* Run the release checklist above

> A short gap between the merge and the release is unavoidable. Keep it short, since the fix is readable in the public diff from the moment it merges, while the `CHANGELOG.md` links to each GHSA only resolve once the advisory is published.

Afterwards, confirm each advisory resolves at `https://github.com/advisories/GHSA-...` and that the CVE record exists. When creating the announcement discussion, check the credits against the published release, as the discussion is copied from `CHANGELOG.md` and easily picks up an earlier revision that drops reporters or fixers added later.

## Component checklist

This applies when creating a new component.

* Create GitHub repository in the reactphp organization (create repository "reactphp/foo")
* Create new team with the same name as the component (create new team named "foo")
* Assign push access for team to Github repository (team "foo" can push to "reactphp/foo")
* Add individual maintainers to team (add user "bar" to team "foo")
* Set up services:
  * Packagist
  * Travis CI
  * GitHub IRC hook
* Check the following files:
  * `composer.json`
  * `phpunit.xml`
  * `.travis.yml`
  * `LICENSE`
  * `README.md`
  * `CHANGELOG.md`