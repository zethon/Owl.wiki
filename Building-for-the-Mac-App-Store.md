### Background

For version 0.7.6, Owl was updated to use Qt 5.8.0, the latest non-beta version of Qt at the time of release.

### `QtWebEngine` and `QtWebEngineProcess`

`QtWebEngineProcess.app` is a helper app included in `QtWebEngineCore.framework` and is required for rendering of pages that use `QtWebEngine`. This poses a challenge when code signing the application for sandboxing, since `QtWebEngineProcess.app` is an external process.