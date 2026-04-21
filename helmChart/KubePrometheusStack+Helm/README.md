# Instalacion repo 

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Instalacion stack prometheus + grafana

helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  -f values-kubeprometheusstack.yaml \
  --wait