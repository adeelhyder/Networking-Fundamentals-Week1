# Week 1 Internship Task: Networking Fundamentals & Network Simulation

This repository contains the deliverables for Week 1 of my networking internship, focusing on core networking principles, IP addressing, and hands-on simulation using industry-standard tools.

## 📋 Objectives
* Understand fundamental computer networking concepts, communication models (OSI/TCP-IP), and network devices.
* Set up and explore **Cisco Packet Tracer** and **GNS3** simulation environments.
* Design and deploy a basic Local Area Network (LAN) topology in both tools.
* Configure static IPv4 addressing and verify end-to-end connectivity using `ping`.
* Document technical configurations, troubleshooting steps, and challenges.

---

## 🛠️ Tools Used
* **Cisco Packet Tracer:** Used for rapid prototyping and initial LAN logical topology design.
* **GNS3 (Graphical Network Simulator-3):** Used for emulating real network hardware with true Cisco IOS images.
* **PuTTY:** Utilized as the terminal emulator for console access to GNS3 nodes.

---

## 🌐 Topology Design & Configuration

### 1. Cisco Packet Tracer LAN
* **Description:** A simple Local Area Network linking end devices through a central switch.
* **Addressing Scheme:** Static IPv4 addressing within the `192.168.1.0/24` subnet.
* **Verification:** Successful ICMP echo requests (`ping`) executed between hosts.

### 2. GNS3 Enterprise LAN Emulation
* **Description:** A physical-layer emulation matching the Packet Tracer logic, utilizing an Ethernet switch node and lightweight virtual PCs (VPCS).
* **Terminal Management:** PuTTY configuration for standard CLI execution.

---

## 📂 Repository Contents
* `Report.pdf`: A comprehensive 3-page technical report covering core theory, interface analysis, and conclusions.
* `Cisco Packet Tracer.pkt`: The live Packet Tracer simulation file.
* `GNS3 Project/`: The complete directory containing GNS3 configuration files.
* `Screenshots/`: Contains high-resolution captures of both topologies and successful ping tests.

---

## 🎯 Key Learning Outcomes & Challenges
* **Outcomes:** Gained practical confidence in subnetting applications, navigating complex GNS3 node configurations, and working directly with device CLIs via PuTTY.
* **Challenges Overcome:** Resolved initialization conflicts between local hypervisors/bridges and the GNS3 VM server to stabilize node emulation.