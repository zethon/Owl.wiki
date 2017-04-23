### `QtWebEngine` and `QtWebEngineProcess`

`QtWebEngineProcess.app` is a helper app included in `QtWebEngineCore.framework` and is required for rendering of pages that use `QtWebEngine`. This poses a challenge when code signing the application for sandboxing, since `QtWebEngineProcess.app` is an external process.