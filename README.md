# Load Balancing Two Web Servers with an Azure Standard Load Balancer and NAT Gateway

## Objective

Deploy a Standard Load Balancer and a NAT Gateway in West Europe, install IIS on two backend Windows virtual machines, and validate load-balanced HTTP traffic through the load balancer frontend.

## Resources Created

- Standard Load Balancer `LoadBalancer` with frontend IP `10.1.0.4`, backend pool `myBackendPool`, HTTP rule `myHTTPRule` on TCP port 80, and health probe `myHealthProbe`
- Standard NAT Gateway `NATGateway` with public IP `NATIP` for outbound connectivity
- Virtual network `VNet` with address space `10.1.0.0/16` and backend subnet `myBackendSubnet` (`10.1.0.0/24`)
- Windows Server 2022 virtual machines `VM1` (`10.1.0.5`) and `VM2` (`10.1.0.6`), Standard B2s
- Test virtual machine `testvm` (`10.1.0.7`), Standard B2s
- Azure Bastion host `VNet-Bastion`

## Implementation

### 1. Review the deployed resources

Reviewed the resource group to confirm the load balancer, NAT Gateway, virtual network, Bastion host, and virtual machines were provisioned in West Europe.

![Resource group resources](images/01-resource-group-resources.png)

### 2. Inspect the virtual network

Reviewed `VNet` and its subnet configuration for the backend workloads.

![Virtual network overview](images/02-virtual-network.png)

### 3. Configure the NAT Gateway

Reviewed `NATGateway` and its public IP association, providing outbound SNAT connectivity for the backend subnet.

![NAT Gateway overview](images/03-nat-gateway.png)

### 4. Configure the load balancer

Reviewed `LoadBalancer`, verifying the frontend IP, backend pool, health probe, and HTTP load-balancing rule.

![Load Balancer overview](images/04-load-balancer.png)

### 5. Inspect the backend virtual machines

Confirmed `VM1` and `VM2` were running with private IP addresses `10.1.0.5` and `10.1.0.6` in `myBackendSubnet`.

![VM1 overview](images/05-vm1-overview.png)

![VM2 overview](images/06-vm2-overview.png)

### 6. Inspect the test virtual machine

Reviewed `testvm` in the backend subnet, used for internal load-balancing validation.

![Test virtual machine overview](images/07-test-vm-overview.png)

### 7. Install IIS on the backend virtual machines

Installed the Web Server feature with management tools in PowerShell on `VM1` and `VM2`, and customized each default page with the computer name.

![Install IIS on VM1](images/08-install-iis-vm1.png)

![Install IIS on VM2](images/09-install-iis-vm2.png)

## Validation

Opened `http://10.1.0.4` and received the customized IIS page from a backend virtual machine, confirming HTTP traffic was distributed through the load balancer frontend.

![Validate load balancer traffic](images/10-validate-load-balancer.png)

## Key Learnings

- Standard Load Balancer frontend, backend pool, health probe, and rule configuration
- NAT Gateway outbound connectivity for backend subnets
- Installing and customizing IIS with PowerShell
- Validating Layer 4 load balancing through a frontend IP address
