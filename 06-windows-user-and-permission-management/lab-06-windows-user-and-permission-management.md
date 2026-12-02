# Lab 6: Windows User & Permission Management

## 1. Overview

This lab focused on Windows local user account management, security groups, NTFS file permissions, permission inheritance, and troubleshooting access-related issues.

The objective was to understand how Windows controls access to files and folders, how permissions are assigned through individual users and security groups, and how to diagnose and resolve common permission problems using both the Windows graphical interface and PowerShell.

The lab also explored User Account Control (UAC) and the difference between explicit and inherited NTFS permissions.

## 2. Objectives

The primary objectives were to:

- Create and manage local Windows user accounts.
- Investigate local security groups and group memberships.
- Understand the principle of least privilege.
- Inspect and configure NTFS permissions.
- Understand permission inheritance between folders and files.
- Troubleshoot an Access Denied scenario.
- Apply explicit permissions to individual files.
- Understand administrative elevation through UAC.
- Use PowerShell and `icacls` to inspect and verify permissions.

## 3. Lab Environment

| Component              | Configuration                                                    |
| ---------------------- | ---------------------------------------------------------------- |
| Operating System       | Windows 10 Home 22H2                                             |
| OS Build               | 19045                                                            |
| Computer               | HP Laptop                                                        |
| Processor              | AMD Ryzen 5 3500U                                                |
| Memory                 | 8 GB RAM                                                         |
| Storage                | SSD                                                              |
| File System            | NTFS                                                             |
| Administrative Account | Existing local administrator account                             |
| Test Account           | LabUser (Standard User)                                          |
| Primary Tools          | Windows Settings, File Explorer, Security Properties, PowerShell |

All exercises were conducted within an isolated lab directory:

`C:\IT-Lab6\`

No critical Windows system folders or production files were modified.

## 4. Practical Exercises

### Task 1: Environment Verification

The initial step was to verify the Windows environment, current account privileges, and file system.

The following details were confirmed:

- Windows 10 Home, version 22H2.
- The current account had administrator privileges.
- The C: drive used the NTFS file system.

**Purpose:**

Verifying the environment ensured that the required local account and NTFS permission-management features were available before beginning the exercises.

### Task 2: Create a Lab Directory and Test File

Created the following directory structure:

```
C:\IT-Lab6\
└── TestFiles\
    └── Access-Test.txt
```

A text file was created inside `TestFiles` to serve as the initial permission-testing target.

**Purpose:**

Using a dedicated lab directory provided a safe environment for experimenting with file and folder permissions.

### Task 3: Create a Standard Local User

Created a new local Windows account named `LabUser`.

The account was configured as a standard user rather than an administrator.

Its description was:

`New standard user for Lab Work`

The account was verified using PowerShell:

```
Get-LocalUser -Name "LabUser"
```

The returned information confirmed:

- Name: LabUser
- Enabled: True
- Description: New standard user for Lab Work

**Purpose:**

This exercise demonstrated how to create a separate standard account for testing access restrictions without granting unnecessary administrative privileges.

### Task 4: Investigate Local Security Groups

Used PowerShell to inspect the available local security groups and their members.

Commands used:

```
Get-LocalGroup
```

```
Get-LocalGroupMember -Group "Administrators"
```

```
Get-LocalGroupMember -Group "Users"
```

The investigation confirmed that `LabUser` belonged to the local `Users` group but not the `Administrators` group.

It also demonstrated that an administrator account can belong to multiple groups, including `Users` and `Authenticated Users`.

**Key concept: Group-Based Permissions**

Windows can assign permissions to individual users or security groups. Group-based permissions make administration easier because access can be managed for multiple users through their group memberships.

### Task 5: Inspect NTFS Permissions Through the Windows GUI

Opened the Security tab under the Properties of the `TestFiles` folder.

The following permission entries were observed:

| Security Principal  | Permission Observed |
| ------------------- | ------------------- |
| Administrators      | Full Control        |
| SYSTEM              | Full Control        |
| Users               | Read & Execute      |
| Authenticated Users | Modify              |

The folder's permissions were inherited from its parent directory.

**Observation:**

Although the `Users` group had Read & Execute permissions, the `Authenticated Users` group had Modify permissions.

Since `LabUser` was an authenticated account, this additional group permission was consistent with the user's ability to modify the test file.

**Key concept:**

Windows evaluates permissions granted through all applicable security groups, not just the group named `Users`.

### Task 6: Test File Access as a Standard User

Signed in using the newly created `LabUser` account.

Navigated to:

`C:\IT-Lab6\TestFiles\Access-Test.txt`

The user was able to open, edit, and save the file.

**Observation:**

The successful modification demonstrated that the account had sufficient effective permissions to modify the file.

The observed `Authenticated Users: Modify` permission provided an explanation for this behavior.

### Task 7: Configure a Restricted Folder

To demonstrate permission restrictions without modifying the permissions of the C: drive or other critical system locations, a separate folder was created.

The resulting directory structure was:

```
C:\IT-Lab6\
└── Restricted\
    └── Restricted-Test.txt
