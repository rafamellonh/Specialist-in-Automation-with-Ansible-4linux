# 🚀 Instalação do K3s + AWX (Parametrizado)

# 📌 Variáveis (ALTERE AQUI)

K3S_KUBECONFIG="/etc/rancher/k3s/k3s.yaml"
NAMESPACE="awx"
STORAGE_CLASS="local-path"
STORAGE_SIZE="8Gi"
AWX_NAME="awx"
AWX_SERVICE_TYPE="NodePort"
AWX_HOST="awx-<SEU-IP>.nip.io"

# ⚙️ 1. Instalar K3s
curl -sfL https://get.k3s.io | sudo bash -

# 🔐 2. Configurar acesso
sudo chmod 644 ${K3S_KUBECONFIG}
mkdir -p ~/.kube
sudo cp ${K3S_KUBECONFIG} ~/.kube/config
kubectl get nodes

# 📦 3. Dependências
sudo apt update
sudo apt -y install jq git make tar

# 📥 4. AWX Operator
git clone https://github.com/ansible/awx-operator.git
cd awx-operator/
RELEASE_TAG=$(curl -s https://api.github.com/repos/ansible/awx-operator/releases/latest | grep tag_name | cut -d '"' -f 4)
git checkout $RELEASE_TAG

# 📁 5. Namespace
kubectl create ns ${NAMESPACE}
kubectl config set-context --current --namespace=${NAMESPACE}

# 🚀 6. Deploy Operator
make deploy
kubectl get pods -n ${NAMESPACE}

# 💾 7. Storage
cat <<EOF > storage-awx-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: public-static-data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ${STORAGE_CLASS}
  resources:
    requests:
      storage: ${STORAGE_SIZE}
EOF

kubectl apply -f storage-awx-pvc.yaml -n ${NAMESPACE}

# ⚙️ 8. Deploy AWX
cat <<EOF > awx-deployment.yaml
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: ${AWX_NAME}
spec:
  service_type: ${AWX_SERVICE_TYPE}
  projects_persistence: true
  projects_storage_access_mode: ReadWriteOnce
  web_extra_volume_mounts: |
    - name: static-data
      mountPath: /var/lib/projects
  extra_volumes: |
    - name: static-data
      persistentVolumeClaim:
        claimName: public-static-data-pvc
EOF

kubectl apply -f awx-deployment.yaml -n ${NAMESPACE}

# 🌐 9. Ingress
kubectl create ingress ${AWX_NAME} --rule="${AWX_HOST}/*=${AWX_NAME}-service:80" -n ${NAMESPACE}

# 🔑 10. Senha
kubectl -n ${NAMESPACE} get secret ${AWX_NAME}-admin-password -o go-template='{{range $k,$v := .data}}{{printf "%s: " $k}}{{if not $v}}{{$v}}{{else}}{{$v | base64decode}}{{end}}{{"\n"}}{{end}}'

# 🌍 Acesso
echo "http://${AWX_HOST}"
