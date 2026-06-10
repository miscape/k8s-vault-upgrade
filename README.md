1. prerequisiti cluster;
2. installazione Vault chart 0.30.0;
3. init/unseal;
4. join Raft dei pod standby;
5. verifica cluster Vault;
6. installazione Vault Secrets Operator 0.10.0;
7. backup pre-upgrade;
8. upgrade a versioni finali aggiornate.

![alt text](schem_vault-k8s.png)

Comandi per reperire info sul cluster k8s:
```bash
kubectl get nodes -o wide
kubectl get sc
kubectl get ns
kubectl get pods -A
helm version
helm repo list
helm list -A
```
## Installazione chart obsoleti
### Step 1: Installazione Vault 0.30.0
```bash
helm install vault hashicorp/vault \
  --namespace vault \
  --version 0.30.0 \
  --set "server.ha.enabled=true" \
  --set "server.ha.raft.enabled=true" \
  --set "server.dataStorage.enabled=true" \
  --set "server.dataStorage.storageClass=local-path" \
  --set "server.dataStorage.size=1Gi"
```

### Step 2: Verifica pod e PVC
```bash
kubectl get pods -n vault -o wide
kubectl get pvc -n vault
kubectl get svc -n vault
helm list -n vault
```

### Step 3: Inizializzazione Vault
init su `vault-0`:
```bash
kubectl exec -n vault -ti vault-0 -- vault operator init
```
Output:
```bash 
    Unseal Key 1: xxx
    Unseal Key 2: xxx
    Unseal Key 3: xxx
    Unseal Key 4: xxx
    Unseal Key 5: xxx

    Initial Root Token: hvs.xxx
```
### Step 4: Unseal di vault-0
Esegui tre volte il comando, inserendo tre diverse unseal key:
```bash
kubectl exec -n vault -ti vault-0 -- vault operator unseal # unseal key 1
kubectl exec -n vault -ti vault-0 -- vault operator unseal # unseal key 2
kubectl exec -n vault -ti vault-0 -- vault operator unseal # unseal key 3
```

### Step 5: Join Raft e unseal di vault-1

Fai il join di `vault-1`:
```bash
kubectl exec -n vault -ti vault-1 -- vault operator raft join http://vault-0.vault-internal:8200
```

Poi sblocca vault-1 con tre unseal key:
```bash
kubectl exec -n vault -ti vault-1 -- vault operator unseal # unseal key 1
kubectl exec -n vault -ti vault-1 -- vault operator unseal # unseal key 2
kubectl exec -n vault -ti vault-1 -- vault operator unseal # unseal key 3
```

### Step 6: Join Raft e unseal di vault-2
Fai il join di vault-2:
```bash
kubectl exec -n vault -ti vault-2 -- vault operator raft join http://vault-0.vault-internal:8200
```

Poi sblocca vault-2:
```bash
kubectl exec -n vault -ti vault-2 -- vault operator unseal # unseal key 1
kubectl exec -n vault -ti vault-2 -- vault operator unseal # unseal key 2
kubectl exec -n vault -ti vault-2 -- vault operator unseal # unseal key 3
```

### Step 7: Login e verifica cluster Raft
Fai login su **vault-0** usando l’**Initial Root Token**:
```bash
kubectl exec -n vault -ti vault-0 -- vault login
```
Output:
```bash
Success! You are now authenticated.
```

Verifiche:
```bash
# verificia peer raft
kubectl exec -n vault -ti vault-0 -- vault operator raft list-peers

# output
Node                                    Address                        State       Voter
----                                    -------                        -----       -----
3a9a6b32-efa3-c53a-2484-dfab4fd6045d    vault-0.vault-internal:8201    leader      true
ff6a275b-173b-93d6-9b31-c8ebbe5ad784    vault-1.vault-internal:8201    follower    true
ea2e180f-013e-85c7-975c-7e3c1c1284e2    vault-2.vault-internal:8201    follower    true

# verifica stato vault
kubectl exec -n vault -ti vault-0 -- vault status

# output
Initialized             true
Sealed                  false
HA Enabled              true
HA Mode                 active

kubectl get pods -n vault -o wide
NAME                                    READY   STATUS    RESTARTS   AGE   IP               NODE
vault-0                                 1/1     Running   0          43m   10.244.104.4     node2
vault-1                                 1/1     Running   0          43m   10.244.166.169   node1
vault-2                                 1/1     Running   0          43m   10.244.135.49    node3
vault-agent-injector-66f68cdb55-qd5jc   1/1     Running   0          43m   10.244.104.3     node2
```