```

Initially, the folder inherited permissions from its parent directory.

The Advanced Security Settings window showed that the permissions were inherited.

Inheritance was then disabled, and the option to convert inherited permissions into explicit permissions was selected.

This preserved the existing permission entries while allowing them to be modified on the isolated lab folder.

The `Authenticated Users` permission was then changed from Modify to Read & Execute.

The resulting folder permissions were:

| Security Principal  | Permission     |
| ------------------- | -------------- |
| Administrators      | Full Control   |
| SYSTEM              | Full Control   |
| Users               | Read & Execute |
| Authenticated Users | Read & Execute |

**Important security decision:**

No Deny permissions were added. The desired access restriction was achieved by adjusting the Allow permissions.

**Purpose:**

This exercise demonstrated how to safely create an isolated permission boundary and modify inherited permissions without affecting the root of the system drive.

### Task 8: Reproduce an Access Denied Scenario

Signed in as `LabUser` and accessed the Restricted folder.

The following results were observed:

- The user could access the folder.
- The user could open and read `Restricted-Test.txt`.
- The user could not save changes to the file.
- Windows returned a Permission Denied message when attempting to modify it.

**Result:**

The Access Denied scenario was successfully reproduced.

This demonstrated the practical difference between Read & Execute and Modify permissions.

**Key concept:**

A user can have sufficient permissions to access and read a file without having the permissions required to modify it.

### Task 9: Test Explicit Permissions on an Individual File

Created another test file:

`C:\IT-Lab6\Restricted\Explicit-Permission-Test.txt`

During this exercise, an initial file-creation attempt from a normal session was unsuccessful.

The issue was investigated by opening PowerShell with administrative elevation and checking the account's security groups using:

```
whoami /groups
```

The elevated session confirmed that the Administrators group was enabled.

The file was then successfully created through elevated PowerShell:

```
New-Item -Path 'C:\IT-Lab6\Restricted\Explicit-Permission-Test.txt' -ItemType File
```

**UAC observation:**

Windows uses User Account Control (UAC) to distinguish between an administrator account and an application running with administrative privileges.

An administrator account normally operates with a standard, unelevated token until administrative elevation is requested.

This exercise demonstrated why running PowerShell as administrator can be necessary when performing administrative file operations.

#### 9.1 Grant Explicit Modify Permission

Opened the file's Security Properties and added `LabUser` as an individual security principal.

Granted the user the explicit Allow permission:

**Modify**

This permission was applied to the individual test file, not the parent folder.

#### 9.2 Test the Permission

Signed in as `LabUser` and attempted to modify:

`Explicit-Permission-Test.txt`

The user successfully opened, edited, and saved the file.

**Result:**

The explicit Modify permission successfully granted the user additional access to the individual file, despite the more restrictive permissions inherited from its parent folder.

#### 9.3 Remove the Explicit Permission

After successfully testing the permission, returned to the file's Advanced Security Settings.

Removed the explicit `LabUser` permission entry.

The remaining inherited permissions were left unchanged.

**Result:**

The experiment demonstrated that explicit permissions can provide additional access to an individual file without granting broader write access to its parent folder.

### Task 10: Inspect NTFS Permissions Using ICACLS

Used the Windows command-line utility `icacls` to inspect the permissions configured on the Restricted folder and its test file.

Commands used:

```
icacls "C:\IT-Lab6\Restricted"
```

```
icacls "C:\IT-Lab6\Restricted\Explicit-Permission-Test.txt"
```

The Restricted folder returned:

```text
NT AUTHORITY\Authenticated Users:(OI)(CI)(RX)
NT AUTHORITY\SYSTEM:(OI)(CI)(F)
BUILTIN\Administrators:(OI)(CI)(F)
BUILTIN\Users:(OI)(CI)(RX)
```

The test file, while its explicit permission was configured, returned:

```
LAPTOP\LabUser:(M)
NT AUTHORITY\Authenticated Users:(I)(RX)
NT AUTHORITY\SYSTEM:(I)(F)
BUILTIN\Administrators:(I)(F)
BUILTIN\Users:(I)(RX)
```

**Important ICACLS permission abbreviations:**

| Abbreviation | Meaning                                   |
| ------------ | ----------------------------------------- |
| F            | Full Control                              |
| M            | Modify                                    |
| RX           | Read & Execute                            |
| R            | Read                                      |
| W            | Write                                     |
| I            | Permission inherited from a parent object |
| OI           | Object Inherit                            |
| CI           | Container Inherit                         |

**Observations:**

- The `(OI)` and `(CI)` flags on the folder indicated that permissions could propagate to files and subfolders.
- The `LabUser:(M)` entry did not contain the `(I)` flag, confirming that it was an explicit permission.
- The other entries on the test file contained `(I)`, indicating that they were inherited.

After removing the explicit Modify permission, `icacls` was executed again.

The final output confirmed that the `LabUser:(M)` entry was no longer present and that the remaining permissions were inherited.

### Task 11: Final Verification and Cleanup

Performed final checks to confirm that the test account and lab environment remained intact.

Verified the account using:

```
Get-LocalUser -Name "LabUser"
```

The output confirmed that the account still existed and was enabled.

Rechecked the test file using:

```
icacls "C:\IT-Lab6\Restricted\Explicit-Permission-Test.txt"
```

The output confirmed that the explicit Modify permission had been removed.

Finally, signed in using the administrator account and verified access to all three test files.

The lab directory was retained for future reference:

```
C:\IT-Lab6\
│
├── TestFiles\
│   └── Access-Test.txt
│
└── Restricted\
    ├── Restricted-Test.txt
    └── Explicit-Permission-Test.txt
