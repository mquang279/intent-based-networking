```bash
docker run -d \
  --name onos \
  -p 6653:6653 \
  -p 6640:6640 \
  -p 8181:8181 \
  -p 8101:8101 \
  -p 9876:9876 \
  onosproject/onos:2.6.0

ssh -p 8101 karaf@localhost \
  -o HostKeyAlgorithms=+ssh-rsa \
  -o PubkeyAcceptedAlgorithms=+ssh-rsa

karaf@root > app activate org.onosproject.openflow
karaf@root > app activate org.onosproject.lldpprovider
karaf@root > app activate org.onosproject.hostprovider
karaf@root > app activate org.onosproject.fwd
```

```bash
sudo mn --topo torus,3,3 --mac --switch ovs,protocols=OpenFlow14  --controller remote,ip=127.0.0.1,port=6653
```

![alt text](image.png)

```bash
karaf@root > app deactivate org.onosproject.fwd
karaf@root > add-host-intent 00:00:00:00:00:01/None 00:00:00:00:00:06/None
```
![alt text](image-1.png)
![alt text](image-2.png)
```bash
link s1x1 s2x3 down
```
![alt text](image-3.png)