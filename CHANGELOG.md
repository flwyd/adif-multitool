# Changelog

All notable changes to ADIF Multitool will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

ADIF Multitool is still in the “v0” phase, and some user-facing functionality
may change, though so far the interface has been stable.  Users calling `adifmt`
from scripts are encouraged to use the GNU/POSIX two-dash `--option` style
rather than the Go one-dash `-option` style, since support for the latter could
be dropped.  During v0 there is no commitment to API stability of the `adif`,
`adif/spec`, or `cmd` Go packages.  If you use this as a library in your own Go
program I would appreciate hearing about it so the API can be evolved with your
input.

## Unreleased

### Changed

* Don’t show `{[] 0 0}` in errors about empty input.
* If `infer` can’t parse a latitude or longitude, print an error message.


## [0.1.23] - 2026-10-12

Updated to [ADIF 3.1.8 specification](https://adif.org.uk/318/ADIF_318.htm)

### Added

* `save` can split a large file over multiple smaller shards, which may make
  upload easier to a service with a size limit.  For example, when saving input
  with 955 records `adifmt save --shard-max-records 100 mylog.adi` will create
  `mylog+1-of-10.adi` through `mylog+10-of-10.adi` while
  `adifmt save --shard-file-count 5 mylog.adi` will create `mylog+1-of-5.adi`
  through `mylog+5-of-5.adi`.  The exact number of records in each shard is not
  specified and may change, but shards are presently roughly equal sizes.
* `infer` accepts a `--sig-only` option which will only infer a specific program
  (IOTA, POTA, SOTA, WWFF) for `SIG`/`MY_SIG` and `SIG_INFO`/`MY_SIG_INFO`.
  This option also ensures those fields get inferred even if there are multiple
  program references in a record, e.g. a contact on the summit in a park on an
  island that is also a WWFF natural area.
* `fix` changes full state names to abbreviations, e.g. `Québec` to `QC`.
  Capitalization and accents don’t need to match: `QUÉBEC` and `quebec` also
  work.  Input values need to match the full name in the ADIF enumeration:
  The Mexican state of `Veracruz` doesn’t match because the full name is
  `Veracruz de Ignacio de la Llave`.

### Changed

* `save` with a template filename will replace spaces and unprintable characters
  in a field with `_` and all other non-letters, non-digits with `-` rather than
  just disallowing certain punctuation.  Special characters in the filename
  template (i.e. not from a field) are still allowed, e.g.
  `adifmt save {call}@{freq}:in {country}.adi` may create
  `W1AW-KP4@14-321:in PUERTO_RICO.adi` but won’t create
  `W1AW/KP4@14.321:in PUERTO RICO.adi`.  This makes filenames safer with
  untrusted logfile input, though it still allows Unicode characters if present
  in the input, which may cause an error on some file systems.

### Fixed

* Handle BOM ([byte order mark](https://en.wikipedia.org/wiki/Byte_order_mark))
  when reading input files and detecting input format.  Also support reading
  UTF-16 encoded files with a BOM.  `adifmt` output is still always UTF-8
  without a BOM.
* Properly detect an ADI file with a header but no header fields, e.g. ` <EOH>`.
* `infer`: Fix spelling of “inferred” in record comments.


## [0.1.22] - 2026-03-24

Updated to [ADIF 3.1.7 specification](https://adif.org.uk/317/ADIF_317_Resources.htm).

### Added

* `--cabrillo-round-freq` flag rounds HF frequency down to a whole kilohertz
  value.  The ncjweb.com Cabrillo parser does not accept fractional kHz values
  like `14012.34`.

### Fixed

* Cabrillo: Include the field name when an expected field has an error.


## [0.1.21] - 2025-09-17

Updated to [ADIF 3.1.6 specification](https://adif.org.uk/316/ADIF_316_Resources.htm).

Any code depending on `spec.Region*` constants will need to append DXCC entity
codes since there are three `KO Kosovo` regions with different DXCC entities
and date ranges.


## [0.1.20] - 2025-02-15

### Added

* `count` command prints the number of records of each combination of a set of
  fields.  For example, `adifmt count --fields BAND,MODE` prints the number of
  contacts made for each band plus mode combination.  If a field is blank or not
  set on a particular record it contributes an empty string to the combination.
  `adifmt count` without the `--fields` option prints the total number of
  records in the file.  CSV or TSV output makes `count` output easy to pass to
  another program like a spreadsheet for further analysis.
* `CONT` (continent) works with `adifmt infer` and `adifmt validate` based on
  the `DXCC` or `COUNTRY` field.
* `validate --required-fields` supports conditionals (`--if`, `--if-not`,
  `--or-if`, `--or-if-not`) to determine which records must have certain fields
  set.  All records are checked for data type validity, e.g. number formatting.
* `validate` will produce an error if latitude is given as east/west or if
  longitude is given as north/south.  It is also an error for latitude to be
  greater than 90°, not just greater than 180°.
* `validate` will warn if `LAT` or `LON` is set but the other one isn’t;
  likewise for `MY_LAT`/`MY_LON`.  It’s possible to know latitude without also
  knowing longitude, but modern technology usually gives both together, so you
  probably had a copy-paste error.
* `validate` handles the `CNTY_ALT`/`MY_CNTY_ALT` field, currently only used for
  New Zealand regions.  Currently doesn’t require that each enumeration name
  only appears once.
* `--adi-allow-unknown-tags` allows angle brackets in comments `<Like-This>`
  if they don’t look like valid ADI tags or QSO data specifiers like `<EOR>` or
  `<NAME:42>`.  This is not intended to be valid in the ADIF specification but
  [Logbook of The World includes a `<APP_LoTW_EOF>` field](https://groups.io/g/adifdev/topic/angle_brackets_outside_of/111067202)
  which this option will turn into a file comment like `[APP_LoTW_EOF]`.

[CQ Zones](https://mapability.com/ei8ic/maps/cqzone.php) and
[ITU Zones](https://mapability.com/ei8ic/maps/ituzone.php):

* `infer` will set the relevant zone field if the `DXCC` or `COUNTRY` field is
  set and the entity is in a single zone.  It will also infer the zone if the
  `STATE` field is set and the state is only in one zone and the ADIF primary
  administrative division enumeration indicates the zone of the subdivision.
  For example, `COUNTRY=India` will set `CQZ=22 ITUZ=41` because India does not
  overlap CQ or ITU zone boundaries.  `COUNTRY=Kazakhstan` will set `CQZ=17` but
  not set `ITUZ` at all, since Kazakhstan straddles the ITU Zone 29/30 boundary
  and ADIF does not define any subdivisions for the country.  `DXCC=291` (USA)
  would infer nothing because it’s in both multiple CQ Zones and multiple ITU
  Zones.  `DXCC=291 STATE=CA` would infer `CQZ=3 ITUZ=6` since California is in
  just one zone of each type, but `DXCC=291 STATE=MT` would just infer `CQZ=4`
  since Montana is in two ITU Zones.
* `validate` will consider a record valid if the CQ and ITU Zones (if present)
  are consistent with the DXCC and primary subdivision.  No additional location
  checks, e.g. comparing gridsquare to zone boundaries, is done.
* `MY_CQ_ZONE` and `MY_ITU_ZONE` work as well.
* CQ and ITU Zones also work for DXCC entities which have been removed from the
  active list, e.g. Zanzibar.
* Some multi-zone countries are missing zone data in the primary administrative
  subdivision enumeration.
  [An ADIF proposal](https://groups.io/g/adifdev/topic/cq_zone_in_subdivision_and/110819473)
  to expand and correct this data has been proposed, but it may be some time
  before the next ADIF version.  ADIF Multitool may add its own subdivision
  associations before then.
* There is some variance between amateur radio organizations on exactly where
  ITU boundaries lie.  This program uses the
  [CQWW WAZ list](https://cqww.com/cq_waz_list.htm) for CQ-zone-to-entity
  associations, the
  [AARL DXCC list](https://www.arrl.org/files/file/DXCC/2022_Current_Deleted.txt)
  for ITU-to-entity associations, and [zone-check.eu](https://zone-check.eu/) to
  determine which ITU Zones a subdivision crosses.  See also the mapability
  links above for some explanation of data challenges.  Maritime boundaries
  between zones are not well defined and this program does not attempt to
  map geographic points to zones (or to geopolitical entities).

### Changed

* `fix` now trims leading and trailing spaces (and other whitespace) from
  fields.
* Started a [changelog](CHANGELOG.md) file so it’s easier to learn what’s new in
  a release.
* `help` documentation tweaks for clarity and consistency.

### Fixed

* Consistently trim leading and trailing space from ADI and ADX comments.  If a
  comment is nothing but space, don’t preserve it in the output.
  **Note:** record comments and file comments are preserved from input through
  output, but header comments, such as the text at the top of an ADI file, are
  ignored.  This could change in the future, but I don’t want to preserve all
  the “Generated” lines created as part of a pipeline.
  [See discussion](https://github.com/flwyd/adif-multitool/discussions/13).
* Franz Josef Land DXCC entity is part of Russia, Arkhangelsk Oblast.

### Removed

Deprecated flags have been removed and will now show a generic option parsing
error rather than a specific error: `--cabrillo-my-exchange-field`,
`--cabrillo-their-exchange-field`, and `--cabrillo-their-exchange-field-alt`.


## [0.1.19] - 2025-02-15

No release with this number is available due to a GitHub workflow error.


## [0.1.18] - 2025-01-03

### Added

Upgrade data specification to [ADIF 3.1.5](https://adif.org/adif).

### Security

Upgrade golang.org/x/crypto package.


## [0.1.17] - 2024-09-26

### Added

`--field-order` option to control the order of fields in the output.  Any fields
not in the list will still be included in the output.

Add some practical command examples to the README.

## [0.1.16] - 2024-09-18

### Added

* Cabrillo: flexible ADIF field mapping to Cabrillo exchange.  The WWROF
  Cabrillo documentation gives an _example_ exchange format (RST and SRX/STX),
  not the only valid exchange format.  See [README](README.md) or
  `adifmt help cabrillo` for examples of `--cabrillo-their-exchange` and
  `--cabrillo-my-exchange` options.
* CSV and TSV: `--csv-omit-header` and `--tsv-omit-header` to only print
  records, no header row.  This makes it easy to process the output with other
  POSIX utilities like `sort | uniq` without needing to pipe through `tail +2`
  first.
* Filenames can now come before or after `--` options, e.g.
  `adifmt command file1.adi --option1=foo --option2=bar file2.adi`.  Previously
  filenames needed to be after all `--` options, which made it challenging to
  replace a filename from the end of the first step of a long pipeline.

### Fixed

* Fix crash in `sort` when sorting fields with a list of strings.
* Cabrillo: treat multiple phone modes (e.g. SSB, AM, and FM) as SSB and treat
  RTTY plus other digital modes as DIGI, rather than MIXED.
* Cabrillo: support tab field delimiter, don’t leave dangling spaces, and other
  minor fixes.
* ADX: output a newline at the end of the file.
* Fix user-defined field format in `help` output.

## [0.1.15] - 2024-08-18

### Added

`validate`: warn if a date or time is in the future.

### Fixed

Support whitespace delimiters in `flatten`, e.g.
`adifmt flatten --fields SRX_STRING --delimiter 'SRX_STRING= '` to turn a QSO
party county-line record with exchange `ABC DEF` into two QSOs.  Delimiters may
also be quoted, e.g. `--delimiter 'foo="\t"'`.

Internal improvements to make command-line options easier to test.


## [0.1.14] - 2024-08-12

### Added

`adifmt infer --fields USACA_COUNTIES,MY_USACA_COUNTIES` from the `CNTY` and
`MY_CNTY` in the US.  Also infers `CNTY` from USACA if there’s only one in the
list.


## [0.1.13] - 2024-07-05

### Added

* `flatten` command to convert multi-value fields into multiple records.  This
  is particularly useful along with `adifmt infer` for turning multi-park
  contacts (`POTA_REF=US-4572,US-4576`) into multiple QSOs
  (`SIG=POTA SIG_INFO=US-4572` and `SIG=POTA SIG_INFO=US-4576`), as expected by
  POTA uploads.
* Cabrillo: `--their-exchange-field-alt` option so contest exchange can come
  from two fields.  This is useful for example in a QSO party where `SRX_STRING`
  was only filled out for in-state county contacts and out-of-state values were
  recorded in the `STATE` field.

### Changed

* Make `help` output less overhelming; only show format-specific options when
  asked explicitly like `adifmt help csv`.
* Associate more DXCC entities with their parent ISO 3166-1 codes.  `adifmt fix`
  can now, in most cases, pick the right DXCC entity if `STATE` is set to a
  known primary subdivision code and `COUNTRY` is set to an ISO code, e.g.
  `COUNTRY=USA STATE=AK` sets `COUNTRY=ALASKA DXCC=6`.
* Improve validation of primary subdivision validation.  If ADIF does not define
  subdivisions for a country, `validate` logs a warning if there’s a value in
  the `STATE` field.  If the country has subdivisions defined and the `STATE`
  doesn’t match, it reports an error.
* Release process improvements.

### Fixed

* Cabrillo: preserve frequency precision when converting between MHz and kHz.

### Security

Upgrade golang.org/x/crypto package.


## [0.1.12-rc1] - 2024-02-03

### Changed

Release process improvements.  `adifmt version` shows git revision.


## [0.1.11] - 2024-01-30

### Added

* `adifmt validate --required-fields` option to ensure an expected set of fields
  are set on each record.
* `adifmt edit --rename old=new` to change a field’s name.  Doesn’t permit
  overwriting existing data, but cyclical names like
  `--rename name=my_name --rename my_name=name` are supported.


## [0.1.10] - 2024-01-28

### Fixed

Fix build error on Go 1.18.


## [0.1.9] - 2024-01-27

### Added

Automated GitHub releases.  Thanks @pcunning!

Support for [Cabrillo 3.0](https://wwrof.org/cabrillo/) contest log format.
Converts Cabrillo to and from ADIF.  Cabrillo header fields can be set with
command-line options or `APP_CABRILLO_` app-specific fields in the ADIF header.
Headers converted from Cabrillo are preserved in ADIF.  Some header fields are
inferred if all QSOs are equal or fit a category.  Make sure to check the values
in a text editor before submitting your log, though.


## [0.1.8] - 2023-05-15

### Fixed

Fix build error on Go versions before 1.20.


## [0.1.7] - 2023-05-15

### Added

Conditions, comparisons, and the `find` and `sort` commands.  `find` filters a
log to only records matching a condition.  `sort` orders a log by the specified
`--fields` list.

Commands which take conditionals accept `--if`, `--if-not`, `--or-if`,
`--or-if-not` options to define a boolean condition.  The `--or` options split
groups of AND conditions.  Conditions support string and numeric equality, and
less-than, greater-than, and less-equal/greater-equal comparisons.  Equality can
check several values at once like `--if 'band=40m|20m'`.  “Not equals” is
expressed as `--if-not mode=CW`.  Fields can be compared with other fields using
braces, e.g. `--if 'TIME_ON<={TIME_OFF}'`.


## [0.1.6] - 2023-04-10

### Added

* Use `adif edit --if field=value` to only apply edits to records matching a
  particular condition.
* Use `{FIELD}` as a template in a filename, e.g.
  `adifmt save '{STATION_CALLSIGN}_{QSO_DATE}'`.

### Changed

Use 1-based record indexing in error and warning messages.


## [0.1.5] - 2023-03-12

### Added

Allow “ragged” CSV files with different field counts in each line.

### Fixed

Improved error handling.


## [0.1.4] - 2023-03-12

### Fixed

Ignore case in scoped enum validation.


## [0.1.3] - 2023-03-11

### Fixed

Properly validate scoped enumerations.  The `STATE` field needs to be a primary
administrative subdivision of the `COUNTRY` in the record, not just a valid
abbreviation in _any_ country.


## [0.1.2] - 2023-03-07

### Added

Map [ISO 3166-1 alpha codes](https://en.wikipedia.org/wiki/ISO_3166-1) to DXCC
entity names in `adifmt fix`.  This allows you to write `USA` and `ZA` in the
`COUNTRY` field and transform them to `UNITED STATES OF AMERICA` and `REPUBLIC
OF SOUTH AFRICA` which `adifmt infer` can use for the DXCC number.


## [0.1.1] - 2023-03-04

### Fixed

Adhere to ADIF spec with CRLF line breaks and limit to ASCII if `--adi-ascii-only` option is set.  (Default behavior allows UTF-8 data.)


## [0.1.0] - 2023-02-27

First numbered version.  Supports `cat`, `edit`, `fix`, `infer`, `select`,
`save`, `help`, and `version` commands.  Supports `ADI`, `ADX`, `CSV`, `TSV`,
and `JSON` formats.


[Unreleased]: https://github.com/flwyd/adif-multitool/commits/main/
[0.1.20]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.20
[0.1.19]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.19-rc4
[0.1.18]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.18
[0.1.17]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.17
[0.1.16]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.16
[0.1.15]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.15
[0.1.14]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.14
[0.1.13]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.13
[0.1.12-rc1]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.12-rc1
[0.1.11]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.11
[0.1.10]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.10
[0.1.9]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.9
[0.1.8]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.8
[0.1.7]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.7
[0.1.6]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.6
[0.1.5]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.5
[0.1.4]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.4
[0.1.3]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.3
[0.1.2]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.2
[0.1.1]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.1
[0.1.0]: https://github.com/flwyd/adif-multitool/releases/tag/v0.1.0
