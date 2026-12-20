lockfile
=========
Handle locking via pid files.

Stale lockfiles (those with a dead or invalid PID) are removed automatically.
Concurrent attempts to take over a stale lock are not safe: the file can be
replaced between the identity check and removal, allowing a live lock to be
deleted and multiple processes to believe they hold it. Avoid concurrent stale
lock recovery when mutual exclusion is required.

[![Test](https://github.com/nightlyone/lockfile/actions/workflows/test.yml/badge.svg)](https://github.com/nightlyone/lockfile/actions/workflows/test.yml)

install
-------
Install [Go 1][5], either [from source][6] or [with a prepackaged binary][7].
The two most recent Go releases are supported.

Then run

	go get github.com/nightlyone/lockfile

[5]: http://golang.org
[6]: http://golang.org/doc/install/source
[7]: http://golang.org/doc/install

LICENSE
-------
MIT

documentation
-------------
[package documentation at godoc.org](http://godoc.org/github.com/nightlyone/lockfile)

install
-------------------
	go get github.com/nightlyone/lockfile


contributing
============

Contributions are welcome. Please open an issue or send me a pull request for a dedicated branch.
Make sure the git commit hooks show it works.

git commit hooks
-----------------------
enable commit hooks via

        cd .git ; rm -rf hooks; ln -s ../git-hooks hooks ; cd ..

