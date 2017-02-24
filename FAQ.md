**Goals** - RXQ was originally developed (in a weekend), to see if ML6 had enough XQuery 3.0 to provide a rough implementation of RESTXQ. More importantly, I developed it to see how annotations 'play out' in real world development. As time moves on RXQ experimental investigations should be constrained to exp. branches and a release branch representing an optimal subset of RESTXQ specification should be provided. Here is a brief list of aspirational goals for RXQ;

* provide optimal quality subset of the RESTXQ spec
* be fast, small and simple in design


**RXQ Tests** - RXQ ships with tests which are run by Rob Whitby's excellent [XRAY](https://github.com/robwhitby/xray). To setup these tests, you need to create an RXQ http server (with rxq url and error rewriters) with the example-simple application.  

**Multistatement transactions** - the idiom for dealing with this is to use xdmp:invoke, check out this [thread](https://github.com/xquery/rxq/issues/11)

**Update Queries** - when mutating data, you may need to put in `declare option xdmp:update "true";` into rxq.xqy to ensure ML is identifying update queries properly. Still deciding on how best to manage this generically.

**Using with other technologies** - RXQ is not designed to be a full blown framework (like MarkLogic REST Client, Roxy, slush, etc) ... it should be possible to integrate with those other technologies either by deploying RXQ on a different server/port or build out integration where RXQ takes over routing.
