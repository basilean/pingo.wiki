## Query Response Time
```
rate(pingo_time[5m])
```

## Query Success
```
(rate(pingo_reply[5m]) + rate(pingo_lost[5m])) / rate(pingo_reply[5m])
```