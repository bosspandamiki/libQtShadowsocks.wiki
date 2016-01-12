The namespace of `libQtShadowsocks` is shortened as `QSS`, which stands for **Q**t**S**hadow**S**ocks.

The easiest and also the most recommended way to utilise this library is to use `Controller` to configure/start/stop shadowsocks services. `Controller` can be used either in `local` or `server` mode.

The sub-project `shadowsocks-libqss` is used as a demonstration to show you how to use `libQtShadowsocks`.

Do bear in mind that all dependencies of `libQtShadowsocks` will be passed into your project, which includes `QtCore`, `QtNetwork`, and `Botan`.