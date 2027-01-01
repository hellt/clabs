|                               |                                                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Description**               | Map a lab's switches, ports and links from SNMP and LLDP with Scanopy                                                 |
| **Components**                | Nokia SR Linux, Scanopy                                                                                               |
| **Resource requirements**[^1] | :fontawesome-solid-memory: 16 GB                                                                                      |
| **Lab location**              | :material-github: [srl-labs/srl-telemetry-lab](https://github.com/srl-labs/srl-telemetry-lab)                         |
| **Topology file**             | [st.clab.yml](https://github.com/srl-labs/srl-telemetry-lab/blob/main/st.clab.yml)                                    |
| **Version information**[^2]   | `containerlab:0.83.0`, `srlinux:26.7.2`, `scanopy:0.20.8`                                                             |
| **Authors**                   | Lab: [srl-labs](https://github.com/srl-labs). Scanopy guide: Maya [:material-github:](https://github.com/mayanayza)   |

## Description

This use case runs [Scanopy](https://github.com/scanopy/scanopy), an open source network documentation tool, against [srl-telemetry-lab](https://github.com/srl-labs/srl-telemetry-lab), a containerlab lab with Nokia SR Linux switches. It has two spines, three leaves and a client behind each leaf.

A Scanopy daemon on the lab host scans the lab's management network. The switches already answer SNMP with the `public` community. Scanopy reads their ports and LLDP neighbors over SNMP and draws the links:

![Map of the lab: two spines, three leaves and the six links between their ports](../images/scanopy-srl-telemetry-lab.webp)

The map shows only the fabric links, because LLDP is turned off on `mgmt0` (step 4).

## Quickstart

You need a running Scanopy server. The [open source edition](https://github.com/scanopy/scanopy) works.

1. [Install](https://containerlab.dev/install/) containerlab.
2. Clone the [lab repository](https://github.com/srl-labs/srl-telemetry-lab) and change into its folder.
3. Deploy the fabric and its clients, without the lab's Grafana and Prometheus stack:

    ```
    sudo containerlab deploy -t st.clab.yml \
      --node-filter spine1,spine2,leaf1,leaf2,leaf3,client1,client2,client3
    ```

4. To get the map above, turn LLDP off on `mgmt0`. The command is in step 2 of [Mapping a Containerlab Network](https://scanopy.net/docs/guides/scan-coverage/containerlab/?utm_source=clabs&utm_medium=community&utm_campaign=containerlab-guide).
5. Install a Scanopy daemon on the lab host and open the map, as described in steps 3 and 4 of the guide. It also covers scanning your own lab.

[^1]: The five switches use about 10 GB.
[^2]: The lab has been validated using these versions of the required tools/components.
