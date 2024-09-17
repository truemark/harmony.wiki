Here are the steps needed to ingest syslog logs from the on prem machines to Opensearch.

* Install Fluentbit agent on the machine, depending on the machine OS type instruction can be found here: https://docs.fluentbit.io/manual/installation/linux

* After installation, start the Fluent Bit service and ensure it is enabled to start on boot:
```
sudo systemctl start fluent-bit
sudo systemctl enable fluent-bit
```

* Install aws cli on the machine if not installed https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html After installation configure aws profile with the shared  aws credentials by running aws configure  and follow the steps.
* Create a db file to be used in the configuration later, this is used by fluentbit to track file offsets, make sure to adjust the user value or paths accordingly:

```
sudo touch /var/log/flb_messages.db
sudo chown ec2-user:ec2-user /var/log/flb_messages.db
sudo chmod 644 /var/log/flb_messages.db
```

* Update the fluentbit config file for the input an output sections. You can open the file by running this command sudo nano /etc/fluent-bit/fluent-bit.conf
* A sample configuration will look like this:

```
[SERVICE]
    Flush        1
    Log_Level    info
    Daemon       Off
    Parsers_File parsers.conf

[INPUT] # you can multiple input sections for multiple log paths tracking
    Name   tail
    Tag    syslog
    Path   /var/log/messages #Change based on your local logs path
    DB     /var/log/flb_messages.db
    Refresh_Interval 30
    Read_From_Head   True

[OUTPUT]
    Name   kinesis_firehose
    Match  *
    region us-west-2
    delivery_stream syslog-os-logs
    profile default # this is the name of the aws profile
```

* Create an override configuration file for Fluent Bit to specify environment variables for AWS credentials by running sudo systemctl edit fluent-bit then add these env vars to the file make sure to adjust the user and paths as per your machine:
```
[Service]
Environment="HOME=/home/ec2-user"
Environment="AWS_CONFIG_FILE=/home/ec2-user/.aws/config"
Environment="AWS_SHARED_CREDENTIALS_FILE=/home/ec2-user/.aws/credentials"
```
* Reload the systemd daemon to apply changes and restart Fluent Bit:
```
sudo systemctl daemon-reload
sudo systemctl restart fluent-bit
```

* Check FluentBit logs for any errors if any for example:
```
sudo journalctl -u fluent-bit -f
```
* Once the above steps are completed, logs should be viewed in opensearch. 