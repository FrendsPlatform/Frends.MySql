# Changelog

## [2.1.0] - 2026-12-18
### Important

- This package adds migration file (migration.json) for automatic migration. At the time of writing, this Frends feature is not available and will be added in a future Frends release.
### Changed

- Added migration from `Input.ConnectionString` to `Connection.ConnectionString`.

## [2.0.0] - 2026-11-11 (UNLISTED, use 2.1.0)
> This version has been unlisted from the official NuGet feed and is no longer available for new installations or upgrades.
> Please use 2.1.0 instead. Existing 2.0.0 installations can remain as they are.

### Changed

- Updated the task to .NET 8.
- **[Breaking Change]** Moved `Input.ConnectionString` to the new `Connection` tab.
- **[Breaking Change]** Task now rethrows original exception instead of wrapping it in a new generic exception.

### Added

- Added standardized success and error results.
- Add `Options.ThrowErrorOnFailure` and `Options.ErrorMessageOnFailure` for configurable failure handling.

## [1.1.0] - 2025-02-18
### Changed
- Update packages:
  MySql.Data                         8.0.29  -> 9.2.0
  Newtonsoft.Json                    13.0.1  -> 13.0.3
  RestSharp                          107.3.0 -> 112.1.0
  System.ComponentModel.Annotations  4.7.0   -> 5.0.0
  coverlet.collector                 3.1.0   -> 6.0.4
  Microsoft.NET.Test.Sdk             16.7.0  -> 17.13.0
  MSTest.TestAdapter                 2.1.2   -> 3.8.3  
  MSTest.TestFramework               2.1.2   -> 3.8.3
  nunit                              3.12.0  -> 4.3.2
  NUnit3TestAdapter                  3.17.0  -> 5.0.0

## [1.0.0] - 2022-08-10
### Added
- Initial implementation of Frends.MySQL.ExecuteProcedure.
