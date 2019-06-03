<TODO: INSERT IMAGE>
## Introduction
Ansible is a widely used automation tool for infrastructure configuration that Cloudify interacts with via the new [Ansible Plugin](https://wp.cloudify.co/2019/04/02/Cloudify-Ansible-Support).  The plugin connects lifecycle steps in Cloudify blueprints to Ansible playbooks.  The operational model of the plugin dictates that the playbooks be included as part of the blueprint that uses them.  But what if the user wishes the playbook repository be managed apart from Cloudify?  This post describes a recent solution architecture that combines [Git](https://git-scm.com/) goodness, especially shared access and versioning, to an Ansible playbook file system.

## Quick Ansible Review
Ansible organizes automations into "Playbooks".  Playbooks are text files in YAML syntax, composed of "plays".  Plays are high level automation steps consisting of tasks.  Tasks are run sequentially and ultimately implemented by the platform remote shell (typically ssh or winrm).  Playbooks are associated with "inventory", which represent host targets for the playbook.  Inventory is represented by a file that is supplied to Ansible during playbook run.  Ansible goes far beyond these basic primitives, but these basic concepts are sufficient for understanding the solution.
<img src="https://github.com/dfilppi/posts/blob/master/images/ansible-git/ansible.png">
## Enter Git

## Conclusion

....  Now one might ask, what about [Ansible Tower](https://www.ansible.com/products/tower)?  