# Integrations
## Working with Syslog
```
$ csirtg-smrt -r csirtg.yml -f port-scanners --client syslog --remote localhost:514
```

## CIFv3
```
$ csirtg-smrt -r csirtg.yml -f port-scanners --client cif --config ~/.cif.yml
```

## ElasticSearch
```
$ csirtg-smrt -r csirtg.yml -f port-scanners --client elasticsearch --remote http://localhost:9200
```

## Bro
```
$ csirtg-bro --tail /var/log/notices.log -d
```