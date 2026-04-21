{servicio}.{namespace}.svc.cluster.local

# RECORDA AGREGAR SECRET Y/O AGREGAR PASSWORD DEL SECRET DE LA DB AL VALUES.YAML

# Levantar cluster db de openproject # Esto tiene que estar en el mismo namespace porque necesita acceso a la conexion mediante secrets
helm upgrade --install -f values-openproject.yaml openproject-database \
  --namespace openproject \
  --create-namespace \
  cnpg/cluster

# Levantar openproject con conexion a openproject
helm install my-openproject -f values-openproject.yaml openproject/openproject -n openproject

# ------------------------------------------------------------------------ #

# Desinstalar las apps levantadas

helm uninstall my-openproject -n openproject

helm uninstall openproject-database -n openproject
