## （ack托管(阿里云)）k8s连接阿里云容器镜像仓库获取（acr企业版）

1. 通过acr认证凭证创建 k8s secert
```
kubectl create secret docker-registry acr-secret --docker-server=xxxx-registry-vpc.cn-beijing.cr.aliyuncs.com \
--docker-username=A@1356334 --docker-password=password --docker-email=a@a.tech -n nacos
```
2. 在deployment.yaml中添加密钥
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nacos-pvc
  namespace: nacos
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
  storageClassName: alicloud-disk-nacos # 如果你创建了自定义的StorageClass，请替换此处
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nacos-server
  namespace: nacos
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nacos-server
  template:
    metadata:
      labels:
        app: nacos-server
    spec:
      containers:
        - name: nacos-server
          image: xxx.cr.aliyuncs.com/nacos/nacos-server:v2.5.1
          env:
            - name: MODE
              value: "standalone"  # 单机模式 + 内置Derby
          ports:
            - containerPort: 8848
          volumeMounts:
            - name: nacos-data
              mountPath: /home/nacos/data
      imagePullSecrets:
        - name: acr-secret
      volumes:
        - name: nacos-data
          persistentVolumeClaim:
            claimName: nacos-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: nacos-service
  namespace: nacos
spec:
  ports:
    - port: 8848
      targetPort: 8848
  selector:
    app: nacos-server
  type: NodePort # 或者根据需要改为 LoadBalancer
```
3. 执行 `kubectl apply -f deployment.yaml -nnacos`