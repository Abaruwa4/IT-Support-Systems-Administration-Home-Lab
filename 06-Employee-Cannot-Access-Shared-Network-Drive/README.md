# Task 06 – Employee Cannot Access Shared Network Drive

## Scenario

An employee reported that they could not access the Finance department's shared network drive. They received an access-denied message when trying to open the folder.

The task was to investigate the issue, check the network share and folder permissions, and make sure access was limited to authorised users.

## Objective

- Create a shared Finance folder on the Windows Server.
- Configure the correct sharing and folder permissions.
- Check which users belong to the authorised security group.
- Test access using an authorised and unauthorised account.
- Record the investigation and resolution in Jira Service Management.

## Tools Required

- Windows Server 2022
- Active Directory Users and Computers (ADUC)
- PowerShell
- Command Prompt
- Jira Service Management
- Oracle VirtualBox

## Investigation

I started by creating a folder structure on the Windows Server:

`C:\CompanyShare\Finance`

I then shared the Finance folder so it could be accessed over the network.

During the investigation, I checked the sharing permissions and found that the default `Everyone` permission was still present with Read access. This meant access was not restricted to the intended security group.

I also checked the NTFS permissions and reviewed the membership of the `IT Support` security group in Active Directory.

The checks confirmed:

- Sarah Williams (`swilliams`) was a member of the `IT Support` group.
- Michael Brown (`mbrown`) was not a member of the group.
- The Finance share needed to be restricted to the authorised security group.

## Implementation

I updated the sharing permissions to remove `Everyone` and grant the `IT Support` group Change access.

I also updated the NTFS permissions, giving the `IT Support` group Modify access to the Finance folder and its contents.

The final permissions were:

| Permission type | Group | Access |
|---|---|---|
| Share permissions | IT Support | Change |
| NTFS permissions | IT Support | Modify |

I used PowerShell to review the sharing permissions:

```powershell
Get-SmbShareAccess -Name "Finance"
```

I checked the folder permissions using:

```powershell
icacls "C:\CompanyShare\Finance"
```

I also checked the membership of the security group:

```powershell
Get-ADGroupMember -Identity "IT Support" | Select-Object Name, SamAccountName
```

## Verification

I tested access using both Sarah's and Michael's accounts.

**Sarah Williams – authorised user**

I used explicit network authentication with Sarah's account:

```cmd
net use \\DC01\Finance /user:LAB\swilliams *
```

After successful authentication, I accessed the shared folder and confirmed that its contents were visible.

I then tested write access by creating a test file:

```cmd
echo Finance access test > \\DC01\Finance\access-test.txt
```

The file appeared in the shared folder, confirming that Sarah could access and modify its contents.

**Michael Brown – unauthorised user**

I repeated the access test using Michael's account. He received an access-denied message when attempting to access the Finance share.

This confirmed that access was restricted to members of the `IT Support` group.

## Evidence

### 1. Jira ticket created

![Jira network drive ticket created](02-jira-network-drive-ticket-created.png.png)

### 2. Finance shared folder created

![Company shared folder created](03-company-shared-folder-created.png)

### 3. Advanced sharing configuration

![Finance folder advanced sharing](04-finance-folder-advanced-sharing.png)

### 4. Sharing permissions

![Finance share permissions](05-finance-share-permissions.png)

### 5. NTFS folder permissions

![Finance folder NTFS permissions](06-finance-folder-ntfs-permissions.png)

### 6. Network share path

![Finance network share path](07-finance-network-share-path.png)

### 7. Michael's Active Directory group membership

![Michael Active Directory group membership](08-michael-active-directory-group-membership.png)

### 8. Michael's domain user session

![Michael domain user session](09-michael-domain-user-session.png)

### 9. Finance share access review

![Finance share access review](10-finance-share-access-review.png)

### 10. Michael denied access to the Finance share

![Michael denied Finance share access](11-michael-denied-finance-share-access.png)

### 11. Sarah successfully accessed the Finance share

![Sarah successful Finance share access](12-sarah-successful-finance-share-access.png.png)

### 12. Sarah's write access test

![Sarah Finance folder write access](13-sarah-finance-folder-write-access.png.png)

### 13. Michael's final access test

![Michael final Finance access denied](14-michael-final-finance-access-denied.png)

### 14. Jira ticket resolved

![Jira Finance network share ticket resolved](15-jira-account-lockout-ticket-resolution.png.png)

## Key Learnings

- How to create and configure a shared network folder in Windows Server.
- The difference between share permissions and NTFS permissions.
- How Active Directory security groups can be used to manage access.
- How to check group membership using PowerShell.
- How to test network access using different user accounts.
- Why permissions should follow the principle of least privilege.
- How to document troubleshooting steps and outcomes in Jira Service Management.
