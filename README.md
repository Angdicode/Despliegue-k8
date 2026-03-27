# 🚀 Despliegue de un Clúster de Kubernetes con kubeadm

> Implementación de un clúster funcional de Kubernetes en entorno virtualizado con Rocky Linux 9 sobre VirtualBox, administrado remotamente desde un servidor Bastión.

---

## 📋 Tabla de Contenidos

- [Arquitectura](#arquitectura)
- [Requisitos Previos](#requisitos-previos)
- [Fase 1 - Configuración del Bastión](#fase-1---configuración-del-bastión)
- [Fase 2 - Preparación de los Nodos](#fase-2---preparación-de-los-nodos)
- [Fase 3 - Inicialización del Clúster](#fase-3---inicialización-del-clúster)
- [Fase 4 - Validación y Pruebas](#fase-4---validación-y-pruebas)

---

## 🏗️ Arquitectura

```
                    Internet / NAT (10.0.2.0/24)
                            │
                     ┌──────┴──────┐
                     │   Bastión   │
                     │ DHCP · DNS  │
                     │  kubectl    │
                     │ Host-Only:  │
                     │192.168.56.10│
                     │  eth2 MAC:  │
                     │08:00:27:    │
                     │  bb:00:01   │
                     └──────┬──────┘
                            │
            Red Host-Only — 192.168.56.0/24
           ┌────────────────┴────────────────┐
           │                                 │
    ┌──────┴──────┐                  ┌───────┴─────┐
    │   Master    │   kubeadm join   │   Worker    │
    │Control Plane│◄────────────────►│  Workloads  │
    │  2vCPU 2GB  │                  │  1vCPU 2GB  │
    │192.168.56.11│                  │192.168.56.12│
    └─────────────┘                  └─────────────┘
```
---

## ✅ Requisitos Previos

- VirtualBox instalado en el host
- Vagrant instalado en el host
- Al menos 6 GB de RAM libre
- Al menos 30 GB de espacio en disco

---

## Fase 1 - Configuración del Bastión

### 1.1 Configurar IP estática en eth2 (red interna)

```bash
sudo nmcli connection show

sudo nmcli con mod "System eth2" \
  ipv4.addresses 192.168.100.1/24 \
  ipv4.method manual \
  ipv4.never-default yes

sudo nmcli con up "System eth2"

# Verificar
ip addr show eth2
# Debe mostrar: inet 192.168.100.1/24
```

### 1.2 Instalar y configurar servidor DHCP

```bash
sudo dnf install dhcp-server -y
```

Configurar `/etc/dhcp/dhcpd.conf`:

```bash
sudo tee /etc/dhcp/dhcpd.conf << 'EOF'
default-lease-time 2592000;
max-lease-time 3888000;
authoritative;

subnet 192.168.100.0 netmask 255.255.255.0 {
    range 192.168.100.20 192.168.100.100;
    option routers             192.168.100.1;
    option subnet-mask         255.255.255.0;
    option domain-name-servers 192.168.100.1;
    option domain-name         "cluster.local";

    # Reservación fija para el Master (MAC de eth2)
    host k8s-master {
        hardware ethernet 08:00:27:bb:00:02;
        fixed-address 192.168.100.10;
    }

    # Reservación fija para el Worker (MAC de eth2)
    host k8s-worker {
        hardware ethernet 08:00:27:bb:00:03;
        fixed-address 192.168.100.11;
    }
}
EOF
```

Indicar interfaz e iniciar el servicio:

```bash
sudo bash -c 'echo DHCPDARGS=eth2 > /etc/sysconfig/dhcpd'
sudo systemctl enable --now dhcpd
sudo systemctl status dhcpd
```

### 1.3 Instalar y configurar servidor DNS (BIND)

```bash
sudo dnf install bind bind-utils -y
```

Configurar `/etc/named.conf`:

```
//
// named.conf
//

options {
        listen-on port 53 { 127.0.0.1; 192.168.100.1; };
        listen-on-v6 port 53 { ::1; };
        directory               "/var/named";
        dump-file               "/var/named/data/cache_dump.db";
        statistics-file         "/var/named/data/named_stats.txt";
        memstatistics-file      "/var/named/data/named_mem_stats.txt";
        secroots-file           "/var/named/data/named.secroots";
        recursing-file          "/var/named/data/named.recursing";
        allow-query             { localhost; 192.168.100.0/24; };
        allow-recursion         { localhost; 192.168.100.0/24; };
        forwarders              { 8.8.8.8; 8.8.4.4; };
        forward                 only;
        recursion               yes;
        dnssec-validation       no;
        managed-keys-directory  "/var/named/dynamic";
        geoip-directory         "/usr/share/GeoIP";
        pid-file                "/run/named/named.pid";
        session-keyfile         "/run/named/session.key";
        include                 "/etc/crypto-policies/back-ends/bind.config";
};

logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

zone "." IN {
        type hint;
        file "named.ca";
};

zone "cluster.local" IN {
        type   master;
        file   "cluster.local.zone";
};

zone "100.168.192.in-addr.arpa" IN {
        type   master;
        file   "cluster.local.rev";
};

include "/etc/named.rfc1912.zones";
include "/etc/named.root.key";
```

Crear zona directa `/var/named/cluster.local.zone`:

```bash
sudo tee /var/named/cluster.local.zone << 'EOF'
$TTL 86400
@   IN  SOA bastion.cluster.local. admin.cluster.local. (
            2026032601  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400 )     ; Minimum TTL

@       IN  NS  bastion.cluster.local.

bastion IN  A   192.168.100.1
master  IN  A   192.168.100.10
worker  IN  A   192.168.100.11
EOF
```

Crear zona inversa `/var/named/cluster.local.rev`:

```bash
sudo tee /var/named/cluster.local.rev << 'EOF'
$TTL 86400
@   IN  SOA bastion.cluster.local. admin.cluster.local. (
            2026032601  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400 )     ; Minimum TTL

@   IN  NS  bastion.cluster.local.

1   IN  PTR bastion.cluster.local.
10  IN  PTR master.cluster.local.
11  IN  PTR worker.cluster.local.
EOF
```

Aplicar permisos e iniciar:

```bash
sudo chown named:named /var/named/cluster.local.zone
sudo chown named:named /var/named/cluster.local.rev

# Verificar sintaxis
sudo named-checkconf
sudo named-checkzone cluster.local /var/named/cluster.local.zone
sudo named-checkzone 100.168.192.in-addr.arpa /var/named/cluster.local.rev

sudo systemctl enable --now named
sudo systemctl status named

# Abrir puerto en firewall
sudo firewall-cmd --add-service=dns --permanent
sudo firewall-cmd --reload
```

---

## Fase 2 - Preparación de los Nodos

> ⚠️ Ejecutar en **master** y **worker** salvo que se indique lo contrario.

### 2.1 Configurar hostnames

```bash
# En master
sudo hostnamectl set-hostname master

# En worker
sudo hostnamectl set-hostname worker
```

### 2.2 Desactivar Swap (obligatorio)

```bash
# Desactivar inmediatamente
sudo swapoff -a

# Hacer persistente comentando en fstab
sudo sed -i '/swap/s/^/#/' /etc/fstab

# Verificar — Swap debe mostrar 0B
free -h
```

### 2.3 SELinux en modo permisivo (obligatorio)

```bash
# Cambiar inmediatamente
sudo setenforce 0

# Hacer persistente
sudo sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config

# Verificar
getenforce
# Debe mostrar: Permissive
```

### 2.4 Módulos del kernel

```bash
# Cargar módulos inmediatamente
sudo modprobe overlay
sudo modprobe br_netfilter

# Hacer persistentes al reinicio
sudo tee /etc/modules-load.d/k8s.conf << 'EOF'
overlay
br_netfilter
EOF

# Verificar
lsmod | grep -E "overlay|br_netfilter"
```

### 2.5 Parámetros sysctl

```bash
sudo tee /etc/sysctl.d/k8s.conf << 'EOF'
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Aplicar sin reiniciar
sudo sysctl --system

# Verificar
sysctl net.ipv4.ip_forward
sysctl net.bridge.bridge-nf-call-iptables
```

### 2.6 Configurar Firewall

**En el Master (Control Plane):**

```bash
sudo firewall-cmd --permanent --add-port=6443/tcp
sudo firewall-cmd --permanent --add-port=2379-2380/tcp
sudo firewall-cmd --permanent --add-port=10250/tcp
sudo firewall-cmd --permanent --add-port=10251/tcp
sudo firewall-cmd --permanent --add-port=10252/tcp
sudo firewall-cmd --permanent --add-port=10257/tcp
sudo firewall-cmd --permanent --add-port=10259/tcp
sudo firewall-cmd --reload
```

**En el Worker:**

```bash
sudo firewall-cmd --permanent --add-port=10250/tcp
sudo firewall-cmd --permanent --add-port=30000-32767/tcp
sudo firewall-cmd --reload
```

**En ambos (Flannel CNI):**

```bash
sudo firewall-cmd --permanent --add-port=8472/udp
sudo firewall-cmd --permanent --add-masquerade
sudo firewall-cmd --reload
```

### 2.7 Instalar containerd

```bash
# Repositorio de Docker
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Instalar
sudo dnf install containerd.io -y

# Generar configuración por defecto
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml

# Habilitar SystemdCgroup (CRÍTICO)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Verificar
grep SystemdCgroup /etc/containerd/config.toml
# Debe mostrar: SystemdCgroup = true

sudo systemctl enable --now containerd
sudo systemctl status containerd
```

### 2.8 Instalar kubeadm, kubelet y kubectl

```bash
sudo tee /etc/yum.repos.d/kubernetes.repo << 'EOF'
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/repodata/repomd.xml.key
EOF

sudo dnf install kubeadm kubelet kubectl -y

sudo systemctl enable --now kubelet

# Verificar versiones
kubeadm version
kubelet --version
kubectl version --client
containerd --version
```

---

## Fase 3 - Inicialización del Clúster

### 3.1 Inicializar el Master

```bash
sudo kubeadm init \
  --apiserver-advertise-address=192.168.56.11 \
  --pod-network-cidr=10.244.0.0/16 \
  --node-name=master
```

> Se usa `192.168.56.11` (Host-Only) como IP del API Server ya que es la interfaz accesible desde el bastión y el worker.

Configurar kubectl en el master:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 3.2 Instalar plugin de red CNI (Flannel)

```bash
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

# Verificar que Flannel está corriendo
kubectl get pods -n kube-flannel
```

### 3.3 Unir el Worker al clúster

El comando `kubeadm init` genera el token al finalizar. Ejecutar en el **worker**:

```bash
sudo kubeadm join 192.168.56.11:6443 --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH>
```

Si el token expiró (duran 24h), generar uno nuevo desde el master:

```bash
kubeadm token create --print-join-command
```

### 3.4 Exportar kubeconfig al Bastión (administración remota)

En el **master**, copiar el archivo a una ruta accesible:

```bash
sudo cp /etc/kubernetes/admin.conf /home/vagrant/admin.conf
sudo chmod 644 /home/vagrant/admin.conf
```

En el **bastión**, instalar kubectl y copiar el kubeconfig:

```bash
# Instalar kubectl
sudo tee /etc/yum.repos.d/kubernetes.repo << 'EOF'
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/repodata/repomd.xml.key
EOF

sudo dnf install kubectl -y

# Copiar kubeconfig
mkdir -p $HOME/.kube
scp vagrant@192.168.56.11:/home/vagrant/admin.conf $HOME/.kube/config

# Verificar acceso remoto
kubectl get nodes
```

---

## Fase 4 - Validación y Pruebas

> Todos los comandos desde el **bastión**.

### 4.1 Verificar estado del clúster

```bash
kubectl get nodes
```

Resultado esperado:

```
NAME     STATUS   ROLES           AGE   VERSION
master   Ready    control-plane   Xm    v1.29.15
worker   Ready    <none>          Xm    v1.29.15
```

```bash
kubectl get pods -n kube-system
```

Todos los pods deben estar en estado `Running`.

### 4.2 Desplegar Nginx en el Worker

```bash
kubectl create deployment nginx --image=nginx

# Verificar que el pod está programado en el worker
kubectl get pods -o wide
```

### 4.3 Exponer con NodePort

```bash
kubectl expose deployment nginx --type=NodePort --port=80

# Ver el puerto asignado (30000-32767)
kubectl get svc nginx
```

### 4.4 Validar desde el Bastión

```bash
# Apuntar a la IP del worker y al puerto NodePort asignado
curl http://192.168.56.12:<NODEPORT>
```

Resultado esperado: página HTML de bienvenida de Nginx.

### 4.5 Probar CoreDNS (resolución interna)

```bash
kubectl run test-dns --image=busybox:1.28 --rm -it --restart=Never -- nslookup kubernetes.default
```

Resultado esperado:

```
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      kubernetes.default
Address 1: 10.96.0.1 kubernetes.default.svc.cluster.local
```

Verificar pods de CoreDNS:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
# Ambos pods deben estar Running

kubectl logs -n kube-system -l k8s-app=kube-dns
```

---

## 📊 Resumen de Validación Final

| Prueba | Comando | Resultado esperado |
|--------|---------|-------------------|
| Nodos Ready | `kubectl get nodes` | master y worker en `Ready` |
| Pods sistema | `kubectl get pods -n kube-system` | Todos en `Running` |
| Flannel CNI | `kubectl get pods -n kube-flannel` | 2 pods en `Running` |
| Nginx en worker | `kubectl get pods -o wide` | Pod en nodo `worker` |
| NodePort | `curl http://192.168.56.12:<PORT>` | HTML de Nginx |
| CoreDNS | `nslookup kubernetes.default` | IP `10.96.0.1` |

---

## 🔧 Comandos Útiles

```bash
# Ver todos los recursos del clúster
kubectl get all -A

# Describir un nodo
kubectl describe node master
kubectl describe node worker

# Ver logs de un pod
kubectl logs <nombre-pod>

# Regenerar token de join (expira en 24h)
kubeadm token create --print-join-command

# Ver leases DHCP
cat /var/lib/dhcpd/dhcpd.leases
```

---

## 📚 Referencias

- [Documentación oficial kubeadm](https://kubernetes.io/docs/reference/setup-tools/kubeadm/)
- [Documentación kubectl](https://kubernetes.io/docs/reference/kubectl/)
- [DHCP en Rocky Linux](https://ciq.com/blog/how-to-install-and-configure-a-dhcp-server-on-rocky-linux/)
- [IP estática en Linux](https://h4ckseed.wordpress.com/2023/09/08/configurar-direccion-ip-estatica-en-gnu-linux/)
- [SELinux modo permisivo - Red Hat](https://docs.redhat.com/es/documentation/red_hat_enterprise_linux/8/html/using_selinux/changing-to-permissive-mode_changing-selinux-states-and-modes)
- [Firewalld en Rocky Linux](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-rocky-linux-8)
