# flutter_cached_pdfview 


<a href="https://github.com/Solido/awesome-flutter">
   <img alt="Awesome Flutter" src="https://img.shields.io/badge/Awesome-Flutter-blue.svg?longCache=true&style=flat-square" />
</a>

![Pub Version](https://img.shields.io/pub/v/flutter_cached_pdfview?color=1&label=flutter_cached_pdfview)
![GitHub repo size](https://img.shields.io/github/repo-size/AbdOoSaed/flutter_cached_pdfview)
![issues-raw](https://img.shields.io/github/issues-raw/AbdOoSaed/flutter_cached_pdfview)
![license](https://img.shields.io/github/license/AbdOoSaed/flutter_cached_pdfview)
![last-commit](https://img.shields.io/github/last-commit/AbdOoSaed/flutter_cached_pdfview)
![stars](https://img.shields.io/github/stars/AbdOoSaed/flutter_cached_pdfview?style=social)
![Dart CI](https://github.com/AbdOoSaed/flutter_cached_pdfview/workflows/Dart%20CI/badge.svg)

<p align="center">
    <a href="https://pub.dev/packages/flutter_cached_pdfview">
   <img src="https://github.com/user-attachments/assets/77ccded4-5c51-4583-9830-0f1c66e627c4">
    </a>
    <br>A package to show Native PDF View for iOS and Android, support Open from a different resource like Path, Asset or Url and Cache it.

> 📖 **[Read the case study](https://bnsaed.com/case-studies/flutter-cached-pdfview/)** — how this package is built and maintained — and the **[step-by-step usage guide](https://bnsaed.com/articles/flutter-cached-pdfview-guide/)** by the author.

> 🔗 **Need deep links in your Flutter app?** I also build [AdTo](https://adto.app/?utm_source=pub.dev&utm_medium=readme&utm_campaign=flutter_cached_pdfview): links that open the right screen, even after a fresh install. It's free under 10K monthly active users, and it replaces Firebase Dynamic Links, which shuts down on 11 January 2027. Try [flutter_adto](https://pub.dev/packages/flutter_adto).

### Support = [**[ Android ,  IOS  and  _WEB_(soon) ](#video)**];

* Open Pdf From Path(local file)
* Open Pdf From Asset
* Open Pdf From URl and Cache it
* Display horizontally or vertically
* Drag and zoom
* Double tap for zoom
* Support password protected pdf
* Jump to a specific page in the pdf
* Android 16 KB page size support, from `flutter_pdfview` 1.4.3 and newer

---
### Setup

#### Requirements

| | Flutter 3.32 or newer | Older Flutter |
| :-- | :-: | :-: |
| Newest `flutter_pdfview` that fits | 1.4.5 | 1.4.4 |
| Android `minSdk` | 21 | 21 |
| Android `compileSdk` | 36 | 35 |
| iOS | 13 | 11 (12 with Swift Package Manager) |

Dart 2.17 or newer. Your Flutter version and other packages may need more. If your `pubspec.lock` holds an older `flutter_pdfview`, run `flutter pub upgrade flutter_pdfview` to get the newest that fits.

#### iOS
Opt-in to the embedded views preview by adding a boolean property to the app's `Info.plist` file
with the key `io.flutter.embedded_views_preview` and the value `YES`.


Set the iOS version in your ios/Podfile

`platform :ios, '13.0'`

### Import it

Now in your Dart code, you can use:

```
import 'package:flutter_cached_pdfview/flutter_cached_pdfview.dart';
```

## Options

| Name                  | Android | iOS |      Default      |
|:----------------------| :-----: | :-: |:-----------------:|
| defaultPage           |   ✅    | ✅  |        `0`        |
| onViewCreated         |   ✅    | ✅  |      `null`       |
| onRender              |   ✅    | ✅  |      `null`       |
| onPageChanged         |   ✅    | ✅  |      `null`       |
| onError               |   ✅    | ✅  |      `null`       |
| onPageError           |   ✅    | ❌  |      `null`       |
| onLinkHandler         |   ✅    | ✅  |      `null`       |
| gestureRecognizers    |   ✅    | ✅  |      `null`       |
| filePath              |   ✅    | ✅  |                   |
| fitPolicy             |   ✅    | ✅ (`flutter_pdfview` 1.4.5) | `FitPolicy.WIDTH` |
| enableSwipe           |   ✅    | ✅  |      `true`       |
| swipeHorizontal       |   ✅    | ✅  |      `false`      |
| password              |   ✅    | ✅  |      `null`       |
| nightMode             |   ✅    | ❌  |      `false`      |
| autoSpacing           |   ✅    | ✅  |      `true`       |
| pageFling             |   ✅    | ✅  |      `true`       |
| pageSnap              |   ✅    | ❌  |      `true`       |
| preventLinkNavigation |   ✅    | ✅  |      `false`      |
| backgroundColor       |   ✅    | ✅  |      `null`       |

## Controller Options

| Name           |     Description      | Parameters |     Return     |
| :------------- | :------------------: | :--------: | :------------: |
| getPageCount   | Get total page count |     -      | `Future<int?>` |
| getCurrentPage |   Get current page   |     -      | `Future<int?>` |
| setPage        |    Go to/Set page    | `int page` | `Future<bool?>` |

## [Example](https://github.com/AbdOoSaed/flutter_cached_pdfview/tree/master/example)
#### from Asset
```dart
       PDF(
        enableSwipe: true,
        swipeHorizontal: true,
        autoSpacing: false,
        pageFling: false,
        backgroundColor: Colors.grey,
        onError: (error) {
          print(error.toString());
        },
        onPageError: (page, error) {
          print('$page: ${error.toString()}');
        },
        onPageChanged: (int? page, int? total) {
          print('page change: $page/$total');
        },
      ).fromAsset('assets/pdf/file-example.pdf'),

```
#### cached From Url
```dart
      PDF(
        swipeHorizontal: true,
      ).cachedFromUrl('https://ontheline.trincoll.edu/images/bookdown/sample-local-pdf.pdf'),

```
#### with placeholder until pdfFile download and errorWidget if there are problem
```dart
      PDF().cachedFromUrl(
             'https://ontheline.trincoll.edu/images/bookdown/sample-local-pdf.pdf',
             placeholder: (progress) => Center(child: Text('$progress %')),
             errorWidget: (error) => Center(child: Text(error.toString())),
           )
```

# For production usage

If you use proguard, you should include this line [ready-made in the [Example](https://github.com/AbdOoSaed/flutter_cached_pdfview/tree/master/example)].

```
-keep class com.shockwave.**
```

# Dependencies

### Flutter

[flutter_pdfview](https://pub.dev/packages/flutter_pdfview)

[flutter_cache_manager](https://pub.dev/packages/flutter_cache_manager)

### Android (API 21 or newer)

[AndroidPdfViewer](https://github.com/barteksc/AndroidPdfViewer)

### iOS (see [Requirements](#requirements))

[PDFKit](https://developer.apple.com/documentation/pdfkit)



<form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_top">
  <input type="hidden" name="cmd" value="_s-xclick" />
  <input type="hidden" name="hosted_button_id" value="YDEYAAGBXDDK6" />
  <input type="image" src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif" border="0" name="submit" title="PayPal - The safer, easier way to pay online!" alt="Donate with PayPal button" />
  <img alt="" border="0" src="https://www.paypal.com/en_MN/i/scr/pixel.gif" width="1" height="1" />
</form>

# Video
![IOS](https://user-images.githubusercontent.com/33700292/84393190-913c2380-abfb-11ea-9e4e-1f1bd1fe2305.gif)

 <img height=800 src="https://user-images.githubusercontent.com/33700292/84597606-ec4b6180-ae19-11ea-9013-b3b5a977a87a.gif">

 ![WEB](https://user-images.githubusercontent.com/33700292/86278983-8ca2d380-bbd9-11ea-8861-7780fe9eee03.gif)



### Developer

- [Abdelrahman Saed](https://github.com/binSaed)
