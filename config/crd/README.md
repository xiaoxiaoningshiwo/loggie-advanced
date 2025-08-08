# Loggie CRD 文件

本目录包含了基于项目源码重新生成的 Loggie CRD（Custom Resource Definition）文件。

## 包含的 CRD

1. **LogConfig** (`loggie.io_logconfigs.yaml`) - 命名空间级别的日志配置
2. **ClusterLogConfig** (`loggie.io_clusterlogconfigs.yaml`) - 集群级别的日志配置
3. **Sink** (`loggie.io_sinks.yaml`) - 日志输出目标配置
4. **Interceptor** (`loggie.io_interceptors.yaml`) - 日志拦截器配置
5. **Vm** (`loggie.io_vms.yaml`) - 虚拟机资源定义

## 重要更新

### LogConfig 选择器支持

新生成的 LogConfig CRD 现在正确支持以下选择器字段：

- `labelSelector` - Pod 标签选择器
- `nodeSelector` - 节点选择器
- `namespaceSelector` - 命名空间选择器（**新增支持**）
- `excludeNamespaceSelector` - 排除命名空间选择器（**新增支持**）
- `workloadSelector` - 工作负载选择器

### 使用示例

```yaml
apiVersion: loggie.io/v1beta1
kind: LogConfig
metadata:
  name: example-logconfig
  namespace: default
spec:
  selector:
    type: pod
    labelSelector:
      app: nginx
    namespaceSelector:
    - default
    - production
    excludeNamespaceSelector:
    - kube-system
  pipeline:
    sources: |
      - type: file
        name: nginx-log
        paths:
        - /var/log/nginx/*.log
```

## 部署方法

### 方法 1：使用 kubectl 逐个应用

```bash
kubectl apply -f loggie.io_logconfigs.yaml
kubectl apply -f loggie.io_clusterlogconfigs.yaml
kubectl apply -f loggie.io_sinks.yaml
kubectl apply -f loggie.io_interceptors.yaml
kubectl apply -f loggie.io_vms.yaml
```

### 方法 2：使用 kustomize 批量应用

```bash
kubectl apply -k .
```

### 方法 3：应用整个目录

```bash
kubectl apply -f .
```

## 验证部署

```bash
# 检查 CRD 是否成功创建
kubectl get crd | grep loggie.io

# 查看特定 CRD 的详细信息
kubectl get crd logconfigs.loggie.io -o yaml
```

## 注意事项

1. 这些 CRD 文件基于项目源码中的类型定义生成，确保与代码保持一致
2. 如果之前安装了旧版本的 CRD，建议先删除后重新安装
3. 新的 LogConfig CRD 支持 `namespaceSelector` 和 `excludeNamespaceSelector` 字段，解决了之前版本中的限制

## 删除 CRD

如果需要删除这些 CRD：

```bash
kubectl delete -f .
```

**警告**：删除 CRD 会同时删除所有相关的自定义资源实例！