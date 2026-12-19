# Business::ISBN::Data

The data pack for Business::ISBN: the ISBN registration groups and
publisher ranges from the International ISBN Agency. Business::ISBN loads
it; people rarely use it directly.

This file is in the repo but not in the distribution.

## Layout

* `lib/Business/ISBN/Data.pm` is the whole module. It has `$VERSION`, the
  parser, and a copy of the data between `# BEGIN REPLACE` and
  `# END REPLACE`.
* `lib/Business/ISBN/RangeMessage.xml` is the agency's file. It is
  installed next to `Data.pm`.
* `examples/make_default_data.pl` rewrites `Data.pm` in place from the
  XML: the data and `$VERSION`. Don't edit that part by hand.
* `util/` has maintainer programs. It isn't distributed.
* `t/` has the tests. `t/test_manifest` (Test::Manifest) sets which ones
  run, so add new test files there and to `MANIFEST`.

## Data updates

* `.github/workflows/update_range_message.yml` fetches the XML every
  night. If it changed, the workflow runs the generator and the tests,
  then merges a pull request to master.
* `util/release-data-update` releases that. It needs a clean tree on the
  default branch, and it stops if the pull brings in nothing new.

## Versions

`$VERSION` is `YYYYMMDD.NNN`, where the date is the one in the included
XML, not the release day. For a code change with the same data, increase
`NNN`. The generator dies if the XML is older than `$VERSION`.

## Perl and tests

* The module supports perl 5.8. The generator and `util/` need newer ones.
* Run `perl Makefile.PL`, `make`, and `make test`. `prove -l` fails
  because some tests look for files in `blib`.
* `t/default_data.t` skips if Business::ISBN 3.006 isn't installed.

## Behavior to preserve

* The data go in `%Business::ISBN::country_data`, and `isbn_data_source`
  is in the `Business::ISBN` package. "Country" is historical.
* The order for data is `ISBN_RANGE_MESSAGE`, the XML next to `Data.pm`,
  `RangeMessage.xml` in the current directory, then the data in the code.
  The last two are there for app bundlers such as PAR.
* Loading the module must not create `$ENV{ISBN_RANGE_MESSAGE}` (#236).
* Business::ISBN depends on this module, so it can't be a prerequisite.
