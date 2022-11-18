This is basic configuration you need at target cluster.

## Service Account
Is the one that PinGo will use to authenticate against the Kubernetes API.

Using name **pingo** and namespace **default**, change them if needed, just remember to do so on the following steps.
```
kind: ServiceAccount
apiVersion: v1
metadata:
  name: pingo
  namespace: default
```
## Token
:information_source: This step is not needed in OpenShift where a token is created by default.

Save output of the command below, it is the **token** that PinGo uses. Using duration of 10 years.
```bash
kubectl -n default create token pingo --duration 87600h
```

## ClusterRole
This role allows to **list** and **get** objects **nodes**
```
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: pingo-view-nodes
rules:
  - verbs:
      - get
      - list
    apiGroups:
      - ""
    resources:
      - nodes
```

## ClusterRoleBinding
If changed **ServiceAccount** above, edit according below.
```
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: pingo-view-nodes
subjects:
  - kind: ServiceAccount
    name: pingo
    namespace:  default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: pingo-view-nodes
```