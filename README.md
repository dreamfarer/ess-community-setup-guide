# How to Setup ESS Community on Hetzner Cloud
This guide walks you through setting up Element Server Suite (ESS) Community on Hetzner Cloud. By the end of this guide, you will be able to use Element to its full extent on the platform of your choice.

### What is Element?

Element is an **open-source**, **decentralized**, **end-to-end encrypted**, **cross-platform messaging** application built on the Matrix protocol. It is available natively for Windows, macOS, Linux, Android, and iOS, and also offers a web client for any browser.

Element combines many of the features we love from other messaging apps: the privacy and anonymity of Signal; servers (_called spaces_), chat and voice channels, including video and screen sharing, and fine-grained permissions similar to Discord; and polls and live-location sharing like WhatsApp.

### Target Audience

This guide is aimed at beginners and non-tech-savvy users who want a robust and **ready-to-use** solution for a small community quickly. If needed, adjusting the configuration later is straightforward and non-destructive.

### Investment
You will need approximately **$15 per month**, an account at [Hetzner](https://www.hetzner.com/), and a domain purchased from a registrar of your choice (_e.g., [Cloudflare](https://www.cloudflare.com/)_). For beginners, completing this guide is expected to take between 1–3 hours.

### Disclaimer

This guide was written in early 2026 and last updated in December 2026. Since I do not regularly set up Element, parts of it may become outdated over time. It is tailored to macOS, so you may need to slightly adjust command-line interface (CLI) operations if you are using Linux, and more significantly if you are using Windows.

The official, up-to-date documentation can be found here: [ess-helm](https://github.com/element-hq/ess-helm), [hetzner-k3s](https://github.com/vitobotta/hetzner-k3s).

### Need help?
Don't hesitate to [open](https://github.com/dreamfarer/ess-community-setup-guide/issues/new/choose) an issue on GitHub, and I will gladly try to help you.

### Want to help?

[Open](https://github.com/dreamfarer/ess-community-setup-guide/issues/new/choose) an issue on GitHub and let me know where you struggled, or fork this repository, make improvements directly, and submit a pull request.

## Prerequisites
Before following the installation instructions, you will need to complete the following:
1. Have a macOS device with [brew](https://brew.sh/) installed.
2. Create an account on [Hetzner](https://console.hetzner.com/projects) and create a new project.
3. Generate a _Read & Write_ API token by following [this](https://docs.hetzner.com/cloud/api/getting-started/generating-api-token/) guide. Instead of saving it in a file, store it in your macOS Keychain. The following command asks for the token:
    ```bash
    security add-generic-password -a "$USER" -s hcloud-ess -w
    ```
    _Anyone with this token controls your whole Hetzner project, so never paste it into a configuration file, a chat or a screenshot._
4. Buy a domain at a domain name registrar of your choice (_this guide uses [Cloudflare](https://www.cloudflare.com/)_).
5. Follow [this](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=mac) guide to create an SSH key if you don't already have one.
6. Create a free [Tailscale](https://tailscale.com/) account, install the Tailscale app on your Mac (`brew install --cask tailscale-app`) and sign in. Then make sure `tailscale status` works in your terminal; if the command is not found, enable the command-line integration in the Tailscale app's settings. Tailscale connects your Mac to your cluster through a private network, so the cluster's management ports (SSH and the Kubernetes API) can stay closed to the rest of the internet.

## Installation
First, you are going to create the configuration files needed, then you'll be setting up Kubernetes, and finally, you are going to install the Element Server Suite.

### 1. Configuration
Chose a **permanent** folder where you will store every configuration. For the entire guide, you will always work in this folder.

1. Prepare Tailscale in the [Tailscale admin console](https://login.tailscale.com/admin):
    1. Under *DNS*, enable *MagicDNS* and note your tailnet name (*e.g., tail1234.ts.net*).
    2. Under *Access controls*, open the JSON editor and define the tag your cluster's servers will carry. If the policy contains the commented-out example `// "tagOwners": {…}`, replace it with:
        ```json
        "tagOwners": {
            "tag:k8s-nodes": ["autogroup:admin"],
        },
        ```
    3. Under *Settings → Keys*, generate an auth key: turn *Reusable* on, *Ephemeral* off and *Pre-approved* on, select the tag `tag:k8s-nodes`, and choose a short expiry such as 7 days, since you only need the key during setup. Store it in your Keychain (the command asks for the key):
        ```bash
        security add-generic-password -a "$USER" -s tailscale-ess -w
        ```

    _Your servers install Tailscale and join your tailnet automatically when they are created. Once your cluster is running, you will revoke this key again (see [The Tailscale auth key](#the-tailscale-auth-key))._

2. Download [cluster.yaml](https://github.com/dreamfarer/ess-community-setup-guide/blob/main/configuration/cluster.yaml). Replace `<tailnet>` with your tailnet name from the previous step (*e.g., tail1234.ts.net*). The file contains no secrets: your Hetzner token and Tailscale key are read from your Keychain later.

    _If you wish to further configure k3s settings (e.g., adjust server location), follow [this](https://vitobotta.github.io/hetzner-k3s/Creating_a_cluster/) guide for a complete example with all options._

3. Download [hostnames.yaml](https://github.com/dreamfarer/ess-community-setup-guide/blob/main/configuration/hostnames.yaml). Replace each `<domain>` with your domain name (*e.g., example.com*).

4. Download [tls.yaml](https://github.com/dreamfarer/ess-community-setup-guide/blob/main/configuration/tls.yaml)

5. Download [mas.yaml](https://github.com/dreamfarer/ess-community-setup-guide/blob/main/configuration/mas.yaml).

6. Download [synapse.yaml](https://github.com/dreamfarer/ess-community-setup-guide/blob/main/configuration/synapse.yaml).

    _Find all available configuration options [here](https://element-hq.github.io/synapse/latest/usage/configuration/config_documentation.html), if you wish to customize Synapse._

Should you wish to use a different configuration which automatically spawns between 1–3 Kubernetes nodes exclusively responsible for heavy WebRTC (_used for video calls_), you need to replace `cluster.yaml` with [cluster](https://github.com/dreamfarer/ess-community-setup-guide/blob/main/configuration-autoscale/cluster.yaml) and download [rtc.yaml](https://github.com/dreamfarer/ess-community-setup-guide/blob/main/configuration-autoscale/rtc.yaml) additionally. (_Warning: Dependent on the workload, this will lead to additional costs of about 11\$–33\$ per month_)

### 2. Set up K3S
For this step, you'll have to open your terminal at the same directory where you have stored your configurations. Use this terminal session for the entirety of the remaining guide.

1. Install `hetzner-k3s`, `kubectl` and `helm`:
    ```bash
    brew install vitobotta/tap/hetzner_k3s
    brew install kubectl
    brew install helm
    ```

2. Load your Hetzner token and Tailscale auth key from the Keychain into this terminal session:
    ```bash
    export HCLOUD_TOKEN="$(security find-generic-password -s hcloud-ess -w)"
    export TAILSCALE_AUTH_KEY="$(security find-generic-password -s tailscale-ess -w)"
    ```
    _Both variables only live in this terminal session. Repeat these two lines whenever you run `hetzner-k3s` in a new terminal._

3. Make sure Tailscale is connected on your Mac, then create your Kubernetes cluster on Hetzner. This will take about 2–3 minutes.
    ```bash
    hetzner-k3s create --config cluster.yaml
    ```

    _If you did not adjust `masters_pool` or `worker_node_pools` in `cluster.yaml`, this action will result in created services which are billed hourely when used and sum up to about 15$ per month._

4. Once finished, set up an environment variable:
    ```bash
    export KUBECONFIG=$PWD/kubeconfig
    ```
    _Be advised that this environment variable will have to be set every time you open a new terminal session. To set it permanently, add the line above to your `~/.zshrc`, using the absolute path to your `kubeconfig` file in place of `$PWD`._

5. Verify that your Kubernetes cluster has successfully been created and is running:
    ```bash
    kubectl get nodes
    ```
    Make sure it says `Ready` under the _status_ value.

    _Your `kubeconfig` points to your server's Tailscale name (`…ts.net`), so `kubectl`, `helm` and `hetzner-k3s` only reach the cluster while Tailscale is connected on your Mac. SSH and the Kubernetes API are closed to everyone else, while your Matrix server stays reachable for everyone._

6. Revoke the Tailscale auth key in the [Tailscale admin console](https://login.tailscale.com/admin) under *Settings → Keys*. Your server stays in your tailnet. Keep the revoked key in your Keychain; see [The Tailscale auth key](#the-tailscale-auth-key) for why.

### 3. Set up DNS
Without closing your terminal, open your browser of choice.

1. Go to [Hetzner Console](https://console.hetzner.com/projects), then open your project, and finally chose *Servers* in the left-hand bar. Copy the value under *Public IP* (*e.g., 42.161.13.12*).

2. Create six DNS records of type *A*. Follow [this](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/) guide if you have bought your domain at Cloudflare. No matter of your domain name registrar, the DNS record table should ultimately look akin to this:

    | Type | Name               | IP            | Proxy status |
    |------|--------------------|---------------|--------------|
    | A    | `<domain>`         | `<Public IP>` | DNS only     |
    | A    | account.`<domain>` | `<Public IP>` | DNS only     |
    | A    | admin.`<domain>`   | `<Public IP>` | DNS only     |
    | A    | chat.`<domain>`    | `<Public IP>` | DNS only     |
    | A    | matrix.`<domain>`  | `<Public IP>` | DNS only     |
    | A    | mrtc.`<domain>`    | `<Public IP>` | DNS only     |

    *Make sure to replace `<Public IP>` with the value from Hetzner Console and `<domain>` with your domain name (e.g., example.com). Also make sure that you set the proxy status for each record to `DNS only` to avoid using a reverse proxy.*

### 4. Configure Certificates
Return to your terminal. Periodically run the following command until it returns the public IP address of your Kubernetes cluster (*replace `<domain>` with your domain name*):
```bash
dig +short A chat.<domain>
```
_It may take some time for the DNS to propagate your records. We hereby make sure that your Kubernetes cluster can be reached via your domain before continuing._

1. Install cert-manager using _Helm_:
    ```bash
    helm install \
    cert-manager oci://quay.io/jetstack/charts/cert-manager \
    --version v1.21.3 \
    --namespace cert-manager \
    --create-namespace \
    --set crds.enabled=true
    ```
   _Find the latest version of cert-manager [here](https://artifacthub.io/packages/helm/jetstack/cert-manager). Make sure it [supports](https://cert-manager.io/docs/releases/) the Kubernetes version set as `k3s_version` in `cluster.yaml`._

2. Verify that cert-manager is running:
    ```bash
    kubectl get pods -n cert-manager
    ```
   Make sure that all pods are in the `Running` state.

3. Create the Let's Encrypt issuer:
   ```bash
   kubectl apply -f - <<EOF
   apiVersion: cert-manager.io/v1
   kind: ClusterIssuer
   metadata:
     name: letsencrypt-prod
   spec:
     acme:
       server: https://acme-v02.api.letsencrypt.org/directory
       privateKeySecretRef:
         name: letsencrypt-prod-private-key
       solvers:
       - http01:
           ingress:
             class: traefik
   EOF
   ```

4. Verify that the issuer has been created:
    ```bash
    kubectl get clusterissuer letsencrypt-prod
    ```
    Make sure that the issuer is ready.

### 5. Set up Element Server Suite (ESS)
1. Create the `ess` namespace:
    ```bash
    kubectl create namespace ess
    ```

2. Install ESS using _Helm_:
    ```bash
    helm upgrade --install \
    --namespace "ess" \
    ess \
    oci://ghcr.io/element-hq/ess-helm/matrix-stack \
    -f hostnames.yaml \
    -f tls.yaml \
    -f synapse.yaml \
    -f mas.yaml \
    --wait
    ```
   _Add optional additional configuration files by appending `-f <file>` to the command. The same command is also used to update ESS after changes to configuration files._

   _If you use the autoscale-configuration, make sure to add `-f rtc.yaml` additionally to the command._

3. Create your first user:
    ```bash
    kubectl exec -n ess -it \
    deploy/ess-matrix-authentication-service \
    -- mas-cli manage register-user
    ```
   Enter your desired username, password and make this user an admin. Then select `Create user`, else the user creation fails.

4. Either download the desktop or mobile app or navigate to `https://app.<domain>`. Enjoy Element!

5. To add your friends, instead of manually creating users through the CLI, go to the admin panel at `https://admin.<domain>/registration-tokens/` and generate a registration token so your friends can sign up themselves.

## Maintenance
Before any maintenance, connect Tailscale on your Mac, open a terminal in your configuration folder and load your environment:
```bash
export KUBECONFIG=$PWD/kubeconfig
export HCLOUD_TOKEN="$(security find-generic-password -s hcloud-ess -w)"
export TAILSCALE_AUTH_KEY="$(security find-generic-password -s tailscale-ess -w)"
```

### Updating
Update the four components in the order below. Before each step, read the release notes of every version between yours and the new one: [hetzner-k3s](https://github.com/vitobotta/hetzner-k3s/releases), [cert-manager](https://cert-manager.io/docs/releases/), [ESS](https://github.com/element-hq/ess-helm/releases). To see which versions you currently run, use `hetzner-k3s --version`, `kubectl get nodes` and `helm list -A`.

1. **hetzner-k3s.** Update the tool, then apply it once to your cluster:
    ```bash
    brew upgrade hetzner_k3s
    hetzner-k3s create --config cluster.yaml
    ```
    _Running `create` on an existing cluster does not recreate it; it only brings it in line with `cluster.yaml` and the new tool version. If a new version requires a change to `cluster.yaml`, the tool or its release notes tell you._

2. **cert-manager.** Every cert-manager release supports only a [range of Kubernetes versions](https://cert-manager.io/docs/releases/), so update it before Kubernetes, and only upgrade Kubernetes to a version your cert-manager supports. Go through every minor version one by one (*e.g., 1.19 → 1.20 → 1.21*), each time with its latest patch version:
    ```bash
    helm upgrade cert-manager oci://quay.io/jetstack/charts/cert-manager \
    --version v1.21.3 \
    --namespace cert-manager \
    --reset-then-reuse-values \
    --wait
    ```
    Afterwards, make sure `kubectl get clusterissuer letsencrypt-prod` still shows `True` under *ready*.

3. **Kubernetes (k3s).** Kubernetes must also be upgraded one minor version at a time (*e.g., 1.35 → 1.36*). List the available versions with `hetzner-k3s releases` and pick the latest stable patch of the next minor version (*one without `-rc`*):
    ```bash
    hetzner-k3s upgrade --config cluster.yaml --new-k3s-version v1.36.7+k3s1
    ```
    The command asks you to type your cluster name to confirm, and updates `k3s_version` in `cluster.yaml` for you. Your Matrix server is unavailable for a few minutes while the server restarts. Run `kubectl get nodes -w` and wait until every node shows the new version and only `Ready` (*not `SchedulingDisabled`*), then press `Ctrl+C`.

    _If you use the autoscale configuration_, the cluster autoscaler's version has to match the Kubernetes minor version. Set `container_image_tag` under `addons.cluster_autoscaler` in `cluster.yaml` to the latest matching [cluster-autoscaler release](https://github.com/kubernetes/autoscaler/releases) (*e.g., `"v1.36.2"` for Kubernetes 1.36*).

    Finally, always run:
    ```bash
    hetzner-k3s create --config cluster.yaml
    ```
    _This step is essential: without it, new servers are created with the old Kubernetes version._

    Repeat this step for every minor version until you reach your target.

4. **ESS.** Re-run the [installation command](#5-set-up-element-server-suite-ess) with the new chart version added, *e.g., `--version 26.12.0`*. Without `--version`, *Helm* installs the latest version. If the release notes rename or remove settings you use in your configuration files, adjust them first.

### Troubleshooting
- **A `hcloud-cloud-controller-manager` pod stays `Pending` after `hetzner-k3s create`.** With a single server, the old and the new pod need the same ports, so the update cannot finish. Let the old pod stop first:
    ```bash
    kubectl -n kube-system patch deploy hcloud-cloud-controller-manager --type merge \
    -p '{"spec":{"strategy":{"type":"RollingUpdate","rollingUpdate":{"maxSurge":0,"maxUnavailable":1}}}}'
    ```
- **Pods with the status `Unknown` in the `system-upgrade` namespace after a Kubernetes upgrade.** These are left over from upgrade jobs whose server restarted. They are harmless and disappear with the next upgrade.
- **The RTC server is replaced during an ESS upgrade** (*autoscale configuration*). During the update, the old and the new call server briefly need more CPU than one RTC server has, so the autoscaler adds a second RTC server and removes the old one afterwards. Ongoing calls are interrupted briefly.
- **The Kubernetes upgrade gets stuck.** Follow the steps in the [hetzner-k3s documentation](https://vitobotta.github.io/hetzner-k3s/Maintenance/).
- **You cannot reach your cluster through Tailscale anymore.** Go to [Hetzner Console](https://console.hetzner.com/projects), open your project, then *Firewalls* and your cluster's firewall, and temporarily allow your current IP address for port 22 (*SSH*) and 6443 (*Kubernetes API*). Your next `hetzner-k3s create` removes these rules again.

### The Tailscale auth key
The auth key is only used when a new server joins your tailnet. Servers that already joined stay connected after the key is revoked or expires. Revoke the key once your cluster is running, because it stays stored on every server and inside the cluster: anyone who gains access there could otherwise use it to add their own devices to your tailnet.

What a revoked or expired key means for new servers:
- **New RTC servers** (*autoscale configuration*) still join your cluster and handle calls normally. They are just not part of your tailnet, so you cannot SSH into them. You rarely need to, since `kubectl` reaches them through your main server.
- **A new main server** (*e.g., when you increase `instance_count` under `masters_pool`*) needs a valid key, because hetzner-k3s connects to it through your tailnet. Generate a new key as described in [Configuration](#1-configuration), replace it in your Keychain, run `hetzner-k3s create`, and revoke the key again afterwards:
    ```bash
    security add-generic-password -U -a "$USER" -s tailscale-ess -w
    export TAILSCALE_AUTH_KEY="$(security find-generic-password -s tailscale-ess -w)"
    hetzner-k3s create --config cluster.yaml
    ```

Keep the revoked key in your Keychain: as long as Tailscale is enabled in `cluster.yaml`, hetzner-k3s only runs if `TAILSCALE_AUTH_KEY` contains a key starting with `tskey-`. It only checks the format, so a revoked key is fine.
