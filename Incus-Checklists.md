# Creating a new AMI

- [ ] Create new instance from current AMI
- [ ] Wait for CloudWatch health checks to pass
- [ ] Remove newly created instance from ELB, if present
- [ ] Stop monit (`sudo /etc/init.d/monit stop`)
- [ ] Stop incus (`sudo /etc/init.d/incus stop`)
- [ ] Remove config file (`sudo rm /etc/incus/config.yml`)
- [ ] Remove CodeDeploy-downloaded incus binary (`sudo rm /usr/sbin/incus`)
- [ ] Your change here
