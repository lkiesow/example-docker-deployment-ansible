# Ansible Scripts to Deploy Hedgedoc

This repository contains the ansible plays to configure and set up [https://hedgedoc.uni-osnabrueck.de/](https://hedgedoc.uni-osnabrueck.de/) at UOS.

## Prerequisites

To install Ansible and python dependencies, refer to [.dev_requirements.txt](.dev_requirements.txt).
For installing them in a python virtual environment, you can use the following:

```sh
# Create a virtual environment
python -m venv venv
# Activate the virtual environment
. venv/bin/activate
# Install the dependencies
pip install -r .dev_requirements.txt
```

Now, you should have ansible installed and certain dev-tools (e.g. linters for syntax checks).

You need to install the required ansible roles and collections in your local environment using `ansible-galaxy`:

```sh
ansible-galaxy install -r requirements.yml
# or
ansible-galaxy install -r requirements.yml --force
```

The [ansible.cfg](ansible.cfg) is configured, such that roles are installed in the project directory in `.roles/`.
This prevents conflicts with other installed roles on the system.

_Note_: you might need to use `ansible-galaxy install -r requirements.yml --force` to install all required roles and collections.
You can also force to reinstall roles from upstream in this way.

## Usage

The setup is defined in the playbook [deploy-hedgedoc.yml](deploy-hedgedoc.yml).

### production

To deploy Hedgedoc in the **production** setup, run:

```sh
ansible-playbook deploy-hedgedoc.yml -i hosts-production.yml
```

### testing

To apply changes to the **testing** setup, you can run:

```sh
ansible-playbook deploy-hedgedoc.yml -i hosts-testing.yml
```
