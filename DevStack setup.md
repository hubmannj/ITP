# Documentation for DevStack setup

This documentation describes how to set up a **multi-node DevStack environment** with one **controller node** and one **compute node**, both running **Ubuntu Server**.
> Reference: [OpenStack DevStack Multinode Guide](https://docs.openstack.org/devstack/latest/guides/multinode-lab.html)

Each command below is marked according to where it should be executed:
-  **Control Node**
-  **Compute Node**
-  **Both Nodes**

---


### Both nodes

Update both VM´s and install git to clone the DevStack.
````bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git sudo net-tools curl vim
````

In the next step, create two users on both machines. DevStack should not run as root, so the stack user is used.

````bash
sudo useradd -s /bin/bash -d /opt/stack -m stack
sudo chmod +x /opt/stack
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
sudo su - stack
````

### Control node

To provide a passwordless ssh connection from the control node to the compute node, generate a private-public key setup.

````bash
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub
````

### Control node

Open the sshd_config on the compute node.

````bash
sudo nano /etc/ssh/sshd_config
````
Paste this at the end of the file and safe the config.

````bash
PermitRootLogin yes
PasswordAuthentication yes
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys

````

After saving, restart the ssh service.

````bash
sudo systemctl restart ssh
````

Create a directory and file to save the generated public key on the compute node.
````bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
````

Open the authorized_keys file and paste the key into it.
````bash
nano ~/.ssh/authorized_keys
````


### Control node

After saving, test the connection from the control node to the compute node.

````bash
ssh stack@[compute node IP]
````

## Clone DevStack

### Both nodes

Run the following command on both machines.

````bash
cd /opt/stack
git clone https://opendev.org/openstack/devstack
cd devstack
````

### Control node

Now, create a local.conf file in the devstack directory.

````bash
nano local.conf
````
Paste the content below in the file. Be sure to change the HOST_IP to the control node IP and change the FLOATING_RANGE to the Octets used in the network.

````bash
[[local|localrc]]
HOST_IP=[control node IP]
FIXED_RANGE=10.4.128.0/20
FLOATING_RANGE=[Intern-network].128/25
LOGFILE=/opt/stack/logs/stack.sh.log

ADMIN_PASSWORD=labstack
DATABASE_PASSWORD=supersecret
RABBIT_PASSWORD=supersecret
SERVICE_PASSWORD=supersecret
````

### Compute node

As before, create a local.conf file and paste the content below. As before, change the IP addresses. 

````bash
[[local|localrc]]

HOST_IP=[compute node IP]
SERVICE_HOST=[control node IP]


FIXED_RANGE=10.4.128.0/20
FLOATING_RANGE=[Intern-network].128/25

ADMIN_PASSWORD=labstack
DATABASE_PASSWORD=supersecret
RABBIT_PASSWORD=supersecret
SERVICE_PASSWORD=supersecret


ENABLED_SERVICES=n-cpu,placement-client,q-ovn-metadata-agent,ovn-controller,ovs-vswitchd,ovsdb-server


NOVA_VNC_ENABLED=True
NOVNCPROXY_URL="http://$SERVICE_HOST:6080/vnc_lite.html"
VNCSERVER_LISTEN=$HOST_IP
VNCSERVER_PROXYCLIENT_ADDRESS=$VNCSERVER_LISTEN

LOGFILE=/opt/stack/logs/stack.sh.log

````

### Both nodes

Since every application create logs, grant the stack user access to the files.

````bash
sudo mkdir -p /opt/stack/logs
sudo chown -R stack:stack /opt/stack
````

### Control node

Start the DevStack on the control node. Wait until it´s finished, before starting it on the compute node. Otherwise the environment won´t work.
This may take up to 30 minutes.

````bash
cd /opt/stack/devstack
./stack.sh
````bash

Take a look to the output after it finsihed.

````bash
This is your host IP address: [control node IP]
This is your host IPv6 address: ::1
Horizon is now available at http://[control node IP]/dashboard
Keystone is serving at http://[control node IP]/identity/
The default users are: admin and demo
The password: labstack

Services are running under systemd unit files.
For more information see:
https://docs.openstack.org/devstack/latest/systemd.html

DevStack Version: 2026.1
Change: 40142e880ba6f4610798758a2f359b644c83d2ad Merge "Cap stable/2025.2 network, swift, volume api_extensions for tempest" 2025-10-20 16:08:26 +0000
OS Version: Ubuntu 24.04 noble

````

### Compute node

After the control node installation is finished, start the compute node.

````bash
./stack.sh
````

The output should look like this.

````bash
This is your host IP address: [compute node IP]
This is your host IPv6 address: ::1

Services are running under systemd unit files.
For more information see:
https://docs.openstack.org/devstack/latest/systemd.html

DevStack Version: 2026.1
Change: 40142e880ba6f4610798758a2f359b644c83d2ad Merge "Cap stable/2025.2 network, swift, volume api_extensions for tempest" 2025-10-20 16:08:26 +0000
OS Version: Ubuntu 24.04 noble

````

### Control node

If everything was successful, run this command to show the compute node on the controller.

````bash
source openrc admin admin
openstack compute service list
````

Accessing the GUI with the controler IP will also show the compute node.
