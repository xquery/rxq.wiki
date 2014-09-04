**Multistatement transactions** - the idiom for dealing with this is to use xdmp:invoke, check out this [thread](https://github.com/xquery/rxq/issues/11)

**Update Queries** - when mutating data, you may need to put in `declare option xdmp:update "true";` into rxq.xqy to ensure ML is identifying update queries properly. Still deciding on how best to manage this generically.
