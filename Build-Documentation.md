## Installing OSquery to Web01

* Move over to Web01 where we will be installing the OSquery client. Run the following commands

`curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`

`sudo yum install yum-utils -y`

`sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`

`sudo yum-config-manager --enable osquery-s3-rpm-repo`

`sudo yum install osquery -y`

* Since we don't have a config file for OSQuery yet, we will copy over the one provided by the OSQuery install by using:

`sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf`

* Change the `/etc/osquery/osquery.conf file` to this:

```
"options": {
        "config_plugin": "filesystem",
        "logger_plugin": "filesystem",
        "utc": "true"
    },

    "schedule": {
        "system_info": {
        "query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
        "interval": 3600
        },
        "high_load_average": {
        "query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",
        "interval": 900,
        "description": "Report if load charge is over 70 percent."
        },
        "low_free_memory": {
        "query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",
        "interval": 1800,
        "description": "Free RAM is under 10%."
        }
    },

    "packs": {
        "osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",
        "incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",
        "it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",
        "vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",
        "hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",
        "ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"
    }
}
```

## Configuring OSQuery in Wazuh

* Start off in the Wazuh dashboard by heading to Settings > Modules > to enable OSQuery 
![image](https://github.com/lpcyber1/OSQuery-Research-Project/assets/90532149/e2f53c36-1fe3-4fdf-90f3-353700a70ee1)

* Next go over to the Wazuh dashboard and navigate to Management > Groups and click the edit icon on the Linux group config 

![image](https://github.com/lpcyber1/OSQuery-Research-Project/assets/90532149/a075bebe-f5f2-496b-9dbe-fc8c4dbe58fd)

![image](https://github.com/lpcyber1/OSQuery-Research-Project/assets/90532149/a3e76563-57ca-4b4c-8863-4453a2e92a9c)

* Add the following to the agent config file

```
    <wodle name="osquery">
        <disabled>no</disabled>
        <run_daemon>yes</run_daemon>
        <bin_path>/usr/bin</bin_path>
        <log_path>/var/log/osquery/osqueryd.results.log</log_path>
        <config_path>/etc/osquery/osquery.conf</config_path>
        <add_labels>no</add_labels>
    </wodle>
```

* Restart the Wazuh agent on Web01 after this

### Sources:
[OSQuery integration with Wazuh](https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/osquery.html)

[Wazuh server config file ](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/wodle-osquery.html)

[OSquery Setup] (https://github.com/IronMansDaughter/Sec-350/wiki/OSquery-Setup:)
