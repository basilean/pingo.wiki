## Secret
Remember that a secret value has to be saved as base64. For CA, it means twice.
```yaml
kind: Secret
apiVersion: v1
metadata:
  name: pingo
  namespace: default
data:
  PINGO_API: aHR0cHM6Ly9IT1NUOlBPUlQK
  PINGO_TOKEN: QV9WRVJZX0xPTkdfVE9LRU4K
  PINGO_CA: QV9WRVJZX0xPTkdfU1RSSU5HX0FMUkVBRFlfQkFTRTY0Cg==
type: Opaque
```
For API and TOKEN you can simple:
```bash
echo "https://HOST:PORT" | base64 -w0
```
It will give you something ready to copy and paste like:
```text
aHR0cHM6Ly9IT1NUOlBPUlQK
```

For CA, you need to run openssl command, tweak output with sed and base64 twice, after that you will get string ready to copy and paste.
```bash
echo "" | openssl s_client -connect KUBERNETES_API:PORT -prexit 2>/dev/null | sed -n -e '/BEGIN\ CERTIFICATE/,/END\ CERTIFICATE/ p' | base64 -w0 | base64 -w0
```
## Create a Deployment
```
```