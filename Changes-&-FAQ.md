## Changes

As RXQ has no release version (with log of changes), will list out significant changes here for the time being

**Passthru deprecated** - in previous versions of RXQ, there was a concept of providing a list of assets which would be unprocessed by RXQ and effectively passed through upon request. Instead of a whitelist approach Rob Whitby kindly [rationalised](https://github.com/xquery/rxq/pull/19) this behaviour and [removed](https://github.com/xquery/rxq/pull/19/files) the passthru mechanism.

## FAQ

**Multistatement transactions** - the idiom for dealing with this is to use xdmp:invoke, check out this [thread](https://github.com/xquery/rxq/issues/11)

**Update Queries** - you may find putting you need to put in `declare option xdmp:update "true";` into rxq.xqy to ensure ML is identifying update queries properly

