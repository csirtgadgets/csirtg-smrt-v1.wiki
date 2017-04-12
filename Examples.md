# Getting Started
Getting started with YAML is simple, with a basic set of fields it's easy to tell csirtg-smrt how to normalize your data.

```yaml
parser: csv
#token: < token here -> get one at https://csirtg.io >
defaults:
  provider: csirtg.io
  altid_tlp: white
  altid: https://csirtg.io/search?q={indicator}
  tlp: white
  confidence: 9
  values:
    - null
    - indicator
    - itype
    - portlist
    - null
    - null
    - protocol
    - application
    - null
    - null
    - lasttime
    - description
    - null

feeds:
  # A feed of IP addresses block by a firewall (e.g. port scanners)
  port-scanners:
    remote: https://csirtg.io/api/users/csirtgadgets/feeds/port-scanners.csv
    defaults:
      tags:
        - scanner
```

* [csirtg.io](csirtg_io)
* [dataplane.org](dataplane_org)
* [more!](https://github.com/csirtgadgets/bearded-avenger/tree/master/rules/default)