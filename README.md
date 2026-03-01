# Infisical

# Infisical Self-Hosting & Secret Management Guide
# 1. Prerequisites: Generate Encryption Keys
Before deploying Infisical, you must generate unique keys for data encryption and authentication.


# Generate 16-byte Hex Encryption Key
    openssl rand -hex 16

# Generate 32-byte Base64 Auth Secret
    openssl rand -base64 32
    
Create a Kubernetes secret to store these keys in the infisical namespace:

    kubectl create namespace infisical
    kubectl create secret generic infisical-secrets \
    --from-literal=ENCRYPTION_KEY="your-hex-key" \
    --from-literal=AUTH_SECRET="your-base64-key" \
    -n infisical

# 2. Step 1: Install Infisical via Helm (Self-Hosting)
Infisical uses a standalone Helm chart for full cluster deployment.

A. Add Helm Repository

    helm repo add infisical-helm-charts https://dl.cloudsmith.io/public/infisical/helm-charts/helm/charts/
    helm repo update

B. Deploy Infisical App

    helm install infisical-app infisical-helm-charts/infisical-standalone -n infisical
    
Note: For production, customize your values.yaml to configure persistence for PostgreSQL and Redis.

# 3. Step 2: Install Infisical Secrets Operator
The Operator monitors the Infisical API and automatically syncs secrets into Kubernetes Native Secrets.

    helm install infisical-operator infisical-helm-charts/secrets-operator -n infisical

# 4. Step 3: Configure Machine Identity
To allow the Operator to fetch secrets securely, create a Machine Identity in the Infisical Dashboard.

Navigate to Access Control > Identities.

Create a new Identity and copy the Client ID and Client Secret.

Go to your Project > Access Control and add the Identity with at least Viewer permissions.

Store these credentials in your cluster:


    kubectl create secret generic infisical-auth-token \
      --from-literal=clientId="YOUR_CLIENT_ID" \
      --from-literal=clientSecret="YOUR_CLIENT_SECRET" \
      -n infisical
      
# 5. Step 4: Deploy InfisicalSecret Custom Resource (CRD)
This resource defines which project, environment, and path the Operator should sync.

File: infisical-sync.yaml


    apiVersion: secrets.infisical.com/v1alpha1
    kind: InfisicalSecret
    metadata:
      name: my-app-secrets
      namespace: infisical
    spec:
      hostAPI: https://infisical.tsandev.org/api
      resyncInterval: 60
      authentication:
        universalAuth:
          credentialsRef:
            secretName: infisical-auth-token
            secretNamespace: infisical
          secretsScope:
            projectId: "e9551712-0a44-4c90-91e6-7300ebc71bf6"
            envSlug: "dev"    # Syncs from the Development tab
            secretsPath: "/"  # Root folder
            recursive: true   # Includes sub-folders like backend/frontend
      managedKubeSecretReferences:
        - secretName: k8s-app-secret
          secretNamespace: staging
        - secretName: k8s-app-secret
          secretNamespace: production
        - secretName: k8s-app-secret
          secretNamespace: default
          
    kubectl apply -f infisical-sync.yaml

# 6. Verification & Troubleshooting
Check the status of your sync and verify the generated secrets.

Check Sync Status

    kubectl describe infisicalsecret my-app-secrets -n infisical
    
Look for Status: True under the ReadyToSyncSecrets condition.

# Inspect Generated Secret

# Check if secret exists in target namespace
    kubectl get secret k8s-app-secret -n staging

# Decode and view secret values
    kubectl get secret k8s-app-secret -n staging -o jsonpath='{.data}' | jq 'map_values(@base64d)'
    
# 7. Using Secrets in Applications
Inject the synced secret into your Pods using envFrom.


    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-infisical-app
    spec:
      template:
        metadata:
          annotations:
            # Automatically restart pods when secrets change in Infisical
            secrets.infisical.com/auto-reload: "true"
        spec:
          containers:
            - name: app
              image: my-app-image
              envFrom:
                - secretRef:
                    name: k8s-app-secret
                    
Verify Environment Variables

    kubectl exec -it deployment/my-infisical-app -- env | grep YOUR_SECRET_KEY
