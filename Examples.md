# Getting Started
Getting started with YAML is simple, with a basic set of fields it's easy to tell csirtg-smrt how to normalize your data.

```yaml
defaults:
  tags: phishing
  protocol: tcp
  provider: openphish.com
  tlp: green
  reference_tlp: white
  confidence: 9
  values: indicator

feeds:
  urls:
    itype: url
    pattern: ^(.+)$
    remote: https://openphish.com/feed.txt
```

* [csirtg.io](csirtg_io)
* [dataplane.org](dataplane_org)
* [more!](https://github.com/csirtgadgets/bearded-avenger/tree/master/rules/default)