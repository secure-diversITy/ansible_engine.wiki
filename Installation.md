## Before you begin

Check and ensure you met the [requirements](https://github.com/secure-diversITy/ansible_engine/blob/README.md) first

At the moment ae (ansible_engine) is expecting a multi-ansible installation as I currently prepare the full move to ansible v2. Yea I know that this is ugly but thats how it is atm which ensures I will not break things when moving to v2 completely.

That means:

* the ansible-playbook in your default PATH is expected to be 1.9 (!!!!) (and not: 2.0) 
* for all fully tested ansible v2 tasks a different binary is expected (means 2.0)

The best way to achieve the above is installing ansible v1.9 from your linux distro repositories and ansible v2 from their official git (see topic [interim-task-until-full-ansible-v2-compatible](https://github.com/secure-diversITy/ansible_engine/wiki/Installation#interim-task-until-full-ansible-v2-compatible) )

## Basics

prepare a local directory e.g.:

~~~
mkdir -p /opt/ansible-playbooks/splunk`
~~~

download ae:

~~~
cd /opt/ansible-playbooks/splunk
git clone https://github.com/secure-diversITy/ansible_engine.git
~~~

## INTERIM task until full ansible v2 compatible

download ansible-engine git (will setup ansible v2 in a different path):

~~~
mkdir -p /opt/splunk/ansible-git
git clone https://github.com/ansible/ansible.git
git checkout stable-2.0
~~~

## ~/.bashrc

add this to the bashrc of the user who will execute **ae**:

(change AEINSTPATH if needed)

~~~
# call ansible engine
AEINSTPATH=/opt/ansible-playbooks/splunk

F_CALLAE(){
        ARGS="$@"
        #echo calling ae with $ARGS
        (cd $AEINSTPATH;./ansible_engine $ARGS)
}

alias ansible_engine="F_CALLAE $@"
~~~

## Configuration

Go on here: [Configuration](https://github.com/secure-diversITy/ansible_engine/wiki/Configuration)