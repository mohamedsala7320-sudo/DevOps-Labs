# Lab 23: Implementing a GitOps Workflow with Jenkins and Argo CD

## Objective

Move the deployment step out of Jenkins and into Git. Jenkins only builds, scans and pushes the image, then commits the new image tag to GitHub. Argo CD watches the repository and applies the change to the Kubernetes cluster automatically.

## Environment

| Component | Details |
|-----------|---------|
| Cluster | 3 Ubuntu VMs: `master`, `worker-node-1`, `worker-node-2` (kubeadm, Kubernetes v1.36) |
| Jenkins | Master `192.168.1.35:8080`, agent `node-1` (label `node-1`) |
| Argo CD | v3.6.3, namespace `argocd`, UI exposed with NodePort |
| Application repo | `mohamedsala7320-sudo/DemoApp` (fork), branch `lab23`, manifests in `k8s/` |
| Shared library | `jenkins-shared-library` (`BuildApp`, `BuildImage`, `DeployOnK8s`) |
| Target namespace | `demo` |

## Workflow

```text
Jenkins (demoapp-lab23)
   |  1. Build app / 2. Build, scan and push image to Docker Hub
   |  3. DeployOnK8s: edit k8s/deployment.yaml and git push to branch lab23
   v
GitHub (DemoApp, branch lab23)
   |  Argo CD detects the new commit
   v
Argo CD (Application: ivovle, automated sync)
   |  applies k8s/ to the cluster
   v
Kubernetes (namespace demo) -> app on NodePort 30090
```

## Steps

### 1. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

All 7 Argo CD pods are `Running`.

![Argo CD pods](screenshots/01-argocd-pods-running.png)

### 2. Access the UI and log in

The `argocd-server` service was changed to `NodePort` and the UI was opened at `https://192.168.1.35:32581`. The initial admin password was read from the `argocd-initial-admin-secret` secret.

