# Rotating instances

For each running instance, 

- [ ] Remove it from ELB (`incus`)
- [ ] Wait 10 seconds for connections to drain
- [ ] Terminate the instance. 
- [ ] Wait until autoscaling re-creates it. 

# Changing the configuration

- [ ] Download the current configuration from `s3://imgur-incus/config.yml`.
- [ ] Your change here
- [ ] Upload the new configuration to `s3://imgur-incus/config.yml`.
- [ ] Follow "rotation" above

# Creating a new AMI

- [ ] Create new instance from current AMI
- [ ] Wait for CloudWatch health checks to pass
- [ ] Remove newly created instance from ELB, if present
- [ ] Stop monit (`sudo /etc/init.d/monit stop`)
- [ ] Stop incus (`sudo /etc/init.d/incus stop`)
- [ ] Remove config file (`sudo rm /etc/incus/config.yml`)
- [ ] Remove CodeDeploy-downloaded incus binary (`sudo rm /usr/sbin/incus`)
- [ ] Your change here
- [ ] Create new AMI using EC2 Console, making sure **NOT** to check `No reboot`. Name the AMI `incus_YYYYMMDD_XX`, where XX is how many bad AMIs you have created today
- [ ] When the AMI completes, terminate the newly created instance.
- [ ] Update the `incus-a`, `incus-c`, and `incus-d` launch configurations to use your new AMI
- [ ] Follow "rotation" above