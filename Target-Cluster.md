This is basic configuration you need at target cluster.

## Service Account
Is the one that PinGo will use to authenticate against the Kubernetes API.

Using name **pingo** and namespace **default**, change if needed.
```
kind: ServiceAccount
apiVersion: v1
metadata:
  name: pingo
  namespace: default
```
Remember to save **token** generated for this account.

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

## Create a ClusterRoleBinding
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