Welcome to the Pi-Cluster wiki!

Documenting my experience setting up a kubernetes cluster on a set of RaspberryPi 4 model Bs (4Gb)

Setting up the Pis

I'm using Debian as the OS for this, install the OS, set a root password and create a user account. Make sure they're all accessible via ssh.

As root:
apt update
apt upgrade

**Then install docker.io**

Update the apt package index and install packages to allow apt to use a repository over HTTPS:
apt install apt-transport-https
apt install ca-certificates
apt install curl
apt install gnupg
apt instal lsb-release

Add Docker’s official GPG key:
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

Use the following command to set up the stable repository:
echo "deb [arch=arm64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null

Update the apt package index:
apt update

Install docker:
apt install docker-ce
apt install docker-ce-cli
apt install containerd.io

Confirm docker is installed correctly:
docker run hello-world

