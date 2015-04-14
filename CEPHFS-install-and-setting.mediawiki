= Package installation =
<pre>
yum install ceph-fuse 
</pre>
= CEPH setting =
== Show CEPH: ==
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
== Create MDS ==
<pre>
]# ceph-deploy --overwrite-conf  mds create horst-3:mds
[ceph_deploy.conf][DEBUG ] found configuration file at: /root/.cephdeploy.conf
[ceph_deploy.cli][INFO  ] Invoked (1.5.23): /usr/bin/ceph-deploy --overwrite-conf mds create horst-3:mds
[ceph_deploy.mds][DEBUG ] Deploying mds, cluster ceph hosts horst-3:mds
[horst-3][DEBUG ] connected to host: horst-3
[horst-3][DEBUG ] detect platform information from remote host
[horst-3][DEBUG ] detect machine type
[ceph_deploy.mds][INFO  ] Distro info: Scientific Linux 6.6 Carbon
[ceph_deploy.mds][DEBUG ] remote host will use sysvinit
[ceph_deploy.mds][DEBUG ] deploying mds bootstrap to horst-3
[horst-3][DEBUG ] write cluster configuration to /etc/ceph/{cluster}.conf
[horst-3][DEBUG ] create path if it doesn't exist
[horst-3][INFO  ] Running command: ceph --cluster ceph --name client.bootstrap-mds --keyring /var/lib/ceph/bootstrap-mds/ceph.keyring auth get-or-create mds.mds osd allow rwx mds allow mon allow profile mds -o /var/lib/ceph/mds/ceph-mds/keyring
[horst-3][INFO  ] Running command: service ceph start mds.mds
[horst-3][DEBUG ] === mds.mds ===
[horst-3][DEBUG ] Starting Ceph mds.mds on horst-3...already running
[horst-3][INFO  ] Running command: chkconfig ceph on
Error in sys.exitfunc:
</pre>
== Create pools: ==
<pre>
]#  ceph osd pool create cephfs_data 128
pool 'cephfs_data' created
]#  ceph osd pool create cephfs_metadata 128
pool 'cephfs_metadata' created
]#  ceph fs new testfs cephfs_metadata cephfs_data
new fs with metadata pool 6 and data pool 5
]# ceph fs ls
name: testfs, metadata pool: cephfs_metadata, data pools: [cephfs_data ]
</pre>
== Mount CEPHFS ==
<pre>
]# mkdir /mnt/cephfs/
]# ceph-fuse /mnt/cephfs/
ceph-fuse[12692]: starting ceph client
2015-04-14 16:48:01.711893 7f8cf859c760 -1 init, newargv = 0x39c6230 newargc=11
ceph-fuse[12692]: starting fuse
]# df -h /mnt/cephfs
Filesystem      Size  Used Avail Use% Mounted on
ceph-fuse      1022G  145G  877G  15% /mnt/cephfs
</pre>

