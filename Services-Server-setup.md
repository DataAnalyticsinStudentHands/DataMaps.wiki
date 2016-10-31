rsyncd is running on hnetdev.hnet.uh.edu

pm2 is running running on tcan.hnet.uh.edu: starts the meteor app

mongod is running on tcan.hnet.uh.edu

All data is stored in the NFS mount: /hnet

- incoming data via rsync into /hnet/incomining/current[site folder]
- outgoing data that has been pushed via ftps in /hnet/outgoing/[year]/[month]/[date]