# pcp-ansible
Consistent performance monitoring with the Metrics RHEL System Role

[![IMAGE ALT TEXT](http://img.youtube.com/vi/OJxx4P0KFkE/0.jpg)](https://www.youtube.com/watch?v=OJxx4P0KFkE "Implement consistent performance monitoring with the Metrics RHEL System Role")



## Prerequisites

- Ansible user with sudo access
- Password-less SSH for Ansible 

## Ansible User with `sudo` access

```bash
adduser USER_NAME
passwd USER_NAME
cat << EOF >/etc/sudoers.d/USER_NAME
$USER_NAME ALL = (root) NOPASSWD:ALL
EOF

chmod 0440 /etc/sudoers.d/USER_NAME
```
>*NOTE:* Replace USER_NAME with the new user name for the Ansible user.

Repeat the above steps on all nodes to be monitored.

## Password-less SSH for Ansible

As ansible user with `sudo` access:

```bash
ssh-keygen
ssh-copy-id USER_NAME@HOST_NAME
```
>**NOTE** Replace USER_NAME with the user name for the Ansible user. Replace HOST_NAME with the host name of the monitored node.

## Install System Roles

For RHEL:

```bash
dnf install rhel-system-roles ansible-core git
```

For Fedora:

```bash
dnf install linux-system-roles ansible-core git
```

## Clone repo

```bash
git clone https://github.com/tkagn/pcp-ansible.git
```

## Usage

**Inventory**

```bash
[servers]

[metrics_monitor]

```

**Playbook**

```bash
ansible-galaxy install -r requirements.yml
ansible-playbook metrics.yml -b
```


## References

- [Automate performance metrics collection and visualization with RHEL System Roles](https://www.redhat.com/en/blog/automate-performance-metrics-collection-and-visualization-rhel-system-roles)
- [Introduction to RHEL system roles](https://www.redhat.com/en/blog/introduction-rhel-system-roles)
- [Implement consistent performance monitoring with the Metrics RHEL System Role - Video](https://www.youtube.com/watch?v=OJxx4P0KFkE)
