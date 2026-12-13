# Security policy

This policy covers every duka.tr repository and the [duka.tr](https://duka.tr) website.

## Reporting a vulnerability

Please **do not** report security problems in public issues, pull requests or discussions.

Report them privately in one of these ways:

- **GitHub:** open the repository's **Security** tab and choose **Report a vulnerability**.
- **Email:** [support@duka.tr](mailto:support@duka.tr). English or Turkish is fine.

Please include:

- the repository, app version or page address,
- what the problem is and what an attacker could do with it,
- steps to reproduce it, or a proof of concept.

You will get a reply by email or in the private report. Once a fix is released, the problem is described in the
release notes. You will be credited there unless you ask not to be.

## Supported versions

Only the latest release of each app and the current live website get security fixes. Please check that the problem
still exists in the latest version before reporting it.

## Scope

The duka.tr apps process your data on your devices. Where a feature needs a server, such as KeyWay shared vaults
with KeyWay Server, the contents are end-to-end encrypted and the product's privacy policy lists what the server
keeps. Reports are especially welcome about:

- data leaving the device or browser when it should not,
- a server being able to read or change data it should only carry, or anything it stores beyond what the privacy
  policy lists,
- bypassing the Content Security Policy of the web tools,
- problems in the update check or in downloaded files (for example, missing integrity checks).

Problems in third-party services, such as GitHub or Google ML Kit, should be reported to those services.
