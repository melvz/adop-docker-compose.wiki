~

# CONTEXT

I started tinkering with OpenShift Origins since early September.  And playing on AWS has been a good playground for me.


BUt here's a cranky observation while using the 2 EC2 VMs (1 Master and 1 Node):  the DNS resolver for the NODE dies every 24 hours.  I'm still yet to track down the root cause, but I have some workarounds.



## Diagnosis:


I get this NODE status each morning:





     [root@ip ~]# oc get nodes
     NAME                          STATUS     AGE       VERSION
     ip-x.ec2.internal   Ready      20d       v1.6.1+5115d708d7
     ip-y.ec2.internal    NotReady   20d       v1.6.1+5115d708d7



So I visit the SHELL of node VM and found that the NODE service aint running.. so what the fun is happening?

     
     [root@ip-y ~]# service origin-node.service status
     Redirecting to /bin/systemctl status  origin-node.service.service
     ● origin-node.service - OpenShift Node
      Loaded: loaded (/etc/systemd/system/origin-node.service; enabled; vendor preset: disabled)
       Drop-In: /usr/lib/systemd/system/origin-node.service.d
           └─openshift-sdn-ovs.conf
      Active: activating (auto-restart) (Result: exit-code) since Fri 2017-09-22 03:28:55 UTC; 616ms ago
      Docs: https://github.com/openshift/origin
      Process: 38485 ExecStopPost=/usr/bin/dbus-send --system --dest=uk.org.thekelleys.dnsmasq /uk/org/thekelleys/dnsmasq 
      uk.org.thekelleys.SetDomainServers array:string: (code=exited, status=0/SUCCESS)
      Process: 38483 ExecStopPost=/usr/bin/rm /etc/dnsmasq.d/node-dnsmasq.conf (code=exited, status=0/SUCCESS)
      Process: 38470 ExecStart=/usr/bin/openshift start node --config=${CONFIG_FILE} $OPTIONS (code=exited, status=255)
      Process: 38467 ExecStartPre=/usr/bin/dbus-send --system --dest=uk.org.thekelleys.dnsmasq /uk/org/thekelleys/dnsmasq 
      uk.org.thekelleys.SetDomainServers array:string:/in-addr.arpa/127.0.0.1,/cluster.local/127.0.0.1 (code=exited, 
      status=0/SUCCESS)
      Process: 38465 ExecStartPre=/usr/bin/cp /etc/origin/node/node-dnsmasq.conf /etc/dnsmasq.d/ (code=exited, 
       status=0/SUCCESS)
      Main PID: 38470 (code=exited, status=255)

      Sep 22 03:28:55 ip-y systemd[1]: Failed to start OpenShift Node.
      Sep 22 03:28:55 ip-y systemd[1]: Unit origin-node.service entered failed state.
      Sep 22 03:28:55 ip-y systemd[1]: origin-node.service failed.
      [root@ip-y ~]# 



## ANALYSIS:


REmember, iptables is allowing, and no SELINUX doing crazy stuff here.

BUT the resolver cannot ping the EC2 internal IP, not even yahoo nor github!

     

## CLUE / HINT:


     Process: 38809 ExecStart=/usr/bin/openshift start node --config=${CONFIG_FILE} $OPTIONS (code=exited, status=255)


The startup script is using triggering openshift bin command, so it use config file variable set at:
   
     /etc/origin/node/node-config.yaml

This abovementioned config file contains an entry that uses the EC2 internal IP.  



I also tried to manually execute the node startup args:

     # /usr/bin/openshift start node --config=/etc/origin/node/node-config.yaml --loglevel=2
     I0922 03:33:10.936636   40167 start_node.go:251] Reading node configuration from /etc/origin/node/node-config.yaml
     F0922 03:33:10.945137   40167 start_node.go:140] cannot fetch "default" cluster network: Get https://ip-10-10-0-
     120.ec2.internal:8443/oapi/v1/clusternetworks/default: dial tcp: lookup ip-10-10-0-120.ec2.internal on 10.10.0.27:53: 
     read udp 10.10.0.27:41494->10.10.0.27:53: read: connection refused
     #


So there's the hint!  The Node's hostname and internal IP cannot be reached!

So i tried pinging the internal IP and no dough  -->   RESOLVER issue!

~

