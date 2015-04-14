- Package installation -
<pre>
yum install ceph-fuse 
</pre>
- CEPH setting-
Show CEPH:
<pre>
]# ceph status
    cluster 60abaaa9-5126-4519-b39f-5afc88ad7f0d
     health HEALTH_WARN clock skew detected on mon.horst-3, mon.horst-4, mon.train-5, mon.horst-6
     monmap e1: 5 mons at {horst-2=194.44.37.122:6789/0,horst-3=194.44.37.123:6789/0,horst-4=194.44.37.124:6789/0,horst-6=194.44.37.126:6789/0,train-5=194.44.37.125:6789/0}, election epoch 50, quorum 0,1,2,3,4 horst-2,horst-3,horst-4,train-5,horst-6
     osdmap e34: 5 osds: 5 up, 5 in
      pgmap v33596: 576 pgs, 5 pools, 13323 MB data, 2574 objects
            94754 MB used, 876 GB / 1021 GB avail
                 576 active+clean
  client io 1638 B/s wr, 0 op/s
</pre>
Create MDS