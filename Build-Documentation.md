* Start off in the Wazuh dashboard by heading to Settings > Modules > to enable OSQuery 
![image](https://github.com/lpcyber1/OSQuery-Research-Project/assets/90532149/e2f53c36-1fe3-4fdf-90f3-353700a70ee1)

## Installing OSquery to Web01

* Move over to Web01 where we will be installing the OSquery client. Run the following commands

`curl -L https://pkg.osquery.io/rpm/GPG | tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`

`sudo yum install yum-utils -y`

`sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`

`sudo yum-config-manager --enable osquery-s3-rpm-repo`

`sudo yum install osquery -y`

* Since we don't have a config file for OSQuery yet, we will copy over the one provided by the OSQuery install by using:

`sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf`


### Wazuh OSQuery Config File



### Client Config File


### Sources:
[OSQuery integration with Wazuh](https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/osquery.html)
