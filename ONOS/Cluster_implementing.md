# Triển khai ONOS Cluster
Clone repository để tạo cluster
https://github.com/zufardhiyaulhaq/onos-cluster-docker-compose.git

```bash
docker compose up -d
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' onos-1
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' onos-2
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' onos-3
docker exec -it onos-1 bash
cd apache-karaf-4.2.6/
./bin/client
app activate org.onosproject.openflow
app activate org.onosproject.lldpprovider
app activate org.onosproject.hostprovider
app activate org.onosproject.fwd

# Tao Topo mang
sudo mn --topo torus,3,3 --mac --switch ovs,protocols=OpenFlow14 --controller=remote,ip=127.0.0.1,port=6653 --controller=remote,ip=127.0.0.1,port=6655 --controller=remote,ip=127.0.0.1,port=6656

```

![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)