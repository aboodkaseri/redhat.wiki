---
- hosts: batch1
  become: yes
  tasks:
   - name: Clean package cache [Ubuntu]
     apt:
       autoclean: yes
     when: ansible_distribution == 'Ubuntu'

   - name: Check the number of installed kernels
     shell: dpkg --list | grep linux-image | wc -l
     register: kernel_count
     when: ansible_distribution == 'Ubuntu'

   - name: Purge old kernels if count exceeds 3
     apt:
       name: linux-image-*  # This pattern will match kernel packages
       state: absent
     when:
        - ansible_distribution == 'Ubuntu'
        - kernel_count.stdout | int > 3
     ignore_errors: yes  # Ignore errors if there are no old kernels to remove

   - name: Run apt autoremove to clean up dependencies
     apt:
       autoremove: yes
     when: ansible_distribution == 'Ubuntu'

   - name: Update Cache - Ubuntu
     apt:
       update_cache: true
     when: ansible_distribution == 'Ubuntu'

   - name: Patch servers - Ubuntu
     apt:
       name: "*"
       state: latest
     when: ansible_distribution == 'Ubuntu'
     register: dpkg_output

   - name: Print and log updated output - Ubuntu
     debug:
       var: dpkg_output.changes.updated
     when: ansible_distribution == 'Ubuntu'

   - name: Clean yum cache [RHEL,CentOS]
     command: yum clean all
     when: ansible_distribution == 'RedHat'

   - name: Patch servers - Redhat
     yum:
       update_cache: yes
       name: '*'
       state: latest
     when: ansible_distribution == 'RedHat'
     register: yum_output

   - name: Print and log updated output - RedHat
     debug:
       var: yum_output.changes.updated
     when: ansible_distribution == 'RedHat'

   - name: Reboot servers
     shell: sleep 2 && /sbin/shutdown -r now
     async: 1
     poll: 0

   - name: Wait for 2 minutes for servers to come up after rebooting
     pause:
       minutes: 2

   - name: Ping the servers
     ping: