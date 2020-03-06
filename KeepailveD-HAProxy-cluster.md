### KeepaliveD config
```
vrrp_instance VIP {
        interface ens3
        nopreempt              # Do not elect new master when node with higher prior returned
        dont_track_primary     # Ignore VRRP interface faults
        state BACKUP           # Doesn't matter a lot
        virtual_router_id 51   # Same on every node
        priority 101           # Different on every node
        virtual_ipaddress {
            10.188.239.14      # Virtual IP
        }
}
```