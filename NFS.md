## Desktop

sudo apt install nfs-kernel-server

`cat /etc/exports`

`/home/ldesroches        10.159.245.199(rw,sync,no_root_squash,no_subtree_check)`

## U-Boot

`setenv nfsroot /home/ldesroches/Workspace/nfs`

`setenv serverip 10.159.245.202`

`setenv ip 10.159.245.199:10.159.245.202:10.159.245.1:255.255.254.0::eth0:`

`setenv bootargs console=ttyS0,115200 root=/dev/nfs ip=${ip} nfsroot=${serverip}:${nfsroot},v3,tcp`

## Board

`mount -t nfs -o nolock 10.159.245.147:/home/ldesroches nfs`
