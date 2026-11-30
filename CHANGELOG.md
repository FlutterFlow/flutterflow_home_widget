## 0.4.0

- `flutterflow_native_layout` and `flutterflow_live_activity` are 0.4.0,
  released with this package.
- `flutterflow_live_activity`: a card started while another of the app's
  cards is running is shown. The Lock Screen and the Dynamic Island show the
  card with the highest relevance score, and every card started with the
  default 0, so a later card was ranked behind the earlier one and never
  drew. Start now scores a card with the time it started; update and end
  keep its score.
- `flutterflow_live_activity apply` removes the files it generated for
  activities that are no longer in the spec. It records every file it writes,
  with a SHA-256, in `.flutterflow_live_activity_manifest.json` in the app,
  and on the next run deletes a recorded file the spec no longer generates
  only if its content is unchanged; a changed file is left in place with a
  warning. It also takes the deleted Swift and entitlements files out of the
  Xcode target and deletes folders left empty. Apps applied with 0.3.0 have
  no manifest, so nothing is deleted until the next `apply` has written one.
  `applyLiveActivities` takes an `onRemoved` callback and
  `addLiveActivityTarget` takes `removedFiles` and `keptFiles`.
  `flutterflow_live_activity` depends on `crypto`.
- `homeWidgetAppFromJson` reads the spec with the shared JSON reader of
  `flutterflow_native_layout`, as the Live Activity package does. Errors,
  their paths and the generated files are unchanged.
- `flutterflow_live_activity`: the expanded Dynamic Island surface is 334 x
  110 instead of 371 x 122, what iOS 26.5 shows of a design there. An
  expanded layout taller than 110 (up to 122) passed validation in 0.3.0 and
  now fails as taller than its surface. The width only sizes fill and fit
  images.
- `flutterflow_live_activity`: a Custom card's picture no longer shows as a
  grey box when it is large. iOS draws a placeholder instead of any picture
  that is, on either side, 1.2 times its surface's view in pixels or more,
  and each surface has its own limit. Every picture a card draws (a bundled
  asset or the one the app stores for an Image value) is now shrunk first:
  to its surface's bound (343 x 160 points on the Lock Screen and the
  expanded island, 108 x 52 on each compact side, 48 x 52 on the minimal
  island, at the screen's scale), and, when its node has a fixed size, to
  just what covers that size (a 24-point image needs 72 pixels at 3x).
  `nativeLayoutSwiftBuildingBlocks` takes a `pictures:` bound
  (`SwiftPictureBound`) for views that set none, and a surface's view sets
  its own with the `ffPictureBound` environment value.
- Home screen widgets keep the 900 px longest side as their bound, but an
  image node with a fixed size now has its picture shrunk to just what
  covers that size, as on a card (a 40-point image gets 120 pixels at 3x).
  Images without a fixed size are drawn as before.

## 0.3.0

- A new package in this repository, `flutterflow_live_activity`
  (`packages/flutterflow_live_activity/`), generates iOS Live Activities and
  Android Live Updates from a typed spec, drawing Custom cards with
  `flutterflow_native_layout`. It is versioned with this package.
- The layout model, the SwiftUI and RemoteViews emitters, escaping and the
  shared Swift and Kotlin run time move into a new package,
  `flutterflow_native_layout` (`packages/flutterflow_native_layout/`), which
  this package depends on by path. `layout.dart` and the main library
  re-export it, so existing imports keep working.
- `native_layout.dart` re-exports the parts of the core that code drawing
  native layouts of its own (such as Live Activity cards) uses.
- `HomeWidgetValueType` is a typedef of the core's `LayoutValueType`; `id`,
  `encoder` and `isNumber` come from the `HomeWidgetValueTypeWire` extension.
- A carriage return in a text, a widget name or a description is escaped in
  Kotlin strings (`\r`) and Android XML (`\u000D`) instead of being written
  raw, which broke the Android build. Generated files are otherwise
  unchanged.
- `homeWidgetViewsSwift` is `final` instead of `const`.
- `flutterflow_native_layout` reads and writes the layout JSON
  (`nativeLayoutFromJson`, `nativeLayoutToJson`); this package's JSON uses
  it (`layout_json.dart`), so the format is the same. The forms only a Live Activity card draws
  (`countUp`, an image `value`, `timed` and `stages` bars) are an error in a
  widget's layout instead of being ignored.
- `flutterflow_live_activity` can be used on its own, as this package can:
  - a JSON spec (`liveActivityAppFromJson`, `liveActivityAppToJson`) with
    `specVersion`; fixed templates are presets; reading, writing and reading
    again generates the same files;
  - `validateLiveActivityApp`: the spec's limits (24 values, 4 Image values,
    80 nodes a layout, 2 to 6 stages), value types, surfaces, Android slots,
    taps and card heights, with paths, and warnings that do not stop
    generation;
  - a `flutterflow_live_activity` command with `validate`, `generate` and
    `apply` (`applyLiveActivities` in `io.dart`), which adds the Live
    Activities to a `flutter create` app and changes nothing when run again;
  - a typed API, `package:ff_live_activity/live_activities.dart`: one class
    per activity with typed `start`, `update` and `end` over
    `FFLiveActivity`. `generateLiveActivityFiles` does not include it
    (`liveActivityTypedApiFiles` does), so its output is unchanged;
  - `example/live_activities.json`.
- `flutterflow_live_activity apply` checks `iosBundleId` against the
  Runner's `PRODUCT_BUNDLE_IDENTIFIER` in every build configuration before it
  writes anything, and refuses with both ids when it does not match (the
  extension is `<iosBundleId>.LiveActivity`, and iOS rejects one whose id is
  not prefixed with the app's). A Runner id that is a build setting
  (`$(...)`) is a warning (`applyLiveActivities` takes `onWarning`). The
  example spec's `iosBundleId` is now `com.example.courier`, the id
  `flutter create --org com.example courier` makes.
- `SpecJsonReader`, `NativeLayoutJsonException`, `nativeLayoutFromJson`,
  `nativeLayoutToJson`, `layoutColorToJson` and `layoutHex` are no longer
  exported from `package:flutterflow_native_layout/flutterflow_native_layout.dart`
  (nor through the main libraries of the two packages that re-export it).
  Import `package:flutterflow_native_layout/layout_json.dart` for them.

## 0.2.0

- `FFHomeWidget.update` takes a `schedule`: values that take effect later,
  without the app running (WidgetKit timeline entries on iOS, an alarm on
  Android, exact when the app may set exact alarms).
- `FFHomeWidget.isPinSupported`, `requestPin` (Android 8+) and
  `placedWidgets` (the copies on the home screen, with size and, on Android,
  choice).
- A refresh URL can read the widget's values as `{key}`: each copy fetches
  with its own choice's values and keeps what it fetched for that choice.
  An Android copy fetches as soon as its choice is picked.
- `apply` gives the widget extension the Runner's development team, so it
  signs like the app.
- The test fixture no longer carries a development team.

## 0.1.1

- The repository is now `FlutterFlow/flutterflow_home_widget`, the package's
  name.

## 0.1.0

- First release: the home screen widget generator FlutterFlow's codegen used
  internally, as a package. A JSON form of the spec, validation, and `apply`
  for apps made by `flutter create` are new.