```bash
kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"NodePort"}}'
kubectl get svc argocd-server -n argocd
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

![NodePort service](screenshots/02-argocd-svc-nodeport.png)
![Login page](screenshots/03-argocd-login-page.png)
![Dashboard after login](screenshots/04-argocd-dashboard.png)

### 3. Connect Argo CD to the GitHub repository

From **Settings > Repositories > Connect Repo** (HTTPS, type `git`) with the DemoApp repository URL. The connection status is `Successful`.

![Repository connected](screenshots/05-argocd-repo-connected.png)

### 4. Create the Argo CD Application `ivovle`

`ivovle-app.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ivovle
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/mohamedsala7320-sudo/DemoApp.git
    targetRevision: lab23
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: demo
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f ivovle-app.yaml
kubectl get applications -n argocd
```

`automated` with `prune` and `selfHeal` is what makes Argo CD apply every change it finds in Git without a manual sync.

![Application manifest and apply](screenshots/06-application-yaml-apply.png)
![Application Healthy and Synced](screenshots/07-argocd-app-synced.png)
![Resource tree](screenshots/08-argocd-resource-tree.png)
![Resources in the demo namespace](screenshots/09-kubectl-demo-resources.png)

### 5. Modify the `DeployOnK8s` shared library step

The step no longer runs `kubectl apply`. It edits the image in `k8s/deployment.yaml` and pushes the file to GitHub using a Jenkins credential (`github-creds`).

```groovy
def call(String imageName, String imageTag, String branch = 'lab23') {
    echo 'Updating image in deployment file...'
    sh "sed -i 's|image: .*|image: ${imageName}:${imageTag}|' k8s/deployment.yaml"
    sh 'grep image: k8s/deployment.yaml'

    echo 'Pushing updated manifest to GitHub (Argo CD will sync it)...'
    withCredentials([usernamePassword(credentialsId: 'github-creds',
                                      usernameVariable: 'GIT_USER',
                                      passwordVariable: 'GIT_TOKEN')]) {
        sh 'git config user.email "jenkins@ivolve.local"'
        sh 'git config user.name "jenkins"'
        sh 'git add k8s/'
        sh "git commit -m 'ci: update image to ${imageName}:${imageTag}' || echo 'nothing to commit'"
        sh '''
            git push https://${GIT_USER}:${GIT_TOKEN}@github.com/mohamedsala7320-sudo/DemoApp.git HEAD:refs/heads/''' + branch
    }
}
```

![Modified DeployOnK8s](screenshots/10-deployonk8s-modified.png)

### 6. Trigger the Jenkins pipeline

A new job `demoapp-lab23` was created (copied from `demoapp-lab22`) and pointed at branch `lab23`. The `Poll SCM` and GitHub hook triggers are disabled, so the push made by Jenkins does not start another build. Build #1 passed all stages and pushed `mosala7320/demoapp:1`.

![Jenkins console and stage view](screenshots/11-jenkins-build-console.png)
![GitHub repository after the Jenkins push](screenshots/12-github-jenkins-commit.png)

### 7. Argo CD detects the commit and syncs

Argo CD picked up the commit made by Jenkins (`ci: update image to mosala7320/demoapp:1`), synced to it automatically and the application stayed `Healthy`.

![Application after the change](screenshots/13-argocd-detected-change.png)
![Synced to the new revision](screenshots/14-argocd-synced-new-revision.png)
![Deployment running the new image](screenshots/15-kubectl-new-image.png)
![Application in the browser](screenshots/16-app-running-browser.png)

## Problems and Solutions

### 1. Argo CD pods stuck in `Pending`

**Symptom:** all pods in the `argocd` namespace stayed `Pending`. `kubectl describe pod` showed `FailedScheduling: 0/3 nodes are available: 3 node(s) had untolerated taint(s)`.

**Cause:** `master` has the control-plane taint, and `worker-node-1` had the `node.kubernetes.io/disk-pressure:NoSchedule` taint added by Kubernetes. The taints were checked with `kubectl describe nodes | grep -E "^Name:|Taints:"`.

**Solution:** after the temporary taint was removed from `worker-node-2`, the scheduler placed the pods there. Some pods were recreated after the node came under pressure, and all 7 pods ended up `Running`. To avoid this, keep free disk space on the workers (for example `docker system prune -a`).

### 2. Application `Progressing` with `ImagePullBackOff`

**Symptom:** the `ivovle` application was `Synced` but its health stayed `Progressing`, and the new pod showed `ImagePullBackOff`. The events said `mosala7320/demoapp:latest ... not found`.

**Cause:** the manifest in `k8s/` on branch `lab23` used the tag `latest`, which does not exist on Docker Hub. Argo CD applied exactly what was in Git, so the sync succeeded but the new pod could not start. The old pods stayed up, so the app was not down.

**Solution:** the image tag in `k8s/deployment.yaml` was changed to a tag that exists on Docker Hub and pushed (`fix: use existing image tag instead of latest`). Argo CD synced it, and the leftover pods in `ContainerStatusUnknown` were deleted with `kubectl delete pod`. After that the Jenkins pipeline became the one that updates the tag.

### 3. `Password authentication is not supported` on `git push`

**Symptom:** pushing the shared library to GitHub failed with `Password authentication is not supported for Git operations`.

**Cause:** GitHub no longer accepts the account password for Git over HTTPS.

**Solution:** use a Personal Access Token with the `repo` scope as the password. The same token is stored in Jenkins as the `github-creds` credential.

### 4. Jenkins agent `node-1` offline

**Symptom:** `node-1` showed a red X in **Manage Jenkins > Nodes**, so any job with `agent { label 'node-1' }` could not start.

**Cause:** `node-1` is an inbound (WebSocket) agent, so it has to be started on the VM and stops when the VM or the process goes down.

**Solution:** run the agent command shown on the node page (`curl` the `agent.jar`, then `java -jar agent.jar -url ... -name "node-1" -webSocket -workDir ...`) on `worker-node-1`. The node returned to `Connected`.

### 5. The shared library file name must match the step name

**Symptom:** `grep -n "deployOnK8s" Jenkinsfile` returned nothing, even though the step was used.

**Cause:** `grep` is case sensitive. The Jenkinsfile calls `DeployOnK8s(...)`, and the file in `vars/` must have exactly the same name (`DeployOnK8s.groovy`).

**Solution:** use the exact name, with capital `D`, when searching and when editing the file in `vars/`.

## Result

- Argo CD is installed, reachable from the browser and connected to the GitHub repository.
- The `ivovle` application watches `k8s/` on branch `lab23` and syncs automatically.
- Jenkins no longer deploys to the cluster. It only commits the new image tag to Git.
- A Jenkins build produced `mosala7320/demoapp:1`, Argo CD synced commit `78cce31`, and the deployment runs 2/2 pods with the new image.
- The application responds on `http://192.168.1.35:30090`.

## Key Takeaways

- In GitOps, Git is the single source of truth. A successful sync only means the cluster matches Git, so a wrong manifest in Git (like `latest`) still breaks the deployment.
- `automated`, `prune` and `selfHeal` keep the cluster identical to the repository, even against manual `kubectl` changes.
- Disable SCM polling on the branch Jenkins pushes to, to avoid a build loop.
