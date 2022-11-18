## Query Response Time
```
rate(pingo_time[5m])
```
![pingo_time](https://user-images.githubusercontent.com/32937887/202797746-db7c6158-7ff6-4bd5-824d-04ed5400ea32.png)

## Query Success
```
(rate(pingo_reply[5m]) + rate(pingo_lost[5m])) / rate(pingo_reply[5m])
```