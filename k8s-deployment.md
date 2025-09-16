Use following deployment definition:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dumbproxy
  namespace: <your-namespace>
  labels:
    app: dumbproxy
spec:
  selector:
    matchLabels:
      app: dumbproxy
  template:
    metadata:
      labels:
        app: dumbproxy
    spec:
      containers:
      - name: dumbproxy
        image: ghcr.io/senseunit/dumbproxy:1.29.0
        args:
        - -bind-address
        - :8080
        ports:
        - containerPort: 8080
```