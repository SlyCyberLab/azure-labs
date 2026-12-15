# Lab 2: Hub and Spoke Networking

Two spoke networks that reach each other only through a router in the hub, with firewall rules that decide what gets through.

Builds on [Lab 1](../01-private-storage/): its VNet and VM are reused as the first spoke.

## Design

```mermaid
flowchart LR
    subgraph S1["vnet-lab (10.1.0.0/16)"]
        VM1["vm-lab01<br/>rt-labs"]
    end
    subgraph HUB["vnet-hub (10.0.0.0/16)"]
        R["vm-router<br/>10.0.1.4<br/>IP forwarding"]
    end
    subgraph S2["vnet-spoke2 (10.2.0.0/16)"]
        VM2["vm-lab02<br/>10.2.1.4<br/>nsg-spoke2, rt-spoke2"]
    end
    VM1 <-->|peering| R
    R <-->|peering| VM2
```

No VM has a public IP. Tests run through Azure Run Command.

## Key ideas

| Item | Why it is needed |
|---|---|
| VNet peering | Connects each spoke to the hub over the Microsoft network |
| Router in the hub | Peering is not transitive, so two spokes cannot use the hub by peering alone |
| Route tables | Send traffic for the other spoke to `10.0.1.4` |
| IP forwarding | Must be on in both the Azure network card and Linux |
| Allow forwarded traffic | Lets each spoke accept traffic that started in the other spoke |
| NSG | Allows web traffic from `vnet-lab` and denies everything else from it |

## Build

1. Create `vnet-hub` and `vnet-spoke2` with non-overlapping address spaces.
2. Peer the hub with `vnet-lab` and `vnet-spoke2`.
3. Add a route in each spoke toward the other, with next hop `10.0.1.4`.
4. Allow forwarded traffic on the spoke-side peerings:

```bash
az network vnet peering update --resource-group rg-azure-labs --vnet-name vnet-lab --name lab-to-hub --set allowForwardedTraffic=true
az network vnet peering update --resource-group rg-azure-labs --vnet-name vnet-spoke2 --name spoke2-to-hub --set allowForwardedTraffic=true
```

5. Create `nsg-spoke2` and attach it to the spoke2 subnet.
6. Create the router and test VMs, then turn on forwarding on the router.

## Results

### Hub peerings connected
![Hub peerings](images/01-peerings.png)

### NSG rules
![NSG rules](images/02-nsg-rules.png)

### Allowed and blocked traffic
From `vm-lab01` to `vm-lab02`:

- The first hop was `10.0.1.4`, so the traffic went through the router.
- Port 80 returned the web page.
- Port 22 was blocked, although `vm-lab02` was listening on it.

![Allowed and blocked traffic](images/03-allowed-and-blocked.png)

## Problems I hit

| Problem | Cause | Fix |
|---|---|---|
| NSG rules existed but were not applied | The NSG was not attached to the subnet | Attached it with `az network vnet subnet update` |

## Limits of this lab

- One Linux VM does the routing. Production designs often use Azure Firewall or a redundant network appliance.
- The forwarding setting and test web server do not survive a VM restart.

## Cost control

VNets, NSGs and route tables have no hourly charge. Peering bills for data transferred. The VMs were deallocated after testing, and their disks still bill.
