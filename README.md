1. Create a VM list file
Make a plain text file, e.g. vm_list.txt:
AppServer01
DBServer02
WebNode03
Proxy01
CacheNode02

Note: Keep one VM name per line — no quotes, no commas.

3. Updated Ansible Playbook (reads from file)
migrate_vms_vcenter.yaml

Note: Download the file

3.1 Optional — Use Password File for Security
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




