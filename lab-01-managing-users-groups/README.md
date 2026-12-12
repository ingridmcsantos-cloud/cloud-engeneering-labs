# Lab 01 – Managing Users and Groups in Linux

Hands-on lab on Linux user and group administration, performed on an Amazon EC2 instance (Amazon Linux 2) and accessed remotely via SSH.

> **Course:** AWS Cloud Training · **Lab:** 229 – Users and Groups · **Platform:** Vocareum (AWS Academy)

---

## Overview

The goal of this lab was to practice essential Linux system administration tasks from the command line: creating users, setting passwords, organizing users into groups, and verifying the results in the system files.

## Environment

| Item | Details |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Compute | Amazon EC2 (`t3.micro`) |
| Operating system | Amazon Linux 2 |
| Access method | SSH from macOS Terminal |
| Shell | Bash |
| Version control | Git and GitHub |

## What I Did

1. Connected to the EC2 instance via SSH.
2. Confirmed the working directory with `pwd`.
3. Created multiple user accounts.
4. Set passwords for the new accounts.
5. Created organizational groups: `Sales`, `HR`, `Finance`, `Personnel`, `Shipping`, `Managers` and `CEO`.
6. Assigned each user to the corresponding group.
7. Added `ec2-user` to the lab groups.
8. Verified memberships and configuration in `/etc/passwd` and `/etc/group`.

## Commands Practiced

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `useradd` | Create user accounts |
| `passwd` | Set user passwords |
| `groupadd` | Create groups |
| `usermod -a -G` | Add a user to supplementary groups |
| `cat /etc/passwd` | Inspect user account information |
| `cat /etc/group` | Inspect group information |
| `groups` | Display a user's group memberships |

### Example workflow

```bash
# Create a user and set a password
sudo useradd -m <username>
sudo passwd <username>

# Create a group
sudo groupadd Sales

# Add the user to the group (append, keeping existing groups)
sudo usermod -a -G Sales <username>

# Verify
groups <username>
cat /etc/group | grep Sales
```

> `-a` (append) must be used together with `-G`. Without it, `usermod -G` **replaces** the user's supplementary groups instead of adding to them.

## Evidence

Screenshots of the commands and outputs are in the [`screenshots/`](./screenshots) folder.

**1. Creating users and setting passwords**

![User creation](screenshots/01-user-creation.png)

**2. Validating the new users in `/etc/passwd`**

![User validation](screenshots/02-user-validation-passwd.png)

**3. Creating groups**

![Group creation](screenshots/03-group-creation.png)

**4. Adding `ec2-user` to all groups and verifying membership**

![ec2-user group membership](screenshots/04-ec2-user-all-groups.png)

## Key Takeaways

- Managing users and groups on a cloud-based Linux server.
- How group membership relates to access permissions.
- Verifying changes by reading system files (`/etc/passwd`, `/etc/group`).
- Connecting to and operating a remote instance over SSH.

<!-- Optional: add a real issue you ran into and how you solved it. -->

## Next Steps

- File permissions and ownership (`chmod`, `chown`).
- Controlling access with `sudo` and the `sudoers` file.
- AWS IAM users, groups and policies.

## References

Resources provided in the lab:

- [Amazon EC2 Instance Types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)
- [Amazon Machine Images (AMIs)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [Status Checks for Your Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)
- [Amazon EC2 Service Limits](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-resource-limits.html)
- [AWS Training and Certification](https://aws.amazon.com/training/)
