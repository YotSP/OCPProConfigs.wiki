# Despliegue Git Ops
Instalación de [GitOps](https://docs.openshift.com/gitops/1.10/installing_gitops/installing-openshift-gitops.html)

Como administrador buscamos en el Operator Hub **Red Hat OpenShift GitOps** y lo instalamos con los valores por defecto. (Se instala en todos los namespaces del cluster) Despliega una instancia por defecto en el namespace openshift-gitops e incorpora un enlace en el menú superior.

Se pueden crear sucesivas instancias de ArgoCD para la administración de las aplicaciones de otros proyectos.
La instancia por defecto tiene permisos suficientes para realizar configuraciones del cluster.

Una vez instalado el operador podemos loguearnos utilizando el acceso directo. El usuario y contraseña de la instancia podemos encontrarla en el secreto "**openshift-gitops-cluster**" en el namespace "**openshift-gitops**"

NOTA: No se pueden crear dos ArgoCD CRs en el mismo namespace.

# 