### Step 8: Installazione Vault Secrets Operator 0.10.0
Installa il vecchio Vault Secrets Operator
```bash
helm upgrade --install vault-secrets-operator hashicorp/vault-secrets-operator \
  --namespace vault-secrets-operator-system \
  --version 0.10.0
```

**NOTA**: Può accadere che il deploy fallisca a causa delle CRD, in questo caso devi eseguire `kubectl get crd | grep secrets.hashicorp.com` e poi eliminare le CRD presenti con `kubectl delete crd <nome_crd>`.

## Creare contenuto dentro Vault
Entra nel pod vault-0:
```bash
kubectl exec -n vault -it vault-0 -- sh
```

Fai login con il root token:
```bash
vault login
```

Abilita KV v2:
```bash
vault secrets enable -path=secret kv-v2
```

Crea un secret di test:
```bash
vault kv put secret/demo username="mirko" password="password-pre-upgrade" ambiente="lab"
```

Verifica:
```bash
vault kv get secret/demo
```

Esci dal pod:
```bash
exit
```

configurare Vault per Kubernetes auth:
```bash
kubectl exec -n vault -it vault-0 -- sh
```

Poi dentro il pod:
```bash
vault login
vault auth enable kubernetes
```

Configura l’auth Kubernetes:
```bash
vault write auth/kubernetes/config \
  kubernetes_host="https://kubernetes.default.svc:443"
```

Crea una policy di sola lettura:
```bash
vault policy write demo-read - <<EOF
path "secret/data/demo" {
  capabilities = ["read"]
}
EOF
```

Crea il role Kubernetes:
```bash
vault write auth/kubernetes/role/demo-role \
  bound_service_account_names=default \
  bound_service_account_namespaces=default \
  policies=demo-read \
  ttl=24h
```

Esci:
```bash
exit
```

Crea VaultConnection:
```yaml
# nano vso-vaultconnection.yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultConnection
metadata:
  name: default
  namespace: default
spec:
  address: http://vault.vault.svc.cluster.local:8200
  skipTLSVerify: true
```

Applica:
```bash
kubectl apply -f vso-vaultconnection.yaml
```

Deploy risorsa VaultAuth e VaultStaticSecret:
```yaml
# nano vso-demo-secret.yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultConnection
metadata:
  name: default
  namespace: default
spec:
  address: http://vault.vault.svc.cluster.local:8200
  skipTLSVerify: true
---
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultAuth
metadata:
  name: demo-auth
  namespace: default
spec:
  vaultConnectionRef: default
  method: kubernetes
  mount: kubernetes
  kubernetes:
    role: demo-role
    serviceAccount: default
---
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultStaticSecret
metadata:
  name: demo-secret
  namespace: default
spec:
  type: kv-v2
  mount: secret
  path: demo
  destination:
    name: demo-secret
    create: true
  refreshAfter: 30s
  vaultAuthRef: demo-auth
```

Applica:
```bash
kubectl apply -f vso-demo-secret.yaml
```

## Backup Pre-Upgrade
### 1. Salva stato attuale del vault
Dato che vault-0 è leader, puoi usare vault-0 per i controlli:
```bash
kubectl exec -n vault vault-0 -- vault status > vault-status.md
kubectl exec -n vault vault-0 -- vault operator raft list-peers > vault-raft-peers.md
```

### 2. Salva values e manifest Helm
```bash
mkdir -p helm-values-backup

helm get values vault -n vault -o yaml > helm-values-backup/vault-values-current.yaml
helm get manifest vault -n vault > helm-values-backup/vault-manifest-current.yaml

helm get values vault-secrets-operator -n vault-secrets-operator-system -o yaml > helm-values-backup/vso-values-current.yaml
helm get manifest vault-secrets-operator -n vault-secrets-operator-system > helm-values-backup/vso-manifest-current.yaml
```

### 3. Snapshot Raft
Esegui lo snapshot dentro il pod vault-0:
```bash
kubectl exec -n vault vault-0 -- sh -c 'cd /tmp && vault operator raft snapshot save vault-snapshot-pre-upgrade.snap'
```

Ora verifica che il file esista:
```bash
kubectl exec -n vault vault-0 -- ls -lh /tmp/vault-snapshot-pre-upgrade.snap
```

