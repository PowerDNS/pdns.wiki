**wiki page with dnsdist examples**

## Filter DNS queries based on DoH endpoint

In the below example, we support two **DoH** local Endpoints and we want to send their traffic to two different PowerDNS instances. Using [HTTPPathRegexRule](https://dnsdist.org/rules-actions.html?highlight=httppathregexrule#HTTPPathRegexRule) we can match them we a specific pool.

> New in version 1.4.0

```lua

-- DNS over HTTPS
addDOHLocal("127.0.0.1:8053", nil, nil, "/dns-query", { reusePort=true })
addDOHLocal("127.0.0.1:8054", nil, nil, "/ads", { reusePort=true })

-- Filter DNS queries to backend DNS based on endpoint
newServer({address="127.0.0.1:5454", pool="ads"})
addAction(HTTPPathRegexRule("ads"), PoolAction("ads"))

-- fwd queries to:
newServer({address="127.0.0.1:5353"})
```