```

The `LabUser` account was also retained.

**Final verification results:**

| Verification                                            | Result |
| ------------------------------------------------------- | ------ |
| LabUser account exists                                  | Passed |
| LabUser account enabled                                 | Passed |
| Restricted folder access restrictions remain configured | Passed |
| Explicit Modify permission removed                      | Passed |
| Inherited permissions remain intact                     | Passed |
| Administrator can access all test files                 | Passed |

## 5. Troubleshooting Scenario

### Scenario: A User Can Read a File but Cannot Modify It

A simulated support scenario involved an employee who could access a shared folder and read its documents but could not save changes.

The troubleshooting approach developed during the lab was:

1. Inspect the affected file's NTFS permissions using `icacls`.
2. Identify explicit and inherited permission entries.
3. Review the employee's security group memberships.
4. Check all applicable Allow and Deny permissions.
5. Confirm whether the employee actually requires modification access.
6. Apply the least-privilege solution.
7. Test the user's access and verify the resulting permissions.

For an individual file, an explicit Modify permission may be appropriate if the employee needs to modify only that document.

For multiple employees who need similar access, assigning permissions to an appropriate security group may be more manageable.

It is also important to distinguish between modifying an existing file and creating new files inside its parent folder, since these operations involve different permission requirements.

## 6. Technical Concepts Learned

### Local Users and Security Groups

Windows local accounts can belong to multiple security groups. Permissions granted through those groups contribute to the account's effective access.

### Principle of Least Privilege

Users should receive only the permissions necessary to perform their assigned responsibilities.

Granting Full Control or unnecessary Modify access increases the potential impact of accidental or unauthorized changes.

### NTFS Permissions

NTFS permissions control access to files and folders. Common permissions include Read, Read & Execute, Write, Modify, and Full Control.

### Permission Inheritance

Folders can pass permissions to their child files and subfolders.

Inheritance helps maintain consistent access control throughout a directory structure.

### Explicit vs. Inherited Permissions

Explicit permissions are assigned directly to an object.

Inherited permissions are received from a parent object.

An individual file can have explicit permissions that provide additional access beyond the permissions inherited from its parent folder.

### UAC and Administrative Elevation

An administrator account does not mean every application automatically runs with administrative privileges.

UAC allows Windows to run applications with elevated privileges when necessary.

### ICACLS

`icacls` is a Windows command-line utility for inspecting and managing NTFS permissions.

It is useful for diagnosing access problems and verifying permission configurations.

## 7. Skills Demonstrated

Through this lab, I demonstrated practical experience with:

- Windows local account administration.
- Local security group investigation.
- NTFS access control.
- File and folder permission management.
- Permission inheritance.
- Explicit permission assignment.
- Access Denied troubleshooting.
- UAC and administrative elevation.
- PowerShell system administration.
- ICACLS permission inspection.
- Least-privilege access management.

## 8. Conclusion

This lab provided practical experience with Windows user and permission management, an important responsibility in IT support and system administration.

The exercises demonstrated how Windows evaluates permissions through individual accounts and security groups, how inheritance affects access to files and folders, and how explicit permissions can be used to grant narrowly scoped access.

A particularly valuable exercise was reproducing an Access Denied scenario, identifying the permission restrictions, and resolving the issue through an explicit permission assigned to an individual file.

The lab also demonstrated the importance of administrative elevation through UAC and the use of PowerShell and `icacls` for permission inspection and verification.

Overall, this exercise strengthened my understanding of Windows access control and provided hands-on experience with troubleshooting file and folder permission issues using both graphical and command-line tools.