Poi copialo sul tuo host:
```bash
kubectl cp vault/vault-0:/tmp/vault-snapshot-pre-upgrade.snap ./vault-snapshot-pre-upgrade.snap
```

## Upgrade Vault Secrets Operator
Esegui l’upgrade:
```bash
helm upgrade vault-secrets-operator hashicorp/vault-secrets-operator \
  --namespace vault-secrets-operator-system \
  --version 1.4.0 \
  -f helm-values-backup/vso-values-current.yaml
```

Verifica:
```bash
helm list -n vault-secrets-operator-system

# output
NAME                    NAMESPACE                       REVISION        UPDATED                                         STATUS          CHART                               APP VERSION
vault-secrets-operator  vault-secrets-operator-system   2               2026-06-09 11:08:45.387002592 +0200 CEST        deployed        vault-secrets-operator-1.4.0        1.4.0      
```

## Upgrade Vault chart
Prima elimina il webhook vecchio dell’injector:
```bash
kubectl delete mutatingwebhookconfiguration vault-agent-injector-cfg
```

Poi fai l’upgrade Vault:
```bash
helm upgrade vault hashicorp/vault \
  --namespace vault \
  --version 0.32.0 \
  -f helm-values-backup/vault-values-current.yaml
```

L’upgrade Helm è avvenuto, ma i pod Vault server devono essere ricreati manualmente. 
Lo StatefulSet di Vault usa strategia OnDelete: Helm aggiorna il template, ma i pod non vengono sostituiti automaticamente. 
Vanno aggiornati prima gli standby e poi il nodo active

Aggiorna prima vault-1:
```bash
kubectl delete pod -n vault vault-1
```
Quando vault-1 torna Running, probabilmente sarà 0/1 perché è sealed. 
Fai unseal con 3 chiavi:
```bash
kubectl exec -n vault -ti vault-1 -- vault operator unseal
kubectl exec -n vault -ti vault-1 -- vault operator unseal
kubectl exec -n vault -ti vault-1 -- vault operator unseal
```

Verifica:
```bash
kubectl exec -n vault vault-1 -- vault status
kubectl get pods -n vault -o wide --show-labels

# output
Version 1.21.2
Sealed false
vault-version=1.21.2
helm.sh/chart=vault-0.32.0
```

Aggiorna vault-2:
```bash
kubectl delete pod -n vault vault-2
```

Poi unseal:
```bash
kubectl exec -n vault -ti vault-2 -- vault operator unseal
kubectl exec -n vault -ti vault-2 -- vault operator unseal
kubectl exec -n vault -ti vault-2 -- vault operator unseal
```

Aggiorna per ultimo vault-0 (leader):
```bash
kubectl delete pod -n vault vault-0
```

Poi fai unseal di vault-0:
```bash
kubectl exec -n vault -ti vault-0 -- vault operator unseal
kubectl exec -n vault -ti vault-0 -- vault operator unseal
kubectl exec -n vault -ti vault-0 -- vault operator unseal
```



Ora vault-0 non è più active, è diventato standby
Il Pod leader è cambiato, per verificarlo esegui:
```bash
kubectl get pods -n vault -l vault-active=true

#output
NAME      READY   STATUS    RESTARTS   AGE
vault-1   1/1     Running   0          19m
```
Verifica status su vault-1:
```bash
kubectl exec -n vault vault-1 -- vault status

# output
Version      1.21.2
Sealed       false
HA Mode      active
```

Fai login su vault-1:
```bash
kubectl exec -n vault -ti vault-1 -- vault login
```

Inserisci l’Initial Root Token che hai salvato durante vault operator init.

Ora verifica i peer Raft da vault-1:
```bash
kubectl exec -n vault -ti vault-1 -- vault operator raft list-peers

# output
Node                                    Address                        State       Voter
----                                    -------                        -----       -----
3a9a6b32-efa3-c53a-2484-dfab4fd6045d    vault-0.vault-internal:8201    follower    true
ff6a275b-173b-93d6-9b31-c8ebbe5ad784    vault-1.vault-internal:8201    leader      true
ea2e180f-013e-85c7-975c-7e3c1c1284e2    vault-2.vault-internal:8201    follower    true
```

Verifica che tutti i pod siano aggiornati:
```bash
kubectl get pods -n vault -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.metadata.labels.vault-version}{"  "}{.metadata.labels.vault-active}{"\n"}{end}'

# output
vault-0  1.21.2  false
vault-1  1.21.2  true
vault-2  1.21.2  false
```

---