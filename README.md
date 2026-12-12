# Amazon CloudWatch CPU Monitoring & SNS Email Alerting

A hands-on AWS lab demonstrating how to monitor EC2 CPU utilization with **Amazon CloudWatch**, send real-time email alerts through **Amazon SNS**, simulate CPU load using `stress-ng`, and verify alarm state transitions and recovery.

---

## Lab Overview

* **Objective:** Launch an Amazon Linux 2023 EC2 instance, configure an Amazon SNS topic for email notifications, create a CloudWatch Alarm to monitor CPU utilization, simulate a high CPU load using `stress-ng`, verify the email alert, and clean up all resources.
* **Estimated Time:** 20–30 minutes
* **AWS Services Used:**
  * **Amazon EC2** — Compute instance (`t3.micro`, Amazon Linux 2023)
  * **Amazon SNS** — Standard topic and email subscription for alert delivery
  * **Amazon CloudWatch** — Metric alarm monitoring `CPUUtilization`

### Workflow Summary

```text
EC2 Instance (stress-ng CPU spike) ──▶ CloudWatch Alarm (>= 70%) ──▶ Amazon SNS Topic ──▶ Email Notification
```

---

## Prerequisites

* An active AWS account with permissions to manage **EC2**, **SNS**, and **CloudWatch**
* Access to an email inbox to confirm the SNS subscription and receive alerts
* An EC2 key pair (or **EC2 Instance Connect** access)

---

## Step 1: Launch an EC2 Instance (Amazon Linux 2023)

1. Open the **AWS Management Console** and navigate to **EC2 → Instances → Launch instances**.
2. Enter the following details:
   * **Name:** `CloudWatch-Lab-Server`
   * **Application and OS Images (AMI):** Amazon Linux 2023 AMI
   * **Instance type:** `t3.micro` (or your available Free Tier instance type)
   * **Key pair:** Select an existing key pair or create a new one.
   * **Network settings:** Ensure **Allow SSH traffic from** is checked (restrict to *My IP* if preferred).
3. Click **Launch instance**.
4. Wait until the **Instance state** shows **Running** and **Status check** passes (`3/3 checks passed`). Copy the **Instance ID** (e.g., `i-08e409660fa870273`).

![EC2 Instance Running and Status Checks Passed](processClip's/1.png)

---

## Step 2: Create an Amazon SNS Topic and Email Subscription

1. In the AWS Console search bar, search for and open **SNS** (Simple Notification Service).
2. In the left navigation pane, go to **Topics → Create topic**.
3. Configure the topic:
   * **Type:** `Standard`
   * **Name:** `CloudWatch-CPU-Alerts`
4. Click **Create topic**.
5. Inside the newly created topic page, click **Create subscription**.
6. Configure the subscription:
   * **Protocol:** `Email`
   * **Endpoint:** Enter a valid email address you can access right now.
7. Click **Create subscription**.
8. **Important:** Open your email inbox, locate the email titled *AWS Notification - Subscription Confirmation*, and click **Confirm subscription**.
9. Return to the SNS Console and refresh the page to verify the **Status** shows **`Confirmed`**.

![Confirmed Amazon SNS Email Subscription](processClip's/2.png)

---

## Step 3: Create a CloudWatch CPU Alarm

1. In the AWS Console search bar, search for and open **CloudWatch**.
2. In the left navigation pane, navigate to **Alarms → All alarms → Create alarm**.
3. Click **Select metric**:
   * Click **EC2 → Per-Instance Metrics**.
   * Use the search bar to find your `Instance ID` from Step 1.
   * Check the box next to **`CPUUtilization`** for your instance and click **Select metric**.
4. Under **Specify metric and conditions**:
   * **Statistic:** `Average`
   * **Period:** `1 minute` *(shorter period ensures faster lab feedback)*
   * **Threshold type:** `Static`
   * **Whenever CPUUtilization is:** Select **`Greater/Equal >= threshold`** and enter **`70`**.
   * Click **Next**.
5. Under **Configure actions**:
   * **Alarm state trigger:** `In alarm`
   * **Select an SNS topic:** Choose **`Select an existing SNS topic`** and pick **`CloudWatch-CPU-Alerts`**.
   * Click **Next**.
6. Under **Add name and description**:
   * **Alarm name:** `High-CPU-Alarm-Lab`
   * **Alarm description:** `Triggers an SNS email alert when EC2 CPU exceeds 70%.`
   * Click **Next**, review the settings, and click **Create alarm**.
7. Wait 2–3 minutes until the alarm state transitions from **`Insufficient data`** to **`OK`**.

---

## Step 4: Generate CPU Load Using `stress-ng`

1. Connect to `CloudWatch-Lab-Server` via **EC2 Instance Connect** or **SSH**.
2. Install the `stress-ng` utility:

   ```bash
   sudo dnf install -y stress-ng
   ```

3. Verify that the baseline CPU is idle (around `0%–2%`):

   ```bash
   top
   ```

   *(Press `q` to exit `top`.)*

4. Run a self-terminating CPU stress test across all CPU cores for **3 minutes (180 seconds)**:

   ```bash
   stress-ng --cpu $(nproc) --timeout 180s &
   ```

5. Immediately check CPU usage again:

   ```bash
   top
   ```

   * **Verification:** Observe `stress-ng` processes driving `%Cpu(s)` usage near `100%`. Once the 180-second timer finishes, `stress-ng` logs completion and CPU returns to idle (`99.8 id`). Press `q` to exit.

![stress-ng Completion and top Output on EC2](processClip's/4.png)

---

## Step 5: Verify the Alarm and Email Notification

1. Return to the **CloudWatch → Alarms → All alarms** console.
2. Refresh the page after **2–3 minutes**.
   * **Expected Result 1:** The alarm `High-CPU-Alarm-Lab` changes to **`In alarm`** (red), and the metric graph displays CPU spiking above the `70%` threshold line.
3. Open your email inbox.
   * **Expected Result 2:** You receive an email with the subject line starting with **`ALARM: "High-CPU-Alarm-Lab"`** containing the instance details, metric threshold (`70.0`), and breach timestamp.

![CloudWatch Alarm Email Notification](processClip's/5.png)

4. Wait an additional **3–5 minutes** after the 180-second timer ends.
   * Because `--timeout 180s` automatically stops `stress-ng`, CPU utilization drops back to baseline and the alarm timeline transitions from **`In alarm`** (red) back to **`OK`** (green).

![CloudWatch Alarm Graph Showing CPU Spike and Recovery to OK](processClip's/3.png)

---

## Step 6: Clean Up Resources

To avoid unnecessary AWS charges, delete all resources created during this lab:

1. **EC2 → Instances:** Select `CloudWatch-Lab-Server` → **Instance state → Terminate (delete) instance**.
2. **CloudWatch → Alarms:** Select `High-CPU-Alarm-Lab` → **Actions → Delete**.
3. **SNS → Topics:** Select `CloudWatch-CPU-Alerts` → **Delete**.
