1. Create a VM list file

Make a plain text file, e.g. vm_list.txt:

AppServer01
DBServer02
WebNode03
Proxy01
CacheNode02


Keep one VM name per line — no quotes, no commas.

2. Updated Ansible Playbook (reads from file)

Here’s your improved Ansible playbook that reads the list automatically:

migrate_vms_vcenter.yaml


---
- name: Migrate VMs from vCenter to destination cluster
  hosts: conversion_host
  become: yes
  vars:
    vcenter_user: "administrator@vsphere.local"
    vcenter_pass: "YourPassword"
    vcenter_host: "vcenter.example.com"
    datacenter: "DatacenterName"
    vm_list_file: "/root/vm_list.txt"   # Path to your text file
    output_type: "libvirt"
    output_storage: "/var/lib/libvirt/images"

  tasks:
    - name: Read VM list from file
      ansible.builtin.slurp:
        src: "{{ vm_list_file }}"
      register: vm_file

    - name: Parse VM names into a list
      ansible.builtin.set_fact:
        vm_list: "{{ vm_file['content'] | b64decode | splitlines() | reject('equalto', '') | list }}"

    - name: Ensure virt-v2v and dependencies are installed
      ansible.builtin.package:
        name:
          - virt-v2v
          - libguestfs-tools
          - qemu-kvm
          - libvirt-client
        state: present

    - name: Convert each VM using virt-v2v
      ansible.builtin.shell: |
        virt-v2v -i vpx://{{ vcenter_user }}:{{ vcenter_pass }}@{{ vcenter_host }}/{{ datacenter }}/vm/{{ item }}?no_verify=1 \
                 -o {{ output_type }} -os {{ output_storage }} --password-file /root/.vcenter_pass
      loop: "{{ vm_list }}"
      register: migrate_results
      ignore_errors: yes

    - name: Show migration results
      ansible.builtin.debug:
        var: migrate_results.results


3. Optional — Use Password File for Security

Create /root/.vcenter_pass with your vCenter password:

echo "YourPassword" > /root/.vcenter_pass
chmod 600 /root/.vcenter_pass


Then you can remove the vcenter_pass line from vars entirely — much safer.



4. Run the Playbook
ansible-playbook -i inventory migrate_vms_vcenter.yaml


You’ll see output like:

TASK [Convert each VM using virt-v2v]
changed: [conversion-host] => (item=AppServer01)
changed: [conversion-host] => (item=DBServer02)
...




Bonus: Run Conversions in Parallel

If you want to speed up conversion of many VMs:


    - name: Convert each VM using virt-v2v
      ansible.builtin.shell: |
        virt-v2v -i vpx://{{ vcenter_user }}:{{ vcenter_pass }}@{{ vcenter_host }}/{{ datacenter }}/vm/{{ item }}?no_verify=1 \
                 -o {{ output_type }} -os {{ output_storage }} --password-file /root/.vcenter_pass
      loop: "{{ vm_list }}"
      async: 36000      # Allow up to 10 hours per job
      poll: 0           # Run asynchronously
      register: jobs



Then you can monitor results later with:

ansible.builtin.async_status:
  jid: "{{ item.ansible_job_id }}"
loop: "{{ jobs.results }}"



