---
Unseal Key 1: xxx
Unseal Key 2: xxx
Unseal Key 3: xxx
Unseal Key 4: xxx
Unseal Key 5: xxx

Initial Root Token: xxx
---

helm install -n vault vault hashicorp/vault \
  --namespace vault \
  --version 0.30.0 \
  --set "server.ha.enabled=true" \
  --set "server.ha.raft.enabled=true" \
  --set "server.dataStorage.enabled=true" \
  --set "server.dataStorage.storageClass=local-path" \
  --set "server.dataStorage.size=1Gi"
  
kubectl exec -n vault -ti vault-0 -- vault operator init

kubectl exec -n vault -ti vault-0 -- vault operator unseal #Unseal Key 1
kubectl exec -n vault -ti vault-0 -- vault operator unseal #Unseal Key 2
kubectl exec -n vault -ti vault-0 -- vault operator unseal #Unseal Key 3

kubectl exec -n vault -ti vault-1 -- vault operator raft join http://vault-0.vault-internal:8200
kubectl exec -n vault -ti vault-1 -- vault operator unseal #Unseal Key 1
kubectl exec -n vault -ti vault-1 -- vault operator unseal #Unseal Key 2
kubectl exec -n vault -ti vault-1 -- vault operator unseal #Unseal Key 3

kubectl exec -n vault -ti vault-2 -- vault operator raft join http://vault-0.vault-internal:8200
kubectl exec -n vault -ti vault-2 -- vault operator unseal #Unseal Key 1
kubectl exec -n vault -ti vault-2 -- vault operator unseal #Unseal Key 2
kubectl exec -n vault -ti vault-2 -- vault operator unseal #Unseal Key 3

kubectl exec -n vault -ti vault-0 -- vault login

kubectl exec -n vault -ti vault-0 -- vault operator raft list-peers

kubectl exec -n vault -ti vault-0 -- vault status
---

## Installazione vault-secret-operator
helm upgrade --install vault-secrets-operator hashicorp/vault-secrets-operator \
  --namespace vault-secrets-operator-system \
  --version 0.10.0    
---

## Backup

kubectl get pods -n vault -o wide > vault-pods-status.md
kubectl get svc -n vault > vault-services.md
kubectl exec -n vault vault-0 -- vault operator raft list-peers > vault-raft-peers.md
kubectl exec -n vault -ti vault-0 -- vault status >> vault-status.md

vault operator raft snapshot save vault-snapshot-$(date +%Y%m%d-%H%M%S).snap

kubectl cp vault/vault-0:/tmp/vault-snapshot-20260608-094704.snap ./backup-pre-upgrade.snap

mkdir -p helm-values-backup

helm get values vault -n vault -o yaml > helm-values-backup/vault-values-current.yaml

helm get manifest vault -n vault > helm-values-backup/vault-manifest-current.yaml

helm get values vault-secrets-operator -n vault-secrets-operator-system -o yaml > helm-values-backup/vso-values-current.yaml

helm get manifest vault-secrets-operator -n vault-secrets-operator-system > helm-values-backup/vso-manifest-current.yaml

---

## Upgrade

helm upgrade vault-secrets-operator hashicorp/vault-secrets-operator   --namespace vault-secrets-operator-system   --version 1.4.0   -f helm-values-backup/vso-values-current.yaml


Delete: vault-agent-injector
kubectl delete mutatingwebhookconfiguration vault-agent-injector-cfg

helm upgrade vault hashicorp/vault   --namespace vault   --version 0.32.0   -f helm-values-backup/vault-values-current.yaml
---

# Connect to one of the Vault pods in the source cluster
kubectl exec -it vault-0 -n vault -- sh
# Inside the Vault pod, create a snapshot
cd /tmp/
vault operator raft snapshot save vault-snapshot-$(date +%Y%m%d-%H%M%S).snap
# Verify the snapshot was created successfully
ls -la vault-snapshot-*.snap
# Exit the pod and copy the snapshot to your local machine
exit
kubectl cp vault/vault-0:vault-snapshot-$(date +%Y%m%d-%H%M%S).snap ./vault-snapshot.snap


