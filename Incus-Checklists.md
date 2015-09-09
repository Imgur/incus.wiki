# Rotating instances

For each running instance, 

- [ ] Remove it from ELB (`incus`)
- [ ] Wait 10 seconds for connections to drain
- [ ] Terminate the instance. 
- [ ] Wait until autoscaling re-creates it. 

Try to keep at least one instance alive at a time. 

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
- [ ] Create a new launch configuration
    - [ ] Copy the old one (`incus_YYYYMMDD_XX`)
    - [ ] Change the AMI to be your newly created AMI
    - [ ] Change the name of the launch configuration to match the AMI
    - [ ] Defaults should be fine until security group. Choose Filter by `EC2 Classic`, choose `incus` for the security group
- [ ] Update the `incus-a`, `incus-c`, and `incus-d` autoscaling groups to use your new launch configuration
- [ ] Follow "rotation" above