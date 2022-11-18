## Secret
Remember that a secret value has to be saved as base64. For CA, it means twice.
```yaml
kind: Secret
apiVersion: v1
metadata:
  name: pingo
  namespace: default
data:
  PINGO_API: aHR0cHM6Ly9IT1NUOlBPUlQ=
  PINGO_TOKEN: QV9WRVJZX0xPTkdfVE9LRU4=
  PINGO_CA: QV9WRVJZX0xPTkdfU1RSSU5HX0FMUkVBRFlfQkFTRTY0
type: Opaque
```
For API and TOKEN you can simple (use flag **-n** to avoid newline):
```bash
echo -n "https://HOST:PORT" | base64 -w0
```
It will give you something ready to copy and paste like:
```text
aHR0cHM6Ly9IT1NUOlBPUlQK
```

For CA, you need to run openssl command to get it from Kubernetes API endpoint, tweak output with sed and encode base64 twice, after that, output string will be ready to copy and paste. Use **HOST:PORT** format without "http://".
```bash
echo "" | openssl s_client -connect HOST:PORT -prexit 2>/dev/null | sed -n -e '/BEGIN\ CERTIFICATE/,/END\ CERTIFICATE/ p' | base64 -w0 | base64 -w0
```

:warning: Be careful at time of copy, do not include prompt or miss a char.
## Deployment
```
kind: Deployment
apiVersion: apps/v1
metadata:
  name: pingo
  namespace: default
  labels:
    app: pingo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pingo
  template:
    metadata:
      labels:
        app: pingo
    spec:
      volumes:
        - name: pingo
          secret:
            secretName: pingo
      containers:
        - name: pingo
          image: ghcr.io/basilean/pingo:latest
          ports:
            - name: web
              containerPort: 8080
              protocol: TCP
          envFrom:
            - secretRef:
                name: pingo
          resources:
            limits:
              cpu: 200m
              memory: 256Mi
            requests:
              cpu: 100m
              memory: 128Mi
```

## PodMonitor
This one for OpenShift.
```
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  labels:
    app: pingo
  name: pingo
  namespace: default
spec:
  namespaceSelector:
    matchNames:
      - default
  podMetricsEndpoints:
    - path: /metrics
      port: web
  selector:
    matchLabels:
      app: pingo
```