- cloning a vm to use as server/client is less work than creating one from scratch but takes up alot of space. would be useful to create and keep an unused vm for cloning purposes

- the original vm:s ip gets replaced when cloning, dont know how to solve this issue other than to configure ssh for each vm individually afterwards

- had an issue where files from the clients did not get uploaded, when i checked fstab there was an ip in there that didnt belong to the server. it probably remained from when i cloned the vm:s. when i removed it the uploads worked.
