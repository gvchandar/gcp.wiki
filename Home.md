##### Install  and configre GCP SDK 

```sh
sudo tee -a /etc/yum.repos.d/google-cloud-sdk.repo << EOM
[google-cloud-sdk]
name=Google Cloud SDK
baseurl=https://packages.cloud.google.com/yum/repos/cloud-sdk-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
       https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOM

yum install google-cloud-sdk
gcloud init
```
##### Set default compute zone  
```sh
gcloud compute zones list
gcloud config set compute/zone europe-west2-a
gcloud config list
```

##### Create K8S Cluster
```sh
gcloud container clusters create \
--machine-type n1-standard-1 \
--num-nodes 1 \
--zone europe-west2-a \
--cluster-version latest \
demo
```

##### Install tools/utilities
```sh
yum install -y kubectl mlocate nc
```
