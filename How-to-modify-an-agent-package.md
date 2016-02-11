## How to modify an agent package / installer

* Agent installers always run on the manager (even when using the Host-Pool service)
* You'll want to modify the agent package that matches your manager host OS (centos-core-agent, if on a CentOS manager)

```bash
# Go to the manager agent packages directory
cd /opt/manager/resources/packages/agents
# Extract the agent (to cloudify/)
tar -xzvf centos-core-agent.tar.gz
# Update the files (Linux / SSH agent installer)
vi cloudify/env/lib/python2.7/site-packages/cloudify_agent/installer/runners/fabric_runner.py
# Make a backup of the original
cp centos-core-agent.tar.gz centos-core-agent.tar.gz.bak
# Save your changes
tar -zcvf centos-core-agent.tar.gz cloudify
```