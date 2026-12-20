<!-- Generated from the module when a release is published. Do not edit. -->

All notable changes to this module are documented here, in the format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - 2026-12-20

### ✨ Added

- Add the TaffarelJr.ProcessInvocation module
- Add the Hide-MaskedValue command
- Add the Invoke-TolerantCommandLine command
- Add the Invoke-CommandLine command
- Pin the console to UTF-8 and refuse unsafe arguments
- Add -Environment and -TimeoutSeconds

### 🔄 Changed

- Hide secrets through one helper

### 🐛 Fixed

- Read process output without losing wakeups
- Report what cannot run instead of running something else
- Hide a -Mask value that spans lines in output
- Keep Hide-UrlCredential linear on bracket runs

Documentation and maintenance updates.
