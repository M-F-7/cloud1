sudo ansible all -i hosts.ini -m ping
ansible-playbook -i hosts.ini deploy.yml --check