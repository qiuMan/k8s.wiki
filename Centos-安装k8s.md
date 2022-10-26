Welcome to the k8s wiki! 
# 环境准备
环境 \
软件：虚拟机 \
网络环境： net链接 
操作系统：centos
## 关闭防火墙
systemctl stop firewalld \
systemctl disable firewalld

## 关闭selinux
sed -i 's/enforcing/disabled/' /etc/selinux/config  # 永久 \
setenforce 0  # 临时

## 关闭swap
swapoff -a  # 临时 \
sed -ri 's/.*swap.*/#&/' /etc/fstab    # 永久 


##机器三台 
# 在master添加hosts
cat >> /etc/hosts << EOF
192.168.62.130 k8s-master
192.168.62.131 k8s-node1
192.168.62.132 k8s-node2
EOF

## 组件构成 
master: kube-apiserver scheduler controller-manager etcd \
node: kubelet kube-proxy

## 在master添加hosts 
cat >> /etc/hosts << EOF \
192.168.31.61 k8s-master \
192.168.31.62 k8s-node1 \
192.168.31.63 k8s-node2 \
EOF \
sysctl --system //设置生效


## 将桥接的IPv4流量传递到iptables的链
cat > /etc/sysctl.d/kubernetes.conf <<EOF \
net.bridge.bridge-nf-call-iptables=1 \
net.bridge.bridge-nf-call-ip6tables=1 \
net.ipv4.ip_forward=1 \
vm.swappiness=0 \
vm.overcommit_memory=1 \
vm.panic_on_oom=0 \
fs.inotify.max_user_watches=89100 \
EOF 

## 注意配置docker的驱动为systemd 
** 不然后面的节点会加入失败 \
cat > /etc/docker/daemon.json << EOF \
{ \
  "registry-mirrors": ["https://b9pmyelo.mirror.aliyuncs.com"], \
 "exec-opts":["native.cgroupdriver=systemd"] \
} \
EOF

## 设置kubernetes源
cat > /etc/yum.repos.d/kubernetes.repo << EOF \
[kubernetes] \
name=Kubernetes \
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64 \
enabled=1 \
gpgcheck=0 \
repo_gpgcheck=0 \
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg \
EOF

##时间同步
yum install ntpdate -y \
ntpdate time.windows.com 

## 安装客户端
yum install -y kubectl-1.19.0 kubeadm-1.19.0 kebelet-1.19.0 \
systemctl enable kubelet


## 部署Kubernetes Master
kubeadm init \
  --apiserver-advertise-address=192.168.62.130 \
  --image-repository registry.aliyuncs.com/google_containers \
  --kubernetes-version v1.19.0 \
  --service-cidr=10.96.0.0/12 \
  --pod-network-cidr=10.244.0.0/16 \
  --ignore-preflight-errors=all

### 安装完成后
mkdir -p $HOME/.kube \
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config \
sudo chown $(id -u):$(id -g) $HOME/.kube/config 

###  查看启动的容器
get pods -n kube-system
