Before merging a PR, one must ensure that following conditions are met:

* All specs, scenarios and unit tests are passing on Travis-CI;
* Scrutinizer-CI does not report any critical issues or significant code quality decrease;
* Appropriate ``CHANGELOG.md`` and ``UPGRADE.md`` files are updated;
* A relevant documentation PR is opened.
* Migration script is generated when needed.