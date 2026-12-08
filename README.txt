Ansible playbooks for personal infrastructure.


INSTALL

$ python3 -m venv .env
$ source .env/bin/activate
$ pip3 install -r requirements.txt


RUN

Use master playbook to setup everything in one go.

$ ansible-playbook master.yml

Alternatively use specific playbook to setup only part of the system.

$ ansible-playbook playbooks/essential.yml
$ ansible-playbook playbooks/net.yml
$ ansible-playbook playbooks/shell.yml
$ ansible-playbook playbooks/web.yml
$ ansible-playbook playbooks/mail.yml
$ ansible-playbook playbooks/vpn.yml
$ ansible-playbook playbooks/dev.yml


UPGRADE

Upgrade all packages on Ansible managed systems.

$ ansible-playbook playbooks/sysupgrade.yml


DOTFILES

There are currently no secrets stored in dotfiles, therefore it is possible to
install dotfiles to localhost without decrypting Ansible Vault.

$ touch /tmp/ansible.cfg
$ ANSIBLE_CONFIG=/tmp/ansible.cfg \
    ansible-playbook playbooks/dotfiles.yml \
    --extra-vars "user=`whoami`"


MISC

Deploymend and configuration of miscelanious software. These playbooks depend
on packages from packages.ilvokhin.com repository. Because of that they can not
be the part of the master.yml playbook.

$ ansible-playbook misc/flatbot.yml
$ ansible-playbook misc/epgtrim.yml


ROTATE VAULT PASSWORD

$ bin/rotate-vault-password


REFERENCES

[1]: https://gitlab.archlinux.org/archlinux/infrastructure
