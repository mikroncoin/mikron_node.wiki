**See also:** [Running a node](Running-a-node)

**Prerequisite: mikron_node is available, configured, with RPC**

**Check the node, through RPC, using curl (use different terminal or session)**

    curl -g -d '{ "action": "block_count" }' http://[::1]:7043

**To stop node, use**   

    curl -g -d '{ "action": "stop" }' http://[::1]:7043

**Configure mikron_node as a service with systemd**   

    sudo touch /etc/systemd/system/mikron_node.service   
    sudo chmod 664 /etc/systemd/system/mikron_node.service   
    sudo nano /etc/systemd/system/mikron_node.service   

>_Paste your specific user, group, path settings (example)_   
    
    [Unit]
    Description=Mikron node service
    After=network.target
    
    [Service]
    ExecStart=/path_to_mikron_node/mikron_node --daemon --data_path optional_path_to_state_files
    Restart=on-failure
    User=username
    Group=groupname

    [Install]
    WantedBy=multi-user.target

>_Start rai_node service_    

    sudo service mikron_node start

>_Enable at startup_    

    sudo systemctl enable mikron_node

**To manage node, use RPC commands or CLI**  

***

# Known issues  
## Error initiating bootstrap ... Too many open files
Increase max open files limit. Edit /etc/security/limits.conf & add    
```
    *               soft    nofile          65535    
    *               hard    nofile          65535    
    root            soft    nofile          65535    
    root            hard    nofile          65535    
```
Then restart session & rai_node service. Check changes with `ulimit -n`