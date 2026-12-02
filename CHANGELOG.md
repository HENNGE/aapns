# Changelog

## 26.12

* Detect silently dropped connections: enable TCP keepalive and `TCP_USER_TIMEOUT`, and send an HTTP/2 PING every hour on each connection.
* Network errors such as `ETIMEDOUT` and `EHOSTUNREACH` now close the connection quietly instead of logging "background read task died".
* Migrate build tooling from poetry to uv.

## 23.7

* Add support for time sensitive notifications.

## 20.8.1

* Fixed notification size check for different push types.

## 20.8

* Added `voip`, `complication`, `fileprovider` and `mdm` push types.

## 20.7

* Fixed development api host
* Fixed cli

## 20.6

* Incompatible change to how clients are created. Please refer to the documentation.
* Incompatible change to the command line interface to allow targeting simulators.
* Added support to send notifications to simulators.

## 20.4

* Significantly more robust
* Better latency, as connections are created ahead of time
* Better concurrency using HTTP/2 streams
* Implemented connection pool
* Rewritten to use `h2` directly
* Removed httpx and structlog dependencies

## 20.2

* Updated httpx.

## 19.11.1

* Fixed click dependency.

## 19.11

* Removed `aapns.connect`
* Removed all import aliases from `aapns`
* Removed custom HTTP/2 client (replaced with [httpx](https://github.com/encode/httpx))
* Added `aapns.api.create_client` to instantiate a connection to APNS.
* Added full, [mypy](http://www.mypy-lang.org) verified, type hints
* Added [black](https://github.com/psf/black) formatting
* Changed build system from setuptools to poetry
