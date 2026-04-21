# Levantar jenkins con conexion a jenkins
helm install my-jenkins -f values-jenkins.yaml jenkinsci/jenkins -n jenkins

kubectl exec --namespace jenkins -it svc/jenkins-dev -c jenkins -- /bin/cat /run/secrets/additional/chart-admin-password && echo

# ------------------------------------------------------------------------ #

# Desinstalar las apps levantadas

helm uninstall my-jenkins -n jenkins

# ------------------------------------------------------------------------ #

Para conectar gitea con el jenkins sin dns, sino con el servicio interno de k8s, la url es así.

http://my-gitea-http.gitea.svc.cluster.local:3000/gitea_admin/Pruebarepositorio.git 


