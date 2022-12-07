Welcome to the examplewiki wiki!
This is a MD from one of my repositories.

- [Prerequites](#prerequites)
- [Setup MicroK8s](#setup-microk8s)
- [Remote Access (Optional)](#remote-access-optional)
- [Deploy Application](#deploy-application)
  - [Install whoami](#install-whoami)
  - [Expose Service](#expose-service)
    - [Enable Metallb](#enable-metallb)
    - [Install Traefik Ingress](#install-traefik-ingress)
- [Configure HTTPs](#configure-https)
  - [IngressRoute](#ingressroute)
- [Security](#security)
- [Redirrect to HTTPs (For every app)](#redirrect-to-https-for-every-app)

# Prerequites
- A public IP address from your internet provider, either dynamic or static.
- A domain name mapped to your static IP or dynamic DNS domain name for dynamic IP which might be able to be configured on your router to sync with the Dynamic DNS provider.
- Fresh Install of Ubuntu server or any other distro that are you are able to install snap.
- SSH has been configured for remote access on your server, preferabily passwordless authentication for added security.
- kubeclt is installed on your local machine. (Optinal, for admistering your cluster from anywhere)

# Setup MicroK8s
Install MicroK8s
```
# snap install microk8s --classic
```
Add yourself into the group microk8s, gain access to .kube caching directory, and refresh the session so group update takes effect.
```
# usermod -a -G microk8s $USER
# chown -f -R $USER ~/.kube
newgrp $USER
```

# If using NVIDIA GPUs, else skip to next sections
Install the drivers for the graphics card

```
# apt install nvidia-driver-xxx --no-install-recommends
```

# Configure Microk8s
( I think this needs to be updated since of of this might be deprecated,
it is quite an easy fix though, microk8s will tell you what is wrong)

Enable foundation addons ```dns``` and ```storage```
```
microk8s enable dns gpu metallb helm3
```

When asked for IP ranged enter:
```192.168.0.200-192.168.0.255``` (Obviously this depends on your setup)

# Remote Access (Optional)
To enable remote access to the api-server using kubectl, edit the file `/var/snap/microk8s/current/certs/csr.conf.template` on your server and add domain name and/or IP address (if static) of your server under alt_names section that reachable from the internet.
<pre>
[ alt_names ]
DNS.1 = kubernetes
DNS.2 = kubernetes.default
DNS.3 = kubernetes.default.svc
DNS.4 = kubernetes.default.svc.cluster
DNS.5 = kubernetes.default.svc.cluster.local 
<b>DNS.6 = &lt;your.dnsname.com&gt;</b>
IP.1 = 127.0.0.1
IP.2 = 10.152.183.1
IP.3 = 192.168.1.xx
IP.4 = 123.456.789.0
</pre>
Export kubeconfig to file.
```
microk8s config > ~/admin.conf
```
On your local machine, copy the kubeconfig file from the server to your machine. Make sure this file is secured and be able to be read only by the right people, this is your passport to your cluster since it contains your TLS certificate and therefore your authentication.
```
scp <username>@<hostname>:~/admin.conf ~
```
Edit the admin.conf file and update clusters.cluster.server by replacing the IP and port with your domain name or public IP (if static). It is recommended to use the port other than 16443 for better security and then configure your router to forward the specified port to your server’s port 16443.
<pre>
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: ***
    <b>server: https://&lt;your.dnsname.com&gt;:&lt;16443&gt;</b>
  name: microk8s-cluster
contexts:
- context:
    cluster: microk8s-cluster
    user: admin
  name: microk8s
current-context: microk8s
kind: Config
preferences: {}
users:
- name: admin
  user:
    token: ***
</pre>
Test the connection (add export command to your the initialization script for your interactive shell script)
```
echo 'export KUBECONFIG=~/admin.conf' >> ~/.bashrc
source ~/.bashrc
```

## Install kubectl on local machine

```
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl

sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg

echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubectl
```

## Test connection to the Kubernetes API
```
kubectl get nodes
```

# Install Traefik Ingress
On your server, enable traefik ingress controller for external access.
Change the email address in values.yaml
```
microk8s helm3 repo add traefik https://helm.traefik.io/traefik
microk8s helm3 repo update
microk8s kubectl create namespace traefik
microk8s helm3 install traefik traefik/traefik -n traefik --values values.yml
```
Check component and you should see the traefik service is exposed via LoadBalancer on both port 80 and 443, by default.
```
microk8s kubectl get service -n traefik
```
Configure your modem router to forward port 80 and 443 to your LoadBalancer IP address.

# Deploy Application
## Install whoami
```
kubectl create ns whoami
kubectl apply -f installation/whoami -n whoami
```

# Security
```
kubectl apply -f installation/security
```
