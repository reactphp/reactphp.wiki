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
  * You can optionally use this simple script to format all PRs attached to a milestone: https://gist.github.com/clue/a0aa77ec6f364ee8e6412613a6c27ebf#file-milestone2release-php-L6
  * set `CHANGELOG.md` release date in stone
* If applicable, update `README.md` to include new release tag
* `$ git commit`
* `$ git tag -a vX.Y.Z` (annotated git tag)
* `$ git push origin master vX.Y.Z`
* Copy-paste the section from the `CHANGELOG.md` to the repositories' releases page (GitHub feature)
* Trigger website rebuild so release shows up online instantly (https://github.com/reactphp/website/issues/24)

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