# Simple ovn-kubernetes Chart

This repository includes a basic Helm Chart for [ovn-kubernetes](https://ovn-kubernetes.io/).

The official Helm Charts can be found in the official repository: 
<https://github.com/ovn-kubernetes/ovn-kubernetes/tree/master/helm/ovn-kubernetes>. 
This repository focuses on providing a simpler chart with instructions to simplify the deployment of the ovn-kubernetes CNI on [Canonical k8s](https://github.com/canonical/k8s-snap).

## Install ovn-kubernetes CNI

1. Label the node to set `k8s.ovn.org/zone-name` equal to its node name.
    ```bash
    nodename=$(kubectl get nodes -o json | jq -r .items[0].metadata.name)
    kubectl label node --overwrite $nodename k8s.ovn.org/zone-name=$nodename
    ```

2. Create the `ovn-kubernetes` namespace:
    ```bash
    kubectl create ns ovn-kubernetes
    ```

3. Install the chart.
   While the `ovn-kubernetes` chart provides numerous configurations, only the
   API server URL is mandatory to deploy it successfully.

    ```bash
    helm install -n ovn-kubernetes ovn-kubernetes . --set k8sAPIServer=https://<API_SERVER_IP>:6443
    ```

### OVS in k8s

The OVS service is by default provided as part of the OVN-Kubernetes CNI and it
runs in one of its pods. When the `ovnkube-node` pod starts, it creates an OVS
bridge and moves IP addresses and routes from the main underlying interface on
this bridge. 

**NOTE:** When DNS is directly attached to the physical interface, and there is
no global DNS configured, the newly created bridge won't be able to resolve DNS.
Providing a global DNS can solve this problem:
```shell
$ cat /etc/systemd/resolved.conf
[Resolve]
DNS=8.8.8.8
```

### OVS on Host

It's possible to prepare an OVS bridge directly on the host for OVN-Kubernetes to use.

1. Define an OVS bridge for the interface used for the cluster, for example using `netplan`:

    ```yaml
    network:
        ethernets:
            eth1:
                dhcp4: false
        bridges:
            br0:
                interfaces: [eth1]
                addresses:
                    - "<node-ip>/24"
                routes:
                - to: "0.0.0.0/0"
                  via: "<gateway-ip>"
                nameservers:
                    addresses:
                    - "<dns-ip>"
                parameters:
                    forward-delay: "15"
                    stp: false
                openvswitch: {}
        version: 2
    ```

2. Configure OVS with information about this bridge and the NIC used as uplink:

    ```bash
    sudo ovs-vsctl br-set-external-id br0 bridge-id br0 -- br-set-external-id br0 bridge-uplink enp8s0
    ```

3. Update the chart values to disable `ovs-node`

    ````yaml
    tags:
        ovs-node: false
    ````