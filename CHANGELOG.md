## [0.5.0] - 21/12/2026.

* Android: require `flutter_pdfview` 1.4.3 or newer, the first stable version with 16 KB page size support. If your app already used 1.4.3 or newer, you had that support before
* raise the minimum Dart SDK from 2.12 to 2.17, which `flutter_pdfview` 1.4.3 needs

This is 0.5.0 and not 0.4.5 because an app locked to an older `flutter_pdfview` gets a newer native viewer. This package's own Dart code did not change. Before you upgrade, check that your app meets these:

| | Flutter 3.32 or newer | Older Flutter |
| :-- | :-: | :-: |
| Newest `flutter_pdfview` that fits | 1.4.5 | 1.4.4 |
| Android `minSdk` | 21 | 21 |
| Android `compileSdk` | 36 | 35 |
| iOS | 13 | 11 (12 with Swift Package Manager) |

If your `pubspec.lock` holds an older `flutter_pdfview`, run `flutter pub upgrade flutter_pdfview`.

On Android, `flutter_pdfview` 1.4.5 also changes two things. Links inside a PDF that are not `http` or `https` no longer open by themselves: handle them in `onLinkHandler`. The viewer now uses hybrid composition: check layout and gestures if you put it inside a complex widget tree. See its [changelog](https://pub.dev/packages/flutter_pdfview/versions/1.4.5/changelog).

README:

* add the requirements table, and note that `fitPolicy` works on iOS with `flutter_pdfview` 1.4.5
* fix the names `backgroundColor` and `onLinkHandler`, the controller's return types and the `onPageChanged` example

## [0.4.4] - 11/06/2026.

* update README
* update dependencies

## [0.4.3] - 22/10/2024.

* add background color

## [0.4.2] - 2/6/2023.

* Upgrade dependencies

## [0.4.1] - 1/12/2021.

* Upgrade dependencies

## [0.4.0-nullsafety] - 6/3/2021.

* Upgraded to flutter 2 sound nullsafety

## [0.3.5] - 20/1/2021.

* update dependencies

## [0.3.4] - 10/12/2020.

* update dependencies

## [0.3.3] - 10/12/2020.

* add example folder to pub

## [0.3.2] - 10/12/2020.

* update dependencies

## [0.3.1] - 25/11/2020.

* Fixed setPage return value from int to bool on iOS
* Upgrade Android SDK version to 29

## [0.3.0] - 28/10/2020.

* new in cachedFromUrl now u can get filePath whenDone

## [0.2.9] - 20/10/2020.

* update depends

## [0.2.8] - 16/10/2020.

* update depends

## [0.2.3+4] - 2/10/2020.

* update depends

## [0.2.3+3] - 16/09/2020.

* update depends and delete print methods

## [0.2.3+2] - 14/09/2020.

* update depends

## [0.2.3+1] - 28/08/2020.

* update depends
* add open pdf from url

## [0.2.3] - 12/08/2020.

* fix issue #10 add headers to cachedFromUrl

## [0.2.2] - 09/08/2020.

* remove unneeded code

## [0.2.1] - 09/08/2020.

* fix issue #9
* improve code quality

## [0.2.0] - 03/08/2020.

* add new parameter [onLinkHandler, preventLinkNavigation]

## [0.1.9] - 30/07/2020.

* placeholder for cachedUrl
* errorWidget used if there are problem

## [0.1.8] - 30/07/2020.

* Update Dependency
* add documentation

## [0.1.7] - 2/07/2020.

* Test CI-CD

## [0.1.6] - 1/07/2020.

* Update README.md

## [0.1.5] - 24/06/2020.

* Update Dependency

## [0.1.4] - 17/06/2020.

* Update Dependency

## [0.1.3] - 14/06/2020.

* Improve Example
* Update Dependency
* Update README.md

## [0.1.0+2] - 07/06/2020.

* Update README.md

## [0.1.0+1] - 29/05/2020.

* Update README

## [0.1.0] - 29/05/2020.

* Add example app

## [0.0.1] - 27/05/2020.

* Initial release
