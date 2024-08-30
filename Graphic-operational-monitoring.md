Opmon has the capability to broadcast the metrics and the ERS logs (all severity levels) to a database. From here, a graphic user interface based on [Grafana](https://grafana.com/) can be used to monitor the status of the system.

In general, the receiving database and the Grafana server can be setup anywhere using [pocket](https://github.com/DUNE-DAQ/pocket). But running from CERN, it's possible use the system installed there. What is left to the user is simply to configure the session to use the kafka service. 
If you are using one of the available configurations, you need change the _session_ configuration using _dbe_ or your favourite text editor: the infrastructure application block should contain the application _cern-opmon-application-service_.

![Screenshot from 2024-08-30 11-02-09](https://github.com/user-attachments/assets/54fe9aaf-2ad8-433e-a9db-dded19eea5a5)

If in your database, that service is not available, the settings for the service to use the CERN dashboards are:

![Screenshot from 2024-08-30 11-07-33](https://github.com/user-attachments/assets/626f3abb-7858-4ba5-9417-585d3ddde7c4)

After that, just run with drunc as usual and use dashboards on grafana that are for v5.2 or higher. 

These instructions focus on the CERN variant of the implementation, that can be used from any server in the CERN domain, not only np04 machines.

# Access to the CERN Grafana server

From your own machine, outside the CERN domain, the first thing to do is to open a ssh tunnel. This can be achieved simply by
```bash
ssh -N -D 8080 <your_cern_username>@lxtunnel.cern.ch
```
You will be required your password, then the command will hang there. It is correct.

The next thing to do is to configure your browser with a SOCKS proxy. I found that Firefox has the best support for this feature as you simply need to install the plugin foxyproxy and the system will run easily. Whatever solution you use to add the proxy, the settings will be

host: localhost
port: 8080
no usernames or password should be required
[note from Kurt: choose Proxy Type of SOCKS5, and ensure that the "Send DNS through SOCKS5 proxy" selection is ON]
The last thing to do is to connect to the CERN grafana server at the address http://np04-srv-017:31023/ via the configured browser.

The grafana instance is configured to prompt you directly at the main DAQ dashboard. If you want to be able to edit the dashboards, you need credentials: instructions are [here](https://github.com/DUNE-DAQ/kafkaopmon/wiki/Graphic-operational-monitoring#credentials-for-the-cern-grafana).

## Grafana dashboards

Once you log in you should see something like 
![DAQ overview](https://github.com/DUNE-DAQ/kafkaopmon/assets/31312964/a81b7a69-eab9-4beb-9d93-e316d8c3c33d)

From here you can just select your partition and start monitoring your processes. The dashboard can be open either before or after you started the process: it does not matter because the intermediate database is always online.

The whole thing is rather intuitive yet documentation is available [here](https://grafana.com/docs/grafana/latest/dashboards/?pg=docs).

Your own process can be monitored and disentangled from all others as each one of your metric has a specific name that depend on the partition, application, etc. If a dashboard is created well enough, variables can be used to identify the partitions, the application, etc. There is no need to change the dashboard every time a user changes the partition.

Dashboards can be saved and shared as json files. They are stored in a dedicated repository: [grafana dashboards](https://github.com/DUNE-DAQ/grafana-dashboards).

## Useful options for configuration
It is possible to configure how often the system publishes metric values. This can be done by changing adding an environmental variable in your session. The variable is called `DUNEDAQ_OPMON_INTERVAL`. Again, it has to be linked in the environment section of the _session_. 
```
That is the number of second between `generate_opmon_data()` calls. The default is 10 (seconds).

## Credentials for the CERN grafana

Credentials for grafana are necessary in case you want editing privileges. 

The username and password for this server has to be given to you. Pop a message to `#np04-daq-integration` slack channel and someone will email you the email to set the credential. You will receive an email with a link to create your account. It is possible that the link you will receive will start with `localhost:` in that case the link might not work. Just copy it in your browser with the SOCKS proxy, and replace localhost with `http://np04-srv-017:`, it should work.


