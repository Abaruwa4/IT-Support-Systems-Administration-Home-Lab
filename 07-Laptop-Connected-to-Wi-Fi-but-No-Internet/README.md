# Task 07 – Laptop Connected to Wi-Fi but No Internet

## Scenario

An employee reported that their laptop was connected to the company Wi-Fi but could not access the internet. Other employees appeared to be working normally.

The task was to investigate the network connection, identify the possible cause and restore internet access where possible.

## Objective

- Review the device's network configuration.
- Test communication with the default gateway.
- Check external internet connectivity.
- Investigate DNS resolution.
- Test HTTPS connectivity.
- Check the network adapter status.
- Document the investigation and findings in Jira Service Management.

## Tools Required

- Windows Server 2022
- Oracle VirtualBox
- PowerShell
- Microsoft Edge
- Jira Service Management

## Investigation

I used my Windows Server 2022 virtual machine (`DC01`) to carry out a series of network troubleshooting checks.

I started by running `ipconfig /all` to review the network configuration. The output showed that the server had an IPv4 address of `10.0.2.15`, a default gateway of `10.0.2.2` and DNS configured to use its own local DNS service.

I then tested connectivity to the default gateway, an external IP address and a Microsoft website. I also checked DNS resolution, HTTPS connectivity and the status of the network adapter.

All checks were successful, meaning I could not reproduce the reported internet connectivity problem in the virtual machine.

## Implementation

I used PowerShell to carry out the following checks.

**1. Review network configuration**

```powershell
ipconfig /all
```

This displayed the IP address, subnet mask, default gateway and DNS settings.

**2. Test default gateway connectivity**

```powershell
ping 10.0.2.2
```

This checked whether the virtual machine could communicate with its default gateway.

**3. Test external internet connectivity**

```powershell
ping 8.8.8.8
```

This checked whether the virtual machine could reach an external IP address.

**4. Test DNS resolution**

```powershell
nslookup www.microsoft.com
```

This checked whether the DNS service could resolve the website's domain name.

**5. Test HTTPS connectivity**

```powershell
Test-NetConnection www.microsoft.com -Port 443
```

This checked whether a connection could be established over HTTPS port 443.

**6. Check network adapter status**

```powershell
Get-NetAdapter
```

This confirmed whether the virtual network adapter was operational.

I also opened `https://www.microsoft.com` in Microsoft Edge to check whether a website could load successfully.

### How I would approach this in a real-world support environment

If I were dealing with this issue on an employee's actual laptop, I would start by checking that Wi-Fi was enabled and that the laptop was connected to the correct network.

I would then work through a series of checks to identify where the connection was failing:

1. Check the laptop's IP address, default gateway and DNS settings using `ipconfig /all`.
2. Test whether the laptop could communicate with the router or network gateway using `ping`.
3. Check whether it could reach an external IP address, such as `8.8.8.8`.
4. Use `nslookup` to check whether websites could be resolved through DNS.
5. Test HTTPS connectivity using `Test-NetConnection`.
6. Try loading a website in the browser.

The results would help me narrow down the cause. For example, if the laptop could reach the gateway but not an external IP address, I would investigate the network's internet connection or routing. If external IP addresses were reachable but websites could not be resolved, I would investigate DNS.

Once I had identified a likely cause, I would make the appropriate change, repeat the failed tests and ask the employee to confirm that they could access the internet again.

### Why I couldn't fully investigate this using my current VM

The Windows Server virtual machine I built uses a VirtualBox virtual Ethernet adapter with a NAT connection. This allows it to access the internet through my Acer laptop, but it doesn't behave like a separate laptop connecting directly to a physical Wi-Fi network.

This meant I could test general network connectivity, DNS and internet access from the VM, but I couldn't properly investigate the employee's Wi-Fi connection itself or recreate the exact problem described in the ticket.

All the checks I could perform in the VM were successful, so there was no fault to identify or fix. To complete the investigation properly, I would need access to a physical laptop experiencing the issue, or a suitable test environment with a separate client device and wireless network.

## Verification

All the checks completed successfully.

| Test | Result |
|---|---|
| IP configuration | Valid configuration |
| Default gateway | 4 packets received, 0% loss |
| External connectivity | 4 packets received, 0% loss |
| DNS resolution | Domain resolved successfully |
| HTTPS connectivity | `TcpTestSucceeded: True` |
| Browser connectivity | Microsoft website loaded successfully |
| Network adapter | Status: Up |

The results confirmed that the virtual machine had a working network connection. However, they did not establish whether the employee's physical Wi-Fi connection was working correctly.

The reported issue therefore remained unresolved and would require further investigation on the employee's actual laptop and wireless network.

## Evidence

### 1. Jira ticket created

![Jira Wi-Fi no internet ticket created](02-jira-wifi-no-internet-ticket-created.png.png)

### 2. Windows network configuration

![Windows network configuration](03-windows-network-configuration.png)

### 3. Default gateway connectivity test

![Default gateway connectivity test](04-default-gateway-connectivity-test.png)

### 4. External internet connectivity test

![External internet connectivity test](05-external-internet-connectivity-test.png)

### 5. DNS resolution test

![DNS resolution test](06-dns-resolution-test.png)

### 6. HTTPS connectivity test

![HTTPS connectivity test](07-https-connectivity-test.png)

### 7. Web browser connectivity test

![Web browser connectivity test](08-web-browser-connectivity-test.png)

### 8. Network adapter status

![Network adapter status](09-network-adapter-status.png)

## Key Learnings

- How to review network settings using `ipconfig /all`.
- How to test connectivity using `ping`.
- How to investigate DNS resolution using `nslookup`.
- How to test HTTPS connectivity using PowerShell.
- How to check network adapter status using `Get-NetAdapter`.
- How to narrow down a network issue by testing different parts of the connection.
- Why it is important to understand the limitations of a virtual lab.
- Why troubleshooting should be based on evidence rather than changing settings through trial and error.
- How to document an investigation even when the reported fault cannot be reproduced.
