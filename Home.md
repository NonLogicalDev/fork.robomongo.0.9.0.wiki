I needed to interface with MongoDB Version 2.4. And latest Robomongo release only targets 3.0+.

So I found the latest release that claimed it supported Mongo Version 2.4:

- [https://github.com/Studio3T/robomongo/releases/tag/v0.9.0?ts=4](https://github.com/Studio3T/robomongo/releases/tag/v0.9.0?ts=4)

One thing you may note is that they kindly only provided the source. No builds... That sucks but not to be discouraged I decided to try to build it myself.

I quickly googled myself over to this resource:

- [https://github.com/Studio3T/robomongo/wiki/Build-Robomongo-(0.8.x---0.9.0-RC9)?ts=4](https://github.com/Studio3T/robomongo/wiki/Build-Robomongo-(0.8.x---0.9.0-RC9)?ts=4)

This was a very decent starting point:

I had to fetch SconS for this:

```bash
brew install scons
```

More importantly I had to somehow build `RoboMongo Shell`

- [https://github.com/Studio3T/robomongo/blob/master/docs/BuildingMongoDB.md?ts=4](https://github.com/Studio3T/robomongo/blob/master/docs/BuildingMongoDB.md?ts=4)

This was difficult but not too much. I hit two issues:

First the project uses SCons but it is using python2, so I had to adjust scons binary to use python2:

```bash
vim $(which scons)
# Change SHEBANG to:
----
#! /usr/bin/env python2
----
# from something like:
---
#! /usr/local/opt/python@3.8/bin/python3
---
```

Secondly I had to fetch a rather old OpenSSL 1.0.1, which I was able to do thanks to amazing people over here:

- [https://stackoverflow.com/questions/59337838/openssl-1-0-2m-on-macos](https://stackoverflow.com/questions/59337838/openssl-1-0-2m-on-macos)

```bash
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/8b9d6d688f483a0f33fcfc93d433de501b9c3513/Formula/openssl.rb

# Extra stupid stuff to get Mongo Shell and RoboMongo to compile:
cd /usr/local/Cellar/openssl/1.0.2t
cp lib/*.dylib .
```

After painfully learning that I needed to copy over the `openssl`'s dylib's to the root of the directory and set `ROBOMONGO_CMAKE_PREFIX_PATH` for MongoShell to build correctly, I proceeded with the following:

```bash
# in paralect/robomongo-shell.git dir
export ROBOMONGO_CMAKE_PREFIX_PATH=/usr/local/Cellar/openssl/1.0.2t
bin/build
```

After this was built, I was finally able to get to building RoboMongo.

This was by far the worst part, to get everything working I had to do quite a bit of extra work.

Here is the deal in summary:

- (Maybe) You need an earlier version of QT than 5.9
    - [https://download.qt.io/archive/qt/](https://download.qt.io/archive/qt/)
- (Definitely) You need to apply this fix: qscintilla (the source code editor in RoboMongo).

    Difficult as hell to find the fix, but fairly easy to apply.

    - Trace:
        - [https://github.com/Studio3T/robomongo/issues/1220?ts=4](https://github.com/Studio3T/robomongo/issues/1220?ts=4)
        - [https://github.com/openscad/openscad/issues/1838?ts=4](https://github.com/openscad/openscad/issues/1838?ts=4)
        - [https://github.com/openscad/openscad/pull/1847?ts=4](https://github.com/openscad/openscad/pull/1847?ts=4)
    - Fix:
        - [https://github.com/openscad/openscad/commit/3774689a7ad9141a7d5c8bddff5233ff676a78e0?ts=4](https://github.com/openscad/openscad/commit/3774689a7ad9141a7d5c8bddff5233ff676a78e0?ts=4)

After I put everything together, the resulting steps ended up looking like this:

```bash
export ROBOMONGO_CMAKE_PREFIX_PATH="
/usr/local/Cellar/openssl/1.0.2t;
/Users/$USER/Qt5.9.0/5.9/clang_64/lib/cmake;
/Users/$USER/Desktop/robomongo-shell
"
bin/configure
bin/build
bin/install
```

And TA-DA you have a working version of Robomongo 0.9! 🤞 