Yes. You can use AWS Systems Manager (SSM) Run Command to update all packages across your 50+ EC2 instances, even when you have a mixture of Ubuntu and Amazon Linux.

You do NOT need Ansible or separate playbooks for each OS.

The best approach is to create one shell script that automatically detects the Linux distribution and runs the appropriate package manager.

## 1. Universal package update script

This script supports:

- Ubuntu 20.04 / 22.04 / 24.04 – `apt`
- Amazon Linux 2 – `yum`
- Amazon Linux 2023 – `dnf`

```

#!/bin/bash

set -e

echo "========== OS INFORMATION =========="

source /etc/os-release

echo "OS: $NAME"
echo "Version: $VERSION_ID"
echo "ID: $ID"

echo "========== PACKAGE UPDATE =========="

case "$ID" in

    ubuntu)
        echo "Ubuntu detected. Updating packages..."

        export DEBIAN_FRONTEND=noninteractive

        apt-get update
        apt-get upgrade -y
        ;;

    amzn)
        echo "Amazon Linux detected."

        if [[ "$VERSION_ID" == "2" ]]; then
            echo "Using YUM..."
            yum update -y
        else
            echo "Using DNF..."
            dnf upgrade -y
        fi
        ;;

    *)
        echo "Unsupported operating system: $ID"
        exit 1
        ;;

esac

echo "========== UPDATE COMPLETED =========="

```

How it works:

| Operating system  | Automatically executes                 |
| ----------------- | -------------------------------------- |
| Ubuntu            | `apt-get update && apt-get upgrade -y` |
| Amazon Linux 2    | `yum update -y`                        |
| Amazon Linux 2023 | `dnf upgrade -y`                       |

## 2. Run it through AWS Console

1. Open AWS Systems Manager.
2. Select Run Command.
3. Click Run command.
4. Under Command document, select `AWS-RunShellScript`.
5. Under Command parameters, paste the script above.
6. Under Targets, choose Specify instance tags or select instances manually.
7. Configure rate control.

[Remotely Run Commands on an EC2 Instance with AWS Systems Manager - Remotely Run Commands on an EC2 Instance with AWS Systems Manager](https://images.openai.com/static-rsc-4/82KNA6EL5qGX7UR2WZItMG65oiGsoAXXhc2OIOqeMeSur3fqDUnZ3WpqG3_7V-ADeKyOGXfpqDD2gfbmIE4FG0Yc_JYJSUiLfJjVMox8U9VM5m1ywYiwlXHHdhJmU_6xXdnh_pNgP2HKjlCo01ulUiRV5ONkRJzIiBz3RlAiAKk?purpose=inline)

[docs.aws.amazon.com](https://docs.aws.amazon.com/hands-on/latest/remotely-run-commands-ec2-instance-systems-manager/remotely-run-commands-ec2-instance-systems-manager.html?utm_source=chatgpt.com)

### Recommended settings for your 50+ EC2 instances

Don't update all production instances simultaneously.

| Setting         | Recommended            |
| --------------- | ---------------------- |
| Concurrency     | 2 instances initially  |
| Error threshold | 1                      |
| Timeout         | 3600 seconds           |
| Target          | Selected EC2 instances |
| Document        | AWS-RunShellScript     |

After testing 2 instances successfully, gradually increase concurrency.

AWS Run Command supports targeting multiple managed nodes and controlling execution concurrency.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Systems Manager+1



## 3. How to monitor the update

After execution:

1. Open Systems Manager → Run Command.
2. Select your Command ID.
3. Open Targets and outputs.
4. Check each EC2 instance's status.
5. Review Standard Output and Standard Error.

You can identify which instances succeeded and which failed.

## 4. Important precautions for production

Before running this on all instances:

- Test on 1–2 non-production EC2 instances.
- Check available disk space using `df -h`.
- Check whether applications depend on specific package versions.
- Package updates can restart services or affect running applications.
- Kernel updates may require a reboot. This script does not automatically reboot.
- Schedule production updates during a maintenance window.

Also ensure all EC2 instances are registered as SSM managed nodes, have the required IAM permissions, and can connect to Systems Manager.

## 5. My recommendation: Build a reusable SSM patching process

For your mixed Ubuntu and Amazon Linux fleet, I'd use this architecture:

AWS Systems Manager

Run Command / Maintenance Windows

AWS-RunShellScript

One universal update script

Ubuntu

APT

Amazon Linux 2

YUM

Amazon Linux 2023

DNF

Execution results

Success / Failed / Pending / Output

One more thing: AWS also has Systems Manager Patch Manager, specifically designed for managing OS patches across large EC2 fleets.

Documentation: [SSM Run Command](https://docs.aws.amazon.com/us_en/systems-manager/latest/userguide/run-command.html?utm_source=chatgpt.com) · [SSM Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager.html?utm_source=chatgpt.com)

My suggestion: Start with Run Command and the universal script. Later, implement Patch Manager with patch baselines and maintenance windows for scheduled fleet-wide patching.