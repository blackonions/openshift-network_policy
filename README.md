# openshift

# Create Namespaces and Deployments
```
vim example.yml
```
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: checker
  labels:
    team: devsecops
---
apiVersion: v1
kind: Namespace
metadata:
  name: database
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mysql
  name: mysql
  namespace: database
spec:
  replicas: 1
  selector:
    matchLabels:
      network.openshift.io/policy-group: mysql
  template:
    metadata:
      labels:
        network.openshift.io/policy-group: mysql
    spec:
      containers:
      - image: registry.ocp4.example.com:8443/rhel9/mysql-80:latest
        name: mysql-80-rhel9
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: redhat
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-client
  namespace: checker
spec:
  replicas: 1
  selector:
    matchLabels:
      deployment: mysql
  template:
    metadata:
      labels:
        deployment: mysql
    spec:
      containers:
      - name: mysql-client
        image: registry.ocp4.example.com:8443/rhel9/mysql-80:latest
        command:
          - /bin/bash
          - -c
          - sleep infinity
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-client
  namespace: checker
spec:
  replicas: 1
  selector:
    matchLabels:
      deployment: httpd
  template:
    metadata:
      labels:
        deployment: httpd
    spec:
      containers:
      - name: httpd-client
        image: registry.ocp4.example.com:8443/rhel9/mysql-80:latest
        command:
          - /bin/bash
          - -c
          - sleep infinity
```
```
oc apply -f example.yml
```

# Solution: Creating Network Policy
We can also create the Network Policy directly via Openshift console > Networking > NetworkPolicies > Create NetworkPolicy
```
vim networkpolicy.yml
```
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: mysql-db-conn
  namespace: database
spec:
  podSelector:
    matchLabels:
      network.openshift.io/policy-group: mysql    #---->(you'll get it from this command) oc get po -n database –show-labels
  policyTypes:
  - Ingress:
  ingress:
    - from:
      - namespaceSelector:
          matchLabels:
            team: devsecops           #-----> (you'll get it from this command) oc get ns checker –show-labels
        podSelector:
          matchLabels:
            deployment: mysql         #-----> (you'll get it from this command)oc get po -n checker –show-labels
      ports:
      - protocol: TCP
        port: 3306
```
```
oc apply -f networkpolicy.yml
```
