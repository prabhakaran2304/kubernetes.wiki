Welcome to the kubernetes wiki!

`[root@ip-xxxx-centos]# yum install -y kubeadm-1.25.8-0 --disableexcludes=kubernetes`
`Loaded plugins: fastestmirror`
`Loading mirror speeds from cached hostfile`
 `* base: download.cf.centos.org`
 `* epel: repo.extreme-ix.org`
 `* extras: download.cf.centos.org`
 `* updates: download.cf.centos.org`
`Resolving Dependencies`
`--> Running transaction check`
`---> Package kubeadm.x86_64 0:1.25.4-0 will be updated`
`---> Package kubeadm.x86_64 0:1.25.8-0 will be an update`
`--> Finished Dependency Resolution`

`Dependencies Resolved`

`==================================================================================================================================================================`
 `Package                               Arch                                 Version                                Repository                                Size`
`==================================================================================================================================================================`
`Updating:`
 `kubeadm                               x86_64                               1.25.8-0                               kubernetes                               9.8 M`

`Transaction Summary`
`==================================================================================================================================================================`
`Upgrade  1 Package`

`Total download size: 9.8 M`
`Downloading packages:`
`Delta RPMs disabled because /usr/bin/applydeltarpm not installed.`
`6191f93924eb019f334fa96f179bc84cea9c21db1a74777f4fb8d43a8d14f7f6-kubeadm-1.25.8-0.x86_64.rpm                                               | 9.8 MB  00:00:02`
`Running transaction check`
`Running transaction test`
`Transaction test succeeded`
`Running transaction`
  `Updating   : kubeadm-1.25.8-0.x86_64                                                                                                                        1/2`
  `Cleanup    : kubeadm-1.25.4-0.x86_64                                                                                                                        2/2`
  `Verifying  : kubeadm-1.25.8-0.x86_64                                                                                                                        1/2`
  `Verifying  : kubeadm-1.25.4-0.x86_64                                                                                                                        2/2`

`Updated:`
  `kubeadm.x86_64 0:1.25.8-0`

`Complete!`
````