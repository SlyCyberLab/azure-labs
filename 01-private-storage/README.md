# Lab 1: Private Azure Storage

A storage account that accepts data requests only through a private network, with Microsoft Entra ID sign-in and no account keys.

## Design

```mermaid
flowchart LR
    subgraph VNET["vnet-lab (10.1.0.0/16), snet-private (10.1.1.0/24)"]
        VM["vm-lab01<br/>no public IP<br/>managed identity"]
        PE["Private endpoint<br/>10.1.1.4"]
    end
    DNS["Private DNS zone<br/>privatelink.blob.core.windows.net"]
    ST["slylabstore01<br/>public access disabled"]
    OUT["Computer outside the VNet"]

    VM -->|"HTTPS + Entra ID token"| PE --> ST
    DNS -.->|"resolves to 10.1.1.4"| VM
    OUT -->|"403 AuthorizationFailure"| ST
```

## Security decisions

| Decision | Reason |
|---|---|
| Public network access disabled | The data is not reachable from the internet |
| Private endpoint and private DNS | The normal storage name resolves to a private IP inside the VNet |
| Shared key access disabled | No master password that can leak, and every request has an identity |
| Anonymous blob access off | Every read needs authorization |
| HTTPS only, TLS 1.2 minimum | Data is encrypted in transit |
| Managed identity on the VM | No password or key stored for storage access |
| Role scoped to one container | Least privilege |
| VM with no public IP | Tests run through Azure Run Command, with no open SSH port |

All main resources are tagged `project=azure-labs`, `env=lab`, `owner=sly`. Region: East US.

## Build

1. Create the resource group, VNet and subnet.
2. Create the storage account (Standard LRS, StorageV2, public access disabled).
3. Create the private DNS zone and link it to the VNet.
4. Harden the storage account:

```bash
az storage account update --name slylabstore01 --resource-group rg-azure-labs --min-tls-version TLS1_2
az storage account update --name slylabstore01 --resource-group rg-azure-labs --allow-shared-key-access false
```

5. Create the private endpoint for the `blob` sub-resource (portal).
6. Create the container through the management plane, which works while public access is disabled:

```bash
az storage container-rm create --storage-account slylabstore01 --resource-group rg-azure-labs --name lab-data
```

7. Add a lifecycle rule: move block blobs to the cool tier 30 days after the last change.
8. Create a small Linux VM with a system-assigned managed identity and no public IP.
9. Give that identity **Storage Blob Data Contributor** on the `lab-data` container only.

## Results

### Private endpoint approved
![Private endpoint approved](images/01-private-endpoint.png)

### Private DNS record
![Private DNS record](images/02-private-dns.png)

### Shared key disabled and TLS 1.2
![Security settings](images/03-security-settings.png)

### Lifecycle rule
![Lifecycle rule](images/04-lifecycle-rule.png)

The rule is configured. The lab did not run for 30 days, so I did not observe a blob moving to cool.

### Inside the VNet: upload and read work
The storage name resolved to `10.1.1.4`, the upload returned `HTTP 201`, and the file read back.

![Access from inside the VNet](images/05-inside-vnet.png)

### Outside the VNet: blocked
The name resolved to a public IP, and the request returned `403 AuthorizationFailure`.

![Access from outside blocked](images/06-outside-blocked.png)

## Problems I hit

| Problem | Cause | Fix |
|---|---|---|
| Storage account creation failed with `SubscriptionNotFound` | `Microsoft.Storage` provider not registered | Registered the provider |
| `az network vnet update` rejected `--tags` | The command does not take that option | Used `az resource tag` |
| `SkuNotAvailable` for B1s and F1s | Size not available to my subscription in East US | Used `Standard_F1als_v7` |
| `QuotaExceeded` for B2ats_v2 | Quota of 0 for that family | Checked quota with `az vm list-usage` |

## Cost control

- Deallocated the VM after testing. Its disk still bills.
- Deleted the private endpoint after testing. It bills for as long as it exists. To repeat the tests, create it again first.
