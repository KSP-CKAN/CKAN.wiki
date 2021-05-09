## AUR

CKAN is available in the AUR: https://aur.archlinux.org/packages/ckan/.

## Manual Install

### Dependencies

mono: https://www.archlinux.org/packages/extra/x86_64/mono/

### Run CKAN

Download the `ckan.exe` file from our release page, and run CKAN with
```sh
mono ckan.exe
```

## Manual build from source

As of August 2019, additionally to mono you also need MSBuild: https://aur.archlinux.org/packages/msbuild-stable/.

It is needed to work around a [bug in NuGet](https://github.com/KSP-CKAN/CKAN/issues/2842), that keeps it from detecting XBuild, mono-projects own implementation of MSBuild.

It is fixed in NuGet 5.3.0, which is not released yet. You can take a look at their [download page](https://www.nuget.org/downloads) to check the current status. If it is already released and we didn't notice yet, we would be very happy if you give a us a quick ping!

## Troubleshooting


### Crash while downloading multiple mods at once

Accompanied by `Mono.Unix.UnixIOException: Resource temporarily unavailable` (visible when running ckan in terminal).

This is due to safe limits of open file desriptors (default 1024) per user being too low for ckan to download concurently.
Can be temporary fixed by:
```
ulimit -s 32768
ulimit -n 10240
```
And then running ckan in the same terminal session.

You can also permanently change the limits according to https://wiki.archlinux.org/index.php/Limits.conf


