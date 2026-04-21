{servicio}.{namespace}.svc.cluster.local

# RECORDA AGREGAR SECRET Y/O AGREGAR PASSWORD DEL SECRET DE LA DB AL VALUES.YAML

# Levantar cluster db de zammad # Esto tiene que estar en el mismo namespace porque necesita acceso a la conexion mediante secrets
helm upgrade --install -f values-zammad.yaml zammad-database \
  --namespace zammad \
  --create-namespace \
  cnpg/cluster

# Levantar zammad con conexion a zammad
helm install my-zammad -f values-zammad.yaml zammad/zammad -n zammad

# ------------------------------------------------------------------------ #

# Desinstalar las apps levantadas

helm uninstall my-zammad -n zammad

helm uninstall zammad-database -n zammad
