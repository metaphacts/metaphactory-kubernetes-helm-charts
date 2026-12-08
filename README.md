# metaphactory Helm Chart
Repository for maintaining Helm chart definitions for metaphactory

## Prerequisites

* `kubectl` and [Helm 3](https://helm.sh/docs/intro/install/) installed
* a Kubernetes cluster setup (client and server version >= 1.23 , check with `kubectl version`)
* outgoing HTTP/HTTPS traffic for the Kubernetes cluster, allowing to access external Docker registries (e.g. Docker Hub)

## metaphactory Deployment and Maintenance with Helm

### Preparation

To perform any deployments or updates, you will first need to log into the metaphacts' Docker Hub repository. If you do not yet have access, please register for a trial on [https://metaphacts.com/get-started](https://metaphacts.com/get-started) and follow the steps for a Docker-based deployment. After registration, you will receive an email containing a user name and token to access the container image from Docker Hub which can be used to log in using `docker login`.

**IMPORTANT:** This guide is using a `StatefulSet` for the deployment of metaphactory, which includes the pod and volume claim definitions in one file and allows easy update and scale-out configurations defined in `templates/statefulset.yaml`.

The configuration for an AWS Load Balancer with SSL termination is included in `templates/metaphactory-ingress-tls.yaml` and can be activated by setting the property `enabled` in the `ingress` section within `values.yaml` to `true`.

### Helm-specific configuration

This repository provides a Helm Repository that can be added by running the
following command:

```sh
helm repo add metaphactory https://metaphacts.github.io/metaphactory-kubernetes-helm-charts/
```

Define separate values files for your deployments, e.g.
`development-values.yaml` and `production-values.yaml`.

To deploy the Helm chart with the values defined in this file, the filename is
passed as a parameter to the `install` command like this:

```sh
helm install metaphactory metaphactory/metaphactory -f development-values.yaml
```

New Chart Versions are automatically pushed to the Helm Repository. You can list
available versions with.

```sh
helm search repo metaphactory --versions
```

When upgrading you need to reference the values file again, or provide the
flag `--reuse-values`:

```sh
helm upgrade metaphactory metaphactory/metaphactory -f development-values.yaml --version 6.3.6
```

#### metaphactory Configuration

The SSO configuration defined in file `values.yaml` provides an example
configuration using OIDC with Azure AD for Single-Sign On (SSO) and a database
configuration for an externally running GraphDB database.

##### Authentication and Single-Sign On (SSO)

This Helm chart supports SSO via OpenID Connect (OIDC), the OIDC configuration is defined in `shiro-sso-oidc-params.ini` (parameter `ssoOidcParams` in file `values.yaml`). The example shows how to use OIDC with Azure AD for Single-Sign On (SSO). When using Azure, the values for `discoveryURI.value` (replace `customer-tenant-id` with your organization's ID), `callbackUrl.value` (externally reachable URL of your metaphactory installation), `clientId.value` (ID of application registered for metaphactory in Azure AD), and `clientSecret.value` (corresponding client password) need to be adjusted.

Local users can be enabled by un-commenting the parameter `enableLocalUsers` in `environment.prop`. The users are defined in the `shiro.ini` file also provided in parameter `localDefaultUsers` in file `values.yaml`.

Also see the [Authentication and Authorization Providers](https://help.metaphacts.com/resource/Help:AuthenticationProviders#oidc) documentation for details on OIDC configuration.

**Please note:** as this file is projected into the container as a read-only file, users and passwords cannot be managed using metaphactory's User Administration page. Instead, they can be created using the [Shiro Command Line Hasher tool](https://shiro.apache.org/command-line-hasher.html) and stored in the parameter.

##### Database Configuration

The database configuration is provided with the `repository-config` key in the `ConfigMap`. See [Repository Manager](https://help.metaphacts.com/resource/Help:RepositoryManager) as well as [How to connect to GraphDB](https://help.metaphacts.com/resource/Help:HowToConnectToGraphDB) or [How to connect to Stardog](https://help.metaphacts.com/resource/Help:HowToConnectToStardog) for details on database configuration.

**Please note**: as this file is projected into the container as a read-only file, it cannot be changed using metaphactory's Repository Administration page.

**Note:** the `ConfigMap` contains two configuration files for the tests and assets repositories: `repository-assets-config` and `repository-tests-config` which will configure metaphactory to use GraphDB repositories for assets and tests.

Set `database.enabled: false` in `values.yaml` to skip projecting the repository configuration files into the pod entirely, for deployments where metaphactory is needed without a database and the repository will be configured later (e.g. through the Repository Administration page or a subsequent upgrade). This is enabled (`true`) by default to preserve existing behavior.

##### ServiceAccount Configuration

The `serviceAccount` section in `values.yaml` controls which Kubernetes `ServiceAccount` the metaphactory pod runs as. This is primarily useful for authenticating to cloud APIs without embedding static credentials, e.g. AWS S3 access via EKS Pod Identity/IRSA - set `serviceAccount.annotations` to the role-mapping annotation your cloud provider expects.

- `create: false`, `name: ""` - `serviceAccountName` is not rendered; the pod implicitly uses the namespace's `default` service account
- `create: true`, `name: ""` - the chart creates a `ServiceAccount` named after the Helm release, and the pod uses it
- `create: true`, `name: "metaphactory"` - the chart creates a `ServiceAccount` with the given name, and the pod uses it
- `create: false`, `name: "metaphactory"` - the pod uses an existing, externally-managed `ServiceAccount` with the given name

**Please note:** when turning off a chart-created `ServiceAccount`, clear `create` **and** `name` in the same upgrade. Setting only `create: false` while `name` is still set lands on the fourth case above: the chart deletes its `ServiceAccount`, but the pod template still references that (now-deleted) name, so a recreated pod fails with `FailedCreate: serviceaccount not found` until `name` is cleared as well (or the release is uninstalled and reinstalled - PVCs survive and rebind).

##### JDBC Driver Provisioning

metaphactory ships with a PostgreSQL JDBC driver only; all other drivers (e.g. Databricks, BigQuery, Snowflake, SAP HANA, MSSQL) must be provisioned at runtime via the bundled `jdbc-drivers` app, activated and configured through the `container.jdbc` section in `values.yaml`. This is needed because the datasource wizard's "Test Connection" feature executes inside the metaphactory pod itself - a driver configured only elsewhere (e.g. for Ontopic in previous chart versions) still fails there with `No suitable driver found`.

Two options, same convention used elsewhere in this chart:
- `existingClaim` (recommended for production/air-gapped clusters): reference a `PersistentVolumeClaim` you populate once yourself (e.g. via `kubectl cp` against a throwaway pod mounting the same claim), mounted read-only. No runtime network dependency.
- `urls` (convenience default for quick evaluation): a list of `{name, url}` entries downloaded by an initContainer (reusing the metaphactory image, which already has `curl`) into an ephemeral volume on every pod start. Ignored if `existingClaim` is set. Add one entry per relational database you plan to connect to, e.g.:
  ```yaml
  container:
    jdbc:
      urls:
        - name: snowflake
          url: https://repo1.maven.org/maven2/net/snowflake/snowflake-jdbc/4.4.0/snowflake-jdbc-4.4.0.jar
  ```

Changing the driver list rolls the pod automatically on the next `helm upgrade` (drivers are loaded once at startup). Verify after rollout with `kubectl logs metaphactory-0 -c metaphactory-jdbc-init` (fetch log, `urls` path only) and `kubectl exec metaphactory-0 -- ls -l /bundled/apps/jdbc-drivers/lib/`.


##### License Configuration

Starting with metaphactory 6.2, metaphactory reads its license from the file `/runtime-data/metaphactory.license`. To activate it:

1. Create a secret from the license file you received (the file must be stored under key `metaphactory.license`):
   ```sh
   kubectl create secret generic metaphactory-license \
     --from-file=metaphactory.license=./metaphactory.license --namespace metaphactory-dev
   ```
2. Set the secret name in `values.yaml`:
   ```yaml
   license:
     secretName: metaphactory-license
   ```
3. Run `helm upgrade`/`helm install` as usual. The license is only read at startup and is mounted as a single file (`subPath`), so changes to the secret are not picked up by a running pod - restart it after replacing the license: `kubectl rollout restart statefulset/metaphactory --namespace metaphactory-dev`.
If Knowledge Extractor is enabled and uses the shared license, also run `kubectl rollout restart deployment/knowledge-extractor --namespace metaphactory-dev`.

The secret key can be changed with `license.secretKey` (default `metaphactory.license`). If [Knowledge Extractor](#optional-setup-enable-knowledge-extractor) is enabled, the same license file is also mounted into the Knowledge Extractor Pod, so no separate secret is required.

To check the result, look at the license banner in the startup log (`kubectl logs metaphactory-0`) or open the _System Management_ page in the metaphactory administration. It shows the license status, the licensee and the expiry date.

**Please note:**
* Without a license, metaphactory still starts but logs a warning that it runs without license enforcement. Licenses will be enforced in a future release.
* If a license is present but invalid (e.g., modified or not correctly signed) or expired, metaphactory does not start. Check the log for the reason.
* The secret must exist before the Pod is started, otherwise the Pod stays in state `ContainerCreating`.


#### Initial Deployment

To create a new deployment from scratch chose from these two options:

##### metaphactory for use with existing triple stores

1. Clone this GIT repository
2. Create a namespace (or use an existing one): `kubectl create ns metaphactory-dev`
3. Create a secret in your cluster to pull images from a private registry and note down the name of that secret (the secret name assumed in provided configuration files is `regcred`): `kubectl create secret docker-registry regcred --docker-username=metaphactscustomers --docker-password=<your-token-from-registration> --namespace metaphactory-dev`
4. Create a secret in your cluster to access the database (the secret name assumed in provided configuration files is `credentials`): `kubectl create secret generic credentials --from-literal=repository.username=admin --from-literal=repository.password=admin --namespace metaphactory-dev`
5. Ensure that the correct secret names from the previous steps are set in `values.yaml` for parameters `imagePullSecretName:` and `credentialsSecretName:`
6. Ensure that the intended storage class is set in `values.yaml` in the `storage` part for `className:`. Use the command `kubectl get storageclass` to list available storage classes in your cluster.
7. The default configuration creates a service of type `LoadBalancer`. This can be changed to `type: ClusterIP` or `type: NodePort` in the `service` section of `values.yaml`.
8. Adjust the SSO and database configuration in `values.yaml` to work with the target environment (see below). Optionally, configure your metaphactory license (see [License Configuration](#license-configuration)); the corresponding secret must exist before installing.
9. Next start the metaphactory chart with `helm install -f values.yaml metaphactory ./charts/metaphactory/` and verify that the pod and service are running fine with `kubectl get pods` and `kubectl get service metaphactory` service should show an external IP, please note down this IP or hostname.
Please note, that Helm will create the deployment within the default namespace. To use a different namespace, rather execute `helm install metaphactory ./charts/metaphactory/ --namespace metaphactory-dev` instead.
10. Verify that the application is running by connecting to `http://<external IP>` with the external IP as retrieved during step 9.
11. Login with your SSO user. When local users are enabled (see `Configuration` below), user name and credentials can be provided in the login form available at the `/login` endpoint. The default credentials are user `admin` with password `admin`.



### Optional Setup: Enable Knowledge Extractor

[Knowledge Extractor](https://metaphactory.com) is a document-annotation service that powers the bundled Knowledge Extractor app: documents uploaded through metaphactory are annotated, and SKOS vocabularies metaphactory hands off are converted into cartridges for use by that app.

This is an optional module: disabled by default, enabled by setting `knowledgeExtractor.enabled: true` in `values.yaml`. It deploys 1 additional Pod:

The service `knowledge-extractor`  provides the Document-annotation backend service.

#### Network isolation

Knowledge Extractor is reached only by metaphactory, over its internal `ClusterIP` Service - it has no Ingress of its own and exposes no host ports.

A `ClusterIP` Service alone is reachable from any Pod in the cluster unless something actively blocks it. This chart also renders a `NetworkPolicy` (`knowledgeExtractor.networkPolicy.enabled`, `true` by default) that default-denies ingress to the Knowledge Extractor Pod except from metaphactory, on the `ocpProcApi`/`ocpMgmtApi` ports. The container's internal health port (9180, used only for its own `livenessProbe`) is deliberately left out of this allow-list - probe traffic originates from the kubelet, not from a Pod matching the allow-list selector, and is not blocked by `NetworkPolicy` on most CNIs.

**Important caveat:** `NetworkPolicy` is only enforced if your cluster's CNI plugin implements it. Calico, Cilium, and most managed-cloud CNIs (EKS, GKE, AKS) do. Plain Flannel does **not** - it silently accepts `NetworkPolicy` objects without ever enforcing them, with no error or warning. Verify your cluster's CNI supports `NetworkPolicy` before relying on this as your only isolation mechanism.

#### Enabling Knowledge Extractor

1. If you configured the [metaphactory license](#license-configuration) (`license.secretName`), that same license file is used for Knowledge Extractor and you can skip this step. Otherwise, create the required secret (`knowledge-extractor-license` by default, referenced by `knowledgeExtractor.licenseSecretName`) from your Knowledge Extractor license file, under key `ocm.lic`:
   ```sh
   kubectl create secret generic knowledge-extractor-license \
     --from-file=ocm.lic=./your-knowledge-extractor.license --namespace metaphactory-dev
   ```
2. Knowledge Extractor shares two volumes with metaphactory - `knowledgeExtractor.documentStorage` and `knowledgeExtractor.vocabularyStorage` - which are mounted by both Pods at the same time and therefore **require a ReadWriteMany-capable StorageClass** (e.g. NFS, EFS, Azure Files, CephFS). Set `storageClassName` on each accordingly. `knowledgeExtractor.cartridgeStorage`, `knowledgeExtractor.cartridgeInstallStorage` and `knowledgeExtractor.tempDocumentStorage` are exclusive to one Pod each and work with any ReadWriteOnce StorageClass (they fall back to the cluster default, or `storage.storageClass`, if left unset).
3. Set `knowledgeExtractor.enabled: true` in your values file and run `helm upgrade`/`helm install` as usual.
4. Verify: `kubectl get pods --namespace metaphactory-dev` until both `knowledge-extractor` and `metaphactory` reach `Running`/`Ready`, then browse to `https://<your-metaphactory-host>/`, open the 'Apps' menu and select 'Knowledge Extractor' and confirm the UI loads.

#### LLM relation extraction

The module is prepared for Knowledge Extraction Jobs (LLM relation extraction). The callbacks of Knowledge Extractor to metaphactory authenticate with local bearer tokens (`llmInvocationAuthenticationMechanism=bearer`), which needs the `authcLocalToken` Shiro filter. The chart does not set it: add it, together with a session-based filter such as `authc`, to `shiroAuthenticationFilter` in `config.environmentProp` (e.g. `shiroAuthenticationFilter=authcLocalToken,authcBasic,authc`; keep your SSO filters if you use them). For the remaining configuration in your instance, such as the language model, see the [Knowledge Extraction help page](https://help.metaphacts.com/resource/Help:KnowledgeExtraction).

#### Upgrading the Knowledge Extractor image

Change `knowledgeExtractor.tag` (or `knowledgeExtractor.image`) and run `helm upgrade`. Knowledge Extractor images differ in their pre-installed cartridges (e.g. the `empty` and `biomedical` variants), and the installed cartridges live on their own volume (`knowledgeExtractor.cartridgeInstallStorage`, mounted at `progs/cartridges`), which would hide a new image's cartridges. Two helpers in the Knowledge Extractor Pod take care of the volume on every Pod start:

1. The init container `knowledge-extractor-cartridges-migrate` runs before Knowledge Extractor starts:
   - On an empty volume it seeds the volume from the image.
   - If the volume already holds the image's setup version (`_generated/_version-<id>.json`), the base cartridges are the same and nothing changes. This is the case for every restart and for a new tag of the same variant.
   - Otherwise it rebuilds the volume from the new image. It keeps the higher of the two concept ID counters (`lastOcidRange.txt`) and queues every dictionary cartridge installed at runtime for reinstall. Cartridges only the previous image shipped are dropped; the new image's are activated. Cartridges in `knowledge/` are not reinstalled: metaphactory installs them per extraction job.
2. The container `knowledge-extractor-cartridges-reinstall` waits until Knowledge Extractor is healthy and installs the queued cartridges again from their ZIPs in `cartridge_storage`, in one batch. Annotation pauses during the following setup, which recompiles every installed cartridge.

Follow the migration with:
```sh
kubectl logs --namespace metaphactory-dev deployment/knowledge-extractor -c knowledge-extractor-cartridges-migrate
kubectl logs --namespace metaphactory-dev deployment/knowledge-extractor -c knowledge-extractor-cartridges-reinstall
```

**Restart metaphactory after switching between image variants.** metaphactory reads Knowledge Extractor's pre-installed cartridges only at startup. After e.g. `empty` -> `biomedical` it does not list the new base cartridges until it has been restarted:
```sh
kubectl rollout restart statefulset/metaphactory --namespace metaphactory-dev
```

The Knowledge Extractor Deployment uses the `Recreate` strategy, because the migration needs exclusive access to the volume.

Existing installations get the volume on the next `helm upgrade`, seeded from the image. Cartridges installed at runtime before that are not carried over: they still exist only in the old container. Install them again after upgrading.

##### When the migration stops

- **`no ZIP in cartridge_storage ... for runtime-installed cartridge(s)`** (in the log of the init container; the Pod stays in `Init:Error`/`Init:CrashLoopBackOff`): a cartridge installed at runtime cannot be installed again, so the migration changes nothing and Knowledge Extractor does not start. Put the ZIP back into `cartridge_storage` under `converted/`, or switch back to the previous image, and run `helm upgrade` again (or delete the Pod to re-run the init container).
- **An interrupted migration** (e.g. the node stopped) resumes on the next Pod start: the decisions are kept in `.migrate-state` in the volume until the migration is done.
- **A failed reinstall** keeps its queue (`.reinstall-pending` in the volume) and is retried on the next Pod start. Until then, annotation jobs that use those cartridges fail with `OCID ancestor manager currently not available`.

Never edit `lastOcidRange.txt` by hand, and never lower it: a lower counter assigns concept IDs again that existing annotations already use.

The two scripts live in `charts/metaphactory/files/knowledge-extractor/` and are kept identical to `metaphactory-knowledge-extractor/scripts` in the docker-compose repository.

#### Re-deploying Knowledge Extractor from scratch

To wipe Knowledge Extractor's persistent state and start over (this destroys all uploaded documents, converted cartridges, and in-transit uploads):
```sh
kubectl delete pvc --namespace metaphactory-dev \
  knowledge-extractor-document-storage \
  knowledge-extractor-vocabulary-storage \
  knowledge-extractor-cartridge-storage \
  knowledge-extractor-cartridge-install-storage \
  metaphactory-temp-document-storage-metaphactory-0
```



### Deleting the Deployment

To remove the complete setup run following commands (**Note: This will remove all persistent volumes and data as well!**)
1. Remove the metaphactory chart with `helm uninstall metaphactory` - **Note: This will destroy all metaphactory runtime data and configuration!**



### Troubleshooting

Please follow below steps before contacting our support on `support@metaphacts.com`
1. Run `kubectl describe service metaphactory` to verify the status of the service.
2. Run `kubectl describe pod metaphactory` to get details on the metaphactory pod status. The init container should be in state terminated and the actual container in state running.
3. Follow activity in the cluster with `kubectl events`
4. Pull logs on the metaphactory pod with `kubectl logs metaphactory-0`
5. You can access the container for advanced troubleshooting through `kubectl exec -it metaphactory-0 -- sh`
