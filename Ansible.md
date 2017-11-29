* https://github.com/ansible/ansible
* https://ansible.com
* https://stackoverflow.com/questions/18900236/run-command-on-the-ansible-host
* [Setting up development machines: Ansible edition](https://beberlei.de/2013/11/19/setting_up_development_machines_ansible_edition.html)

* [利用Ansible将开发环境纳入版本管理](http://yunlzheng.github.io/2014/08/08/vagrant-with-ansible/)
* [使用 Ansible 高效交付 Docker 容器](https://www.ibm.com/developerworks/cn/cloud/library/cl-provision-docker-containers-ansible/index.html)

# localhost

* [Testing Ansible playbooks on localhost](https://medium.com/xeneta/testing-ansible-playbooks-on-localhost-58f9fddc4f8b)
* [Running ansible playbook in localhost](http://ansible.pickle.io/post/86598332429/running-ansible-playbook-in-localhost)

# sudo
* [Specify sudo password for Ansible](https://stackoverflow.com/questions/21870083/specify-sudo-password-for-ansible)
* [ansible - “sudo: a password is required\r\n”](https://stackoverflow.com/questions/39197844/ansible-sudo-a-password-is-required-r-n)

# config
* [ansible小结（四）ansible.cfg与默认配置](http://ju.outofmemory.cn/entry/144343)
## `with_items`
* [ansible with_items single or multiple module call](https://serverfault.com/questions/830382/ansible-with-items-single-or-multiple-module-call)
* [Ansible shell and with_items](https://stackoverflow.com/questions/39787609/ansible-shell-and-with-items/39789117#39789117)

# APT
* http://docs.ansible.com/ansible/apt_module.html
* http://docs.ansible.com/ansible/apt_repository_module.html
* [Introduction to Ansible APT Package and Repository](http://www.mydailytutorials.com/introduction-ansible-apt-package-repository/)
* [How to install a list of packages with Ansible](http://www.randomhacks.co.uk/how-to-install-a-list-of-packages-with-ansible/)
* https://stackoverflow.com/questions/41535838/how-to-run-apt-update-and-upgrade-via-ansible-shell

# Multiple commands
```
- command: "{{ item }} chdir=/src/package/"
  with_items:
  - ./configure
  - /usr/bin/make
  - /usr/bin/make install 
```

```
key: |
  This text
  has multiple
  lines
```

* https://stackoverflow.com/questions/24851575/ansible-how-to-pass-multiple-commands
* https://stackoverflow.com/questions/40230184/how-to-do-multiline-shell-script-in-ansible

# copy
```
- copy:
    src: "{{ role_path }}/files/foo.conf"
    dest: /etc/foo.conf
```

```
- name: Your copy task
  copy: src={{ item.src }} dest={{ item.dest }}
  with_items:
    - { src: 'containerizers', dest: '/etc/mesos/containerizers' }
    - { src: 'another_file', dest: '/etc/somewhere' }
    - { src: 'dynamic', dest: '{{ var_path }}' }
  # more files here
```

* http://docs.ansible.com/ansible/copy_module.html
* [How to Copy Files and Directories in Ansible Using Copy and Fetch Modules](http://www.mydailytutorials.com/how-to-copy-files-and-directories-in-ansible-using-copy-and-fetch-modules/)
* [How to copy files with ansible relatively to the role?](https://stackoverflow.com/questions/35487756/how-to-copy-files-with-ansible-relatively-to-the-role)
* [Copy multiple files with Ansible](https://stackoverflow.com/questions/36696952/copy-multiple-files-with-ansible)

# `run_once`
* http://docs.ansible.com/ansible/playbooks_delegation.html#run-once
* https://stackoverflow.com/questions/22070232/how-to-get-an-ansible-check-to-run-only-once-in-a-playbook

# Condition
* http://docs.ansible.com/ansible/playbooks_conditionals.html
## Check file/dir stat
```
tasks:
  - name: Check that the somefile.conf exists
    stat:
      path: /etc/file.txt
    register: stat_result

  - name: Create the file, if it doesnt exist already
    file:
      path: /etc/file.txt
      state: touch
    when: stat_result.stat.exists == False
```

* http://docs.ansible.com/ansible/stat_module.html
* https://stackoverflow.com/questions/35021384/how-can-i-run-a-ansible-task-only-if-a-file-or-directory-does-not-exist
* https://stackoverflow.com/questions/35654286/how-check-a-file-exists-in-ansible
* [Ansible - Only if a file exists or does not exist](https://raymii.org/s/tutorials/Ansible_-_Only_if_a_file_exists_or_does_not_exist.html)
## Multiple conditions
* https://stackoverflow.com/questions/33857134/checking-for-multiple-conditions-using-when-on-single-task-in-ansible
## Check process
```
- name: Check if Apache is running
  shell: ps aux | grep apache2 | grep -v grep
  ignore_errors: yes
  changed_when: false
  register: service_apache_status

- name: Report status of Apache
  fail:
    msg: |
      Service apache2 is not running.
      Return code from `grep`:
      {{ service_apache_status.rc }}
  when: service_apache_status.rc != 0
```
* https://superuser.com/questions/1084129/ansible-task-to-confirm-if-a-process-is-running
* https://serverfault.com/questions/736820/ansible-playbook-ensure-a-process-is-running-on-any-one-node-of-a-cluster

# user
* [Running Ansible task as a specific user](https://serverfault.com/questions/662443/running-ansible-task-as-a-specific-user)
* [How to switch a user per task or set of tasks?](https://stackoverflow.com/questions/21344777/how-to-switch-a-user-per-task-or-set-of-tasks)

# Examples
* https://github.com/ansible/ansible-examples
* https://github.com/geerlingguy/ansible-vagrant-examples
* https://github.com/yukimemi/ansible-playbook

# docker
* [使用 Ansible Container 构建和测试应用程序](https://zhuanlan.zhihu.com/p/31205204)

# Trouble-shooting
## Failed to connect to the host via ssh
```
# wrong
# 172.17.0.2 ansible_connection=ssh ansible_port=32768 ansible_ssh_pass=pass ansible_ssh_user=root
# correct
localhost:32768 ansible_connection=ssh ansible_ssh_pass=pass ansible_user=root
```
* https://stackoverflow.com/questions/37213551/ansible-ssh-connection-fail
* http://docs.ansible.com/ansible/intro_inventory.html