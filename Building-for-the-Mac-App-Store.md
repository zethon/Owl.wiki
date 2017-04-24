## Background

For version 0.7.6, Owl was updated to use Qt 5.6.2. This document explains the build process we had to implement in order to have a successful build for the Mac App Store.

## `QtWebEngine` and `QtWebEngineProcess`

`QtWebEngineProcess.app` is a helper app included in `QtWebEngineCore.framework` and is required for rendering of pages that use `QtWebEngine`. This poses a challenge when code signing the application for sandboxing, since `QtWebEngineProcess.app` is an external process.

## Qt 5.8

Originally we wanted to use Qt 5.8 for Owl's 0.7.6 release, however `QtWebEngineProcess.app` failed to load when we would run Owl in sandbox mode. This meant that any control in Owl that uses `QWebEngine` would not work. The Post Pane in Owl is an HTML generated page displayed in a `QWebEngineView`, which meant that posts would not display at all when Owl was running sandboxed.

## Qt 5.6.2

We were finally able to get `QtWebEngineProcess.app` to run correctly when we downgraded to Qt 5.6.2. However there were still some hurdles we had to jump in order to get this to work.

### Build Process

1. Run `macdeployqt` using the following command line:

> macdeployqt Owl.app -appstore-compliant -qmldir=<path to QML source>