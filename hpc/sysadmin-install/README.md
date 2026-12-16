# Install and configuration

- https://dexidp.io/docs/connectors/
- https://confs.imirhil.fr/20170513_root66_securite-admin-sys.pdf
- https://osc.github.io/ood-documentation/latest/installation.html

```bash
# base install
apt install -y make gcc binutils build-essential zlibg1-dev ldap-utils libbz2-dev libssl-dev pkgconf
```

### Automatation

- https://forge.puppet.com/modules/osc/openondemand/readme

```bash
# Puppet server
## name in metadata.json
puppet module install osc-openondemand --modulepath=~/puppet/modules --debug

vim ~/puppet/manifest/ondemand.pp
## include class, describe provider for ldap (sssd)
vim ~/puppet/data/nodes/ondemand.cluster.site.tld
## use objects using hiera format

# Local, for testing purposes
sudo puppet apply --environment $USER --noop --debug

puppet agent -vt --server ondemand.<cluster> --environment <USER>

# OOD server
sudo puppet agent -vt --environment $USER
```

```bash
# Debug
puppet config print <environment|hiera_config|confdir|certname>

## user || sudo
puppet lookup sssd:domains_entries --environment $USER --node ondemand.<cluster> --explain
```

```bash
# Commit changes from ~/puppet symlink
sudo ln -s ~/puppet /etc/puppetlabs/code/environments/<USER>

cd /etc/puppetlabs/code/environments/production
sudo git pull $USER master
```

## All nodes 

### NFS Client (+ Munge/Slurmd, SSSD)


```bash
# Dront/Management node
apt install -y nfs-kernel-server

### Mgmt node: IF LDAP attribute binds /home to /obs partition
mkdir -p /obs
mount --bind /home /obs # or ln -sf /home /obs
exportfs -rav

for IP in X.Y.Z.188 X.Y.Z.187; do   firewall-cmd --permanent     --add-rich-rule="rule family=ipv4 source address=$IP/32 port port=2049 protocol=tcp accept"; done
``` 

```bash
## Check mount point
mountpoint /obs
findmnt --mountpoint /obs

## Check symlink
ls -ld /obs
```

```bash
# Other nodes
apt install -y nfs-common

firewall-cmd --add-port=2049/tcp --permanent

### /etc/fstab of compute node and ood frontal node
X.Y.Z.189:/home /obs nfs4 rw,vers=4.0,hard,_netdev,nofail 0 0

mount -a
```

### Network Hardening

```bash
vim /etc/sshd/config
# PermitRootLogin prohibit_password | no
# Ciphers chacha20-poly1305@openssh.com | KexAlgorithms curve25519-sha256@libssh.com 
# MACs umac128-etm@openssh.com

sysctl -w net.ipv4.conf.default.rp_filter=1
sysctl -w net.ipv4.conf.all.accept_redirects=0
sysctl -w net.ipv4.conf.all.secure_redirects=0

firewall-cmd # add only necessary ports / zone & reload
```

### Front/Mgmt node

- https://slurm.schedmd.com/quickstart_admin.html
- https://sssd.io/docs/quick-start.html#quick-start-ldap
- https://wiki.debian.org/NFSServerSetup

#### Slurm

- https://wiki.fysik.dtu.dk/Niflheim_system/Slurm_database/
- https://mariadb.com/docs/server/server-usage/backup-and-restore/mariadb-backup/mariadb-backup-overview

```bash
apt install -y libmariadb-dev libmariadb-dev-compat

### Maria
mariadb-secure-installation
mariadb -u root
# CREATE DATABASE IF NOT EXISTS slurm_acct_db;
# CREATE DATABASE IF NOT EXISTS 'slurm'@localhost' IDENTIFIED BY '<PASS>;
# GRANT ALL PRIVILEGES ON slurm_acct_db.* TO 'slurm'@localhost';
# FLUSH PRIVILEGES;
# EXIT;

### Munge
adduser --system --group --no-create-home --home /dev/null --shell /usr/sbin/nologin munge # + other nodes
useradd --system --uid 64030 --gid slurm --create-home --home-dir /var/lib/slurm --shell /usr/sbin/nologin slurn #+ other nodes

#chmod 600 for most of files
chown -R munge:munge /etc/munge /var/lib/munge/ /var/log/munge /run/munge

systemd-tmpfiles --create /etc/tmpfiles.d/munge.conf
systemctl enable munge.service # + other nodes

munge | unmunge
scp /etc/munge.key root@compute_node:/etc/munge/munge.key # + other nodes

### Slurm
### Config
./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --runstatedir=/run
echo 'export SLURM_CONF=/etc/slurm/slurm.conf' >> ~/.bashrc # + other nodes

#### Slurmdbd: --with-mysql_config=/usr/bin
firewall-cmd --add-port=6817/tcp --permanent
firewall-cmd --add-port=6819/tcp --permanent
firewall-cmd --add-port=50000-50100/tcp --permanent
#### /etc/slurmdb.conf
#### AuthTyp=auth/munge
#### DbdPort = 6819
#### SlurmUser=slurm
#### StorageType=accounting_storage/mysql
#### StorageHost=localhost,StoragePort=3306,StoragePass=<PASS>,StorageLoc=slurm_acct_db
#### PidFile=/run/slurm/slurmdb.pid
systemctl start slurmdbd

#### Slurmctld + /etc/slurm/slurm.conf
#### SrunPortRange = 50000-50100
scp /etc/slurm/slurm.conf root@compute_node:/etc/slurm/slurm.conf # + other nodes
systemctl start slurmctld
```

#### SSSD config for LDAP

```bash
# /etc/sssd/sssd.conf

sudo scp /etc/sssd/sssd.conf root@node:/etc/sssd/sssd.conf # + other nodes
systemctl enable --now sssd

sssctl config-check
sssctl domain-status <site.tld>
sssctl user-show <LDAP REMOTE USER>
getent passwd <LDAP REMOTE USER>
```

### Compute node

```bash
### Slurmd: --with-bpf ()
firewall-cmd --add-port=6818/tcp --permanent
systemctl start slurmd # + other nodes

## /etc/slurm/cluster.d/sl4nuiturm.conf
#ClusterName=
#ControlMachine=
#SlurmUSer=
#SlurmctldPort=
# Timing, Jobs Priority, Accounting, Logging options
# Compute Nodes
# Nodename=node00XX,node00[50-55],..., Procs= Sockets= CoresPerSocket= ThreadsPerCore= RealMemory= State=UNKNOWN
# PartitionName=DEFAULT Nodes=ALL Default=NO MazTime=15-0 State=UP OverSubscribe=FORCE:1 PreemptMode=suspend
# PartitionName=hi PriorityTier=2 AllowQos=cluster_hi
# PartitionName=def PriorityTier=1 AllowQos=cluster_def
# PartitionName=low PriorityTier=0 AllowQos=cluster_low, MaxTime=Infinite
```

### User node (Open On Demand)

- https://dexidp.io/docs/connectors/ldap/

```bash
apt install -y on-demand

vim /etc/ood/config/clusters.d/cluster.yml
vim /etc/ood/config/ood_portal.yml

## FW for Apache + Dex
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --zone=public --add-port=443/tcp --permanent

chmod 755 /etc/ood/config

apache2ctl configtest
/opt/ood/ood-portal-generator/sbin/update_ood_portal
systemctl restart ondemand-dex.service
systemctl reload apache2
``` 

#### Dex (OpenID connect) + LDAP

```bash
## Create OIDC secret
openssl rand -hex 32

## Create certs
sudo su
mkdir -p /etc/ssl/ood
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout /etc/ssl/ood/ood.key -out /etc/ssl/ood/ood.crt -subj "/CN=front_vm.site.tld" -addext "subjectAltName=DNS:front_vm.site.tld"
```

```yml
#### /etc/ood/config/ood_portal.yml
servername: 'vm.site.tld'
oidc_crypto_passphrase: 'SECRET'
ssl:
  - 'SSLCertificateFile "/etc/ssl/ood/ood.crt"'
  - 'SSLCertificateKeyFile "/etc/ssl/ood/ood.key"'

connectors:
	- type: ldap
	  id: ldap
	  name: LDAP
	  config:
			host: ldapsX.site.tld:636
			insecureSkipVerify: false
			bindDN: cn=Titan,ou=dsa,ou=Cluster,dc=site,dc=tld
			bindPW: 
			userSearch:
				baseDN: dc=site,dc=tld
				filter: "(objectClass=inetOrgPerson)"
				username: uid
				idAttr: uid
				emailAttr: mail
				nameAttr: cn
				preferredUsernameAttr:uid
				#filter: "(objectClass=posixAccount)"
```

#### Certificates

- https://fr.wikibooks.org/wiki/Apache/HTTPS

Here's an example with a self-signed certificate:

```bash
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout /etc/ssl/ood/ood.key -out /etc/ssl/ood/ood.crt -subj "/CN=front_vm.site.tld" -addext "subjectAltName=DNS:front_vm.site.tld"

sudo cp /etc/ssl/ood/ood.crt /usr/local/share/ca-certificates/ood.crt
sudo scp /etc/ssl/certs/ca-certificates.crt root@node:/etc/ssl/certs/ca-certificates.crt # + other nodes
sudo update-ca-certificates # same
``` 

Otherwise, use LetsEncrypt:

```bash
apt install ssl-cert certbot python3-certbot-apache
mkdir -p /etc/apache2/ssl && /usr/sbin/make-ssl-cert /usr/share/ssl-cert/ssleay.cnf /etc/apache2/ssl/apache.pem

vim /etc/apache2/sites-available/ood-portal.conf
#<VirtualHost *:80>
# ...
# 	RewriteCond %{REQUEST_URI} !^/\.well-known/acme-challenge/
# </VirtualHost>

# Either using http or dns record key
certbot certonly --apache -d <VM>.<site>.<tld>
certbot certonly --manual --preferred-challenges dns -d <VM>.<site>.<tld>
```

#### Apache Hardening

```bash
vim /etc/apache2/conf-available/security.conf
## ServerTokens Prod
## ServerSignature Off
## Options -Indexes

## Header set X-Content-Type-Options: "nosniff"
## Header set X-Frame-Options "DENY"
## Header set X-XSS-Protection "1; mode=block"
## Header set Content-Security-Policy "default-src 'none'; style-src 'self'; script-src 'self'; img-src 'self'; frame-ancestors 'self';"

a2dismod status && systemctl apache2 restart
``` 

## Add accounts on the front node

```bash
sudo su

mkdir -p /home/user
chown -R 700 /home/user
getent passwd <LDAP user>
chown uid:gid /home/user

echo -ne "export SLURM_CONF=/etc/slurm/slurm.conf" > /etc/profile.d/slurm.sh
chmod 644 /etc/profile.d/slurm.sh

sacctmgr -i add account <user> Cluster=<cluster> Parent=root
sacctmgr add <user> <user> account=<user> cluster=<cluster>
```


## Add modules on the front node

- https://spack-tutorial.readthedocs.io/en/latest/tutorial_modules.html
- https://lmod.readthedocs.io/en/latest/045_transition.html#transition-to-lmod

```bash
sudo su
echo -ne "export CLUSTER_ACCT=...\n" > /etc/profile.d/lmod.sh
echo -ne "export LMOD_ROOT=/obs/\$CLUSTER_ACCT/pkg/lmod/9.5\nsource \$LMOD_ROOT/init/bash\nexport MODULEPATH=/obs/\$CLUSTER_ACCT/pkg/lmod/9.5/modulefiles:/obs/\$CLUSTER_ACCT/spack/share/spack/lmod/linux-debian13-x86_64/Core\n\n" >> /etc/profile.d/lmod.sh
chmod 644 /etc/profile.d/lmod.sh

echo -ne ". /obs/\$CLUSTER_ACCT/spack/share/spack/setup-env.sh" > /etc/profile.d/spack.sh
chmod 644 /etc/profile.d/spack.sh
```

```bash
spack install gcc
spack config add modules:default:enable:[lmod]
spack module lmod refresh -y 

find /obs/<CLUSTER_ACCT>/spack/share/spack/lmod -type f
module use /obs/<CLUSTER_ACCT>/spack/share/spack/lmod/linux-debian13-x86_64/Core
module avail gcc
```

### Export the module list

```bash
## On Front/Mgmt node
mkdir -p /home/<CLUSTER_ACCT>/ood/modules
"$LMOD_DIR/spider" -o spider-json "$MODULEPATH" > /home/<CLUSTER_ACCT>/ood/modules/<CLUSTER>.json

sudo su
chmod 755 /home/<CLUSTER_ACCT>/ood/modules
chmod 644 /home/<CLUSTER_ACCT>/ood/modules/<cluster>.json
chmod 711 /home/<CLUSTER_ACCT>

## On User/OOD node
sudo su
echo -ne 'module_file_dir: "/home/<CLUSTER_ACCT>/ood/modules' > /etc/ood/config/ondemand.d/modules.yml
``` 

## Install graphical apps

### Configure User node (On Demand): Jupyter Plugin

- https://openondemand.connectci.org/appverse
- https://github.com/OSC/bc_osc_jupyter.git
- https://osc.github.io/ood-documentation/latest/how-tos/app-development/interactive/setup/enable-reverse-proxy.html
- [cluster.yml](./cluster.yaml)
- [jupyter - submit.yml.erb](./submit.yml.erb)

```bash
sudo su

mkdir -p /var/www/ood/apps/dev/<CLUSTER_ACCT>
cd /var/www/ood/apps/dev/<CLUSTER_ACCT>
ln -s /home/<CLUSTER_ACCT>/ondemand/dev gateway
``` 

```bash
# Install jupyter's plugin for On Demand
## ADD BATCH_CONNECT SECTION
vim /etc/ood/config/clusters.d/<CLUSTER>.yml

## clone bc_osc_jupyter in /var/www/ood/apps/sys
vim /var/www/ood/apps/sys/bc_osc_jupyter/submit.yml.erb

## Reverse Proxy: Add node redirection for jupyter
vim cat /etc/ood/config/ood_portal.yml | grep -C 2 uri
#host_regex: '[\w.-]+\.<SITE>\.<TLD>'
#node_uri: '/node'
#rnode_uri: '/rnode'

# <authentication part>

echo -ne 'OOD_SSHHOST_ALLOWLIST="<COMPUTE_NODE>.<SITE>.<TLD>"' > /etc/ood/config/apps/shell/env 

/opt/ood/ood-portal-generator/sbin/update_ood_portal 
systemctl reload apache2
```

### Configure Compute Node: VNC (Desktop for On Demand) & Jupyter

- https://leo.leung.xyz/wiki/Open_OnDemand

```bash
sudo su
apt install -y tasksel tigervnc-standalone-server tigervnc-common
apt install -y xfce4 xfce4-goodies dbus-x11 xauth x11-xserver-utils websockify

firewall-cmd --permanent --zone=public  --add-rich-rule='rule family="ipv4" source address="$IP/24" port port="20000-30000" protocol="tcp" accept'
firewall-cmd reload
```

```bash
# Install jupyter 
spack env create jupyter-min
spack -e jupyter-min add python@3.12
spack -e jupyter-min add py-jupyterlab
spack -e jupyter-min add py-ipykernel

## Inspect the dependency graph before building
spack -e jupyter-min concretize
spack -e jupyter-min spec -lI

## Install using available binary-cache packages when possible
spack -e jupyter-min install --use-cache
```

```bash
# Clean and update module list
spack find -lv
spack gc
spack module lmod refresh --delete-tree
# $LMOD_DIR -o spider
```

