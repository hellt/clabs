# Multi-Chassis BNG with MC-LAG, VPRN and VPLS on Nokia SR OS

A redundant BNG lab on Nokia SR OS, orchestrated with Containerlab. Two BNGs form a multi-chassis redundancy pair over MC-LAG toward an aggregation switch running VPLS, while a BNG Blaster emulates access subscribers. One LAG stays active and the other standby, so sessions survive the loss of a BNG. Each BNG runs local DHCP inside a VPRN; the switch transports subscriber L2 traffic through a VPLS.

## Requirements

1. A Linux host with Docker and Containerlab installed.
2. A Nokia SR-SIM image and a valid SR OS license file. As with other SR OS labs in this ecosystem, these are not publicly downloadable — contact your Nokia representative.

## SR-SIM Image and License

This lab uses the Nokia SR-SIM (nokia_srsim). Edit the .clab.yaml and set your image and license:

    image: <your-srsim-image>          # e.g. localhost/nokia/srsim:25.7.R2
    license: __PATH_TO_YOUR_LICENSE__  # absolute path to your SR OS license

The BNG Blaster image (ghcr.io/asadarafat/bngblaster) is public and pulled automatically.

## Topology

| Node | Kind | Role |
|------|------|------|
| BNG1 | nokia_srsim (sr-1) | BNG, MC-LAG peer, VPRN + local DHCP |
| BNG2 | nokia_srsim (sr-1) | BNG, MC-LAG peer, VPRN + local DHCP |
| switch | nokia_srsim (sr-1) | Aggregation, VPLS service |
| BNGBlaster | linux | Subscriber emulation |

BNG1 and BNG2 connect to the switch via LAGs bound into an MC-LAG (active/standby), plus inter-chassis links for sync. The BNG Blaster attaches to the switch and generates subscriber hosts.

## Deploy

    sudo clab deploy -t Lab_Multi_Chassis_BNG_VPRN_VPLS.clab.yaml

Load the startup configs (BNG1_Classic.cfg, BNG2_Classic.cfg) on the respective BNGs if not applied automatically.

## Generate subscribers

The BNG Blaster config (configs/ipoe.json) is mounted into the BNGBlaster node. Run it from inside that node:

    bngblaster -C /configs/ipoe.json

## Verification

Subscriber hosts and DHCP leases (both BNGs):

    show service id 18 dhcp lease-state
    show service id 18 subscriber-hosts detail

MC-LAG and sync — BNG1 toward BNG2:

    show redundancy multi-chassis mc-lag peer 2.2.2.2
    show redundancy multi-chassis sync peer 2.2.2.2 detail

BNG2 toward BNG1:

    show redundancy multi-chassis mc-lag peer 1.1.1.1
    show redundancy multi-chassis sync peer 1.1.1.1 detail

VPLS learning subscriber MACs (switch):

    show service id 100 fdb detail

## Files

- Lab_Multi_Chassis_BNG_VPRN_VPLS.clab.yaml — containerlab topology
- BNG1_Classic.cfg, BNG2_Classic.cfg — SR OS startup configs
- configs/ipoe.json — BNG Blaster subscriber definition
- commands.txt — verification command reference
