# Contribution guidelines

Open a pull request with one library per commit. Before you start, search the list to make sure the library is not already there.

## What belongs here

* The library is useful to Java developers and works on a supported Java version.
* It has documentation in English and a public release.
* Commercial products are welcome. Say clearly that they are commercial.

## Entry format

Add one table row to the category that matches the feature the library provides:

```markdown
| [Name](https://github.com/owner/repo) | 🟢 Open source | MIT | 4/5 | What it does, in one short sentence. |
```

* **Type**: one of `🟢 Open source`, `🔵 Open core`, `🟡 Conditional`, `🔴 Commercial` or `⚪ Free, not OSS`. The [README](README.md#license-types) defines each one.
* **License**: the SPDX identifier of the latest stable version, such as `MIT` or `Apache-2.0`. Read the license file in the package or repository, because a badge can be out of date.
* **Maturity**: calculate it with the [scoring table](README.md#maturity-score), and put the numbers you used in the pull request. Add `\*` if the score is an estimate.
* **Description**: say what the library does, without marketing language. Put costs and conditions in bold at the end.

Rows are sorted by maturity from high to low, then by name.

## License changes

If a library changes its license, update its row and add it to [Recent license changes](README.md#recent-license-changes). Include the last version under the old license and a link to the source in the pull request.
