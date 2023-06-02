Opmon has the capability to broadcast the metrics and the ERS logs (all severity levels) to a database. From here, a graphic user interface based on [Grafana](https://grafana.com/) can be used to monitor the status of the system.

In general, the receiving database and the Grafana server can be setup anywhere using [pocket](https://github.com/DUNE-DAQ/pocket). But running from CERN, it's possible use the system installed there. What is left to the user is simply to pass the information to the configuration python script on where to broadcast the data. This is simply done using a block like 
```
  "boot": {
    "disable_trace": true,
    "opmon_impl": "cern",
    "ers_impl": "cern"
  },
```
in the json fed to [daqconf](https://github.com/DUNE-DAQ/daqconf). 
These instructions focus on the CERN variant of the implementation, that can be used from any server in the CERN domain, not only np04 machines.