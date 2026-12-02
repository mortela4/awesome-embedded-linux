# Awesome Embedded Linux [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome#readme)

<div align="center"><img width="500" src="embedded_tux.png" alt="Awesome Embedded Linux"></div>

> A curated list of awesome Embedded Linux resources.

Embedded Linux: Operating systems based on the Linux kernel used in embedded systems such as consumer electronics, in-vehicle infotainment, networking equipment, machine control, industrial automation, navigation equipment, mobile devices, medical instruments, etc.

## Contents

- [Android](#android)
- [Kernel Boot and Bootloaders](#linux-boot)
- [Build systems](#build-systems)
- [Container runtimes](#container-runtimes)
- [Container orchestration systems](#container-orchestration-systems)
- [Cloud infrastructure](#cloud-infrastructure)
- [Cloud provider integration](#cloud-provider-integration)
- [Databases](#databases)
- [Devtools](#devtools)
- [Display servers](#display-servers)
- [Distributions](#distributions)
- [Host-based Intrusion Detection Systems](#host-based-intrusion-detection-systems)
- [Hypervisors](#hypervisors)
- [Init systems](#init-systems)
- [IoT platform integrations](#iot-platform-integrations)
- [Kernel patches](#kernel-patches)
- [Kernel modules](#kernel-modules)
- [Kubernetes](#kubernetes)
- [Kubernetes Edge Computing Platforms](#kubernetes-edge-computing-platforms)
- [Libraries and APIs](#linux-libs)
- [MultiMedia](#multimedia)
- [OTA software updates](#ota-software-updates)
- [Platforms](#platforms) - bootloader+kernel+drivers+(basic)userspace+apps(optionally)
- [Process control systems](#process-control-systems)
- [Tools](#tools)
  - [Kernel-Development Tools](#kernel-development-tools) 
  - [SSH-Tools](#ssh-tools)
  - [SysAdm Tools](#sysadm)
  - [Security-tools](#security-tools)
  - [DeviceTree](#devicetree)
  - [Toolchains](#toolchains)
  - [Misc Tools](#misc-tools)
- [Web servers](#web-servers)
- [Zero configuration networking](#zero-configuration-networking)
- [Books](#books)
- [Blogs](#blogs)
- [Industry Consortiums and Standards](#consortiums-and-standards)
- [Presentations](#presentations)
- [Trainings](#trainings)
  - [General eLinux Training](#general-elinux-training) 
  - [Linux-security](#linux-security)
- [Developer Hubs](#developer-hubs)
  - [SoM/SBC Vendors](#som-sbc-vendors)
- [Related awesome lists](#related-awesome-lists)

## Android
Android and clones/compatibles - both Linux- and AOSP-based.

- [GrapheneOS](https://github.com/GrapheneOS) - privacy focused AOSP-based OS w. strong Android-compatibility.
- [LibrePhone](https://librephone.fsf.org/site/) - Fully opensource Linux-alternative to Android from FSF.


## Linux-boot
This section contains sub-sections covering
* Kernel boot systems for secure and integrity-checked boot
* Bootloader and/or 'BIOS' firmware (i.e. 'bootloaders')
  
### Trusted Firmware and Boot-attestation
- [ARM OP-TEE and TFA](https://github.com/ARM-software) - ARM's own OP-TEE and TFA reference docs and implementation.
- [SCP-firmware](https://gitlab.arm.com/firmware/SCP-firmware) - ARM's reference-code for SCP(="SystemControlProcessor"), a co-processor(Cortex-M or RISC-V typically) initializing power and GPIOs in a SoC/application-processor.

### DeviceTree and DTBs
- [Stubble](https://github.com/canonical/stubble) - BIOS stub to load 'correct' DTB (primarily for ARM64 systems)

### ACPI and BIOS
- [BootableApps](https://github.com/michaelo/bootable-applications) - HOWTO write UEFI-dependent (bootable-)applications. 

### Bootloaders
- [barebox](https://www.barebox.org/) - A bootloader (initially named U-Boot v2) designed for embedded systems.
- [coreboot](https://www.coreboot.org/) - Extended firmware platform that delivers a lightning fast and secure boot experience on modern computers and embedded systems.
- [libreboot](https://libreboot.org/) - coreboot distribution with proprietary software removed.
- [RedBoot](http://ecos.sourceware.org/redboot/) - Complete bootstrap environment for embedded systems.
- [U-Boot](https://www.denx.de/wiki/U-Boot) - The Universal Bootloader.

## Build systems

- [buildroot](https://www.buildroot.org/).
- [Debos](https://github.com/go-debos/debos) - Debian OS builder.
- [ELBE](https://elbe-rfs.org/) - Debian based E.mbedded L.inux B.uild E.nvironment.
- [Isar](https://github.com/ilbers/isar) - Integration System for Automated Root filesystem generation (Debian).
- [LFS](http://www.linuxfromscratch.org/) - Linux system from source code.
- [LTIB](http://savannah.nongnu.org/projects/ltib) - Unmaintained?.
- [mkroot](https://github.com/landley/mkroot).
- [NARD](http://www.arbetsmyra.dyndns.org/nard/) - Specific to Raspberry Pi (compute modules).
- [OpenADK](https://www.openadk.org/).
- [OpenBricks](https://github.com/OpenBricks/openbricks).
- [OpenEmbedded](http://www.openembedded.org/wiki/Main_Page) - Build system used in the [Yocto Project](https://www.yoctoproject.org/).
- [OpenWrt](https://openwrt.org/).
- [picl-k3os-image-generator](https://github.com/sgielen/picl-k3os-image-generator) - Generates images for k3os compatible with various armv8/aarch64/arm64 devices.
- [PTXdist](https://www.ptxdist.org).
- [ARMbian Builder](https://github.com/armbian/build) - Buildscript/system for building ARMbian-distro(i.MX6/7/8/9 supported a.o.)
- [ELBE eBook](https://rootfx.io/book.html) - Learn to build embedded Linux systems w. ELBE(Debian-type rootfs).


## Container runtimes

- [containerd](https://containerd.io/) - An industry-standard container runtime with an emphasis on simplicity, robustness and portability.
- [cri-o](https://cri-o.io/) - Lightweight Container Runtime for Kubernetes.
- [Docker Engine](https://www.docker.com/products/container-runtime) - The Industry-Leading Container Runtime.
- [frakti](https://github.com/kubernetes/frakti) - The hypervisor-based container runtime for Kubernetes.
- [runC](https://github.com/opencontainers/runc) - CLI tool for spawning and running containers according to the OCI specification.

## Container orchestration systems

- [Kubernetes](https://kubernetes.io/) - System for automating deployment, scaling, and management of containerized applications.
- [Nomad](https://www.nomadproject.io/) - Easy-to-use, flexible, and performant workload orchestrator that can deploy a mix of microservice, batch, containerized, and non-containerized applications.
- [okd](https://www.okd.io/) - OKD provides a complete open source container application platform which powers OpenShift (Kubernetes Distribution).
- [OpenShift](https://www.openshift.com/) - A hybrid cloud, enterprise Kubernetes platform to build and deliver better applications faster. Can be run on ARM as well (Kubernetes Distribution).
- [Rancher](https://rancher.com/) - From datacenter to cloud to the edge, Rancher lets you deliver Kubernetes-as-a-Service (Kubernetes Distribution).
- [LazyDocker](https://github.com/jesseduffield/lazydocker) - not actually a container-orchestration tool, but a simplified frontend to Docker/Podman.

## Cloud Infrastructure

- [StarlingX](https://www.starlingx.io/) - StarlingX is a complete cloud infrastructure software stack for the edge used by the most demanding applications in industrial IOT, telecom, video delivery and other ultra-low latency use cases.

## Cloud Provider Integration

- [Azure IoT Edge](https://github.com/Azure/iotedge) - IoT Edge moves cloud analytics and custom business logic to devices so that your organization can focus on business insights instead of data management. Enable your solution to truly scale by configuring your IoT software, deploying it to devices via standard containers, and monitoring it all from the cloud.
- [AWS Edge](https://aws.amazon.com/edge/)
  - [IoT Core](https://aws.amazon.com/iot-core/) - Easily and securely connect devices to the cloud. Reliably scale to billions of devices and trillions of messages.
  - [IoT Device Management](https://aws.amazon.com/iot-device-management) - Register, organize, monitor, and remotely manage connected devices at scale.
  - [IoT Events](https://aws.amazon.com/iot-events/) -  Easily detect and respond to events from IoT sensors and applications.
  - [IoT Greengrass](https://aws.amazon.com/greengrass/) -  Bring local compute, messaging, data management, sync, and ML inference capabilities to edge devices.
  - [Sagemaker Neo](https://aws.amazon.com/sagemaker/neo/) - Train models once, run anywhere with up to 2x performance improvement.
  - [IoT Sitewise](https://aws.amazon.com/iot-sitewise) - Easily collect, organize and analyze data from industrial equipment at scale.
  - [Wavelength](https://aws.amazon.com/wavelength/) - Deliver ultra-low latency applications for 5G devices.
  - [GyroidOS](https://github.com/gyroidos) - IoT-focused Linux-VM; 'linux-in-linux' provides full OS-isolation and security but w/o container-handicaps.

## Databases

- [MongoDB Mobile](https://www.mongodb.com/products/mobile) - NoSQL MongoDB as embedded database for embedded devices (embedded, document-oriented).
- [Raima Database Manager](https://raima.com/raima-database-manager/) - Embedded, cross-platform, small-footprint, in-memory database developed for the IoT and the edge market (embedded, SQL).
- [SQLite](https://www.sqlite.org) - Defacto standard embedded SQL database for mobile phones (embedded, SQL).

## Devtools
Linux-specific development tools.

### Kernel tools
- [KwernelWorkflow](https://kworkflow.org/) - Simplified setup of kernel-dev workflow.

### GPU Tools
- [AMD ROCm](https://rocm.docs.amd.com) - AMD's "ROCm" SDK for GPU low-level LLM programming (a la CUDA).


## Display Servers

- [Enlightenment](http://www.enlightenment.org/) - (wayland, BSD).
- [Mazecompositor](https://github.com/capisce/mazecompositor) -  A 3D qtwayland compositor (wayland, MIT).
- [Mir](https://mir-server.io/) - The fast, open and secure display server for any device (wayland, GPL).
- [SWAY](https://swaywm.org/) - Tiling Wayland compositor (wayland, MIT).
- [Weston](https://gitlab.freedesktop.org/wayland/weston) - Wayland project reference compositor (wayland, MIT).

## Distributions

### Traditional Distributions

- [Aboriginal Linux](http://landley.net/aboriginal/) - DISCONTINUED.
- [Android](https://www.android.com/versions/pie-9-0/).
- [Android (Go edition)](https://www.android.com/versions/go-edition/).
- [Ångström](http://www.angstrom-distribution.org/).
- [Arch Linux ARM](https://archlinuxarm.org/).
- [Clear Linux OS](https://clearlinux.org/) - Open source, rolling release Linux distribution optimized for performance and security, from the Cloud to the Edge, designed for customization, and manageability.
- [ELinOS](https://www.sysgo.com/products/elinos-embedded-linux).
- [Embdebian](http://www.emdebian.org/) - Embedded Debian, DISCONTINUED.
- [Embedded Gentoo](https://wiki.gentoo.org/wiki/Project:Embedded).
- [GoboLinux](https://gobolinux.org/) - Linux distribution redefining the entire filesystem hierarchy (no need for package database) which [runs on ARM](https://github.com/gobolinux/Documentation/wiki/GoboLinux-Embedded).
- [LinRT](https://www.linrt.com/wiki/linrt-bsp-wiki/) - Embedded Linux distribution that uses the FSL Community Yocto Project layers with LinRT proprietary layers for Phytec’s SOMs and Single Board Computers.
- [Mentor Embedded Linux Flex OS](https://www.mentor.com/embedded-software/linux/mel-flex-os/) - Highly customizable and flexible embedded Linux distribution based on the Yocto Project.
- [Mentor Embedded Linux Omni OS](https://www.mentor.com/embedded-software/linux/mel-omni-os/) - Enterprise class binary embedded Linux distribution based on Debian.
- [Moxa Industrial Linux](https://www.moxa.com/en/spotlight/industrial-computing/arm-linux-iiot-edge-gateway-portal/linux)
- [OpenSTLinux](https://www.st.com/en/embedded-software/stm32-mpu-openstlinux-distribution.html) - Yocto Project based Linux Distribution for STM32 multi-core microprocessors (MPU).
- [Sailfish OS](https://sailfishos.org/).
- [SnapGear Embedded Linux](http://www.snapgear.org/).
- [STLinux](https://www.st.com/en/development-tools/stlinux.html) - Linux for STMicroelectronics ARM or ST40 embedded processors.
- [Ubuntu Core](https://www.ubuntu.com/core).
- [Wind River Linux](https://www.windriver.com/products/linux/).

### Container Orchestration Distributions

- [k3os](https://k3os.io/) - Linux distribution designed to remove as much OS maintenance as possible in a Kubernetes cluster. It is specifically designed to only have what is needed to run k3s.
- [metalk8s](https://github.com/scality/metalk8s) - An opinionated Kubernetes distribution with a focus on long-term on-prem deployments.
- [Photon OS](https://vmware.github.io/photon/) - Open source, minimal Linux container host that is optimized for cloud-native applications, cloud platforms and VMware infrastructure but runs on ARM as well. Supports Docker (container runtime) as well as Mesons and Kubernetes (container orchestration).
- [Talos](https://www.talos.dev/) - Talos is a modern OS designed to be secure, immutable, and minimal. Its purpose is to host Kubernetes clusters, so it is tightly integrated with Kubernetes.
- [Pharos](https://k8spharos.dev/) - Deploy and run Kubernetes workloads at any scale on any infrastructure.

### Container Runtime Distributions

- [BalenaOS (formerly ResinOS)](https://www.balena.io/os/) - Operating System tailored for containers, designed for reliability, proven in production. Meant to be used with [OpenBalena](https://www.balena.io/open/) to deploy and manage connected devices and with [BalenaCloud](https://www.balena.io/cloud/) for deploying IoT applications.
- [CoreOS Container Linux](https://coreos.com/os/docs/latest/) - A container-focused OS that's designed for painless management in large clusters.
- [Fedora CoreOS](https://coreos.fedoraproject.org/) - Combines the best of CoreOS Container Linux and Fedora Atomic Host: Automatically updating, minimal, monolithic, container-focused operating system, designed for clusters but also operable standalone, optimized for Kubernetes but also great without it.
- [Linux microPlatform](https://foundries.io/products/#linux) - A minimal Linux distribution built using OpenEmbedded/Yocto providing OTA software updates and a container-based application runtime.
- [Oryx Linux](https://www.toganlabs.com/oryx-linux/) - Long-term maintenance oriented distribution providing a lightweight container runtime engine OryxCMD and Mender integration.
- [OSv](http://osv.io/) - OSv is the versatile modular unikernel designed to run unmodified Linux applications securely on micro-VMs in the cloud or on on-premise bare metal servers.
- [RancherOS](https://rancher.com/rancher-os) - A lightweight, secure Linux distribution, built from containers to run containers well.
- [Torizon](https://labs.toradex.com/projects/torizon) - Linux-based software platform providing a preconfigured Yocto-based Linux distribution, bootloader, OTA service and Docker container runtime.

## Host-based Intrusion Detection Systems

- [AIDE](https://aide.github.io/) - Advanced Intrusion Detection Environment, a file and directory integrity checker.
- [afick](http://afick.sourceforge.net/) - Another File Integrity Checker, monitors changes on the file system and detects intrusions.
- [chrootkit](http://www.chkrootkit.org/) - Checks for rootkits.
- [Open Source Tripwire](https://github.com/Tripwire/tripwire-open-source) - Security and data integrity tool for monitoring and alerting on file & directory changes.
- [OSSEC](https://www.ossec.net/) - The World’s Most Widely Used Host-based Intrusion Detection System.
- [rkhunter](http://rkhunter.sourceforge.net/) - A rootkit hunter.
- [SAMHAIN](https://la-samhna.de/samhain/) - Provides file integrity checking and log file monitoring/analysis, as well as rootkit detection, port monitoring, detection of rogue SUID executables, and hidden processes. 

## Hypervisors

- [ACRN](https://projectacrn.org/) - A flexible, lightweight reference hypervisor, built with real-time and safety-criticality in mind, optimized to streamline embedded development through an open source platform (type 1, bare metal).
- [Cross-OS Hypervisor](https://www.mapusoft.com/cross-os-hypervisor/) - Hypervisor used in the military domain (type 1, bare metal).
- [Crudible Embedded Hypervisor](https://starlab.io/crucible-product/) - Hypervisor for defense systems (type 1, bare metal).
- [Jailhouse](https://github.com/siemens/jailhouse) - Linux-based partitioning hypervisor.
- [L4Re Runtime Environment](https://l4re.org/) - Operating system framework built on top of the Fiasco microkernel and providing user-level infrastructure that includes services (program loading, memory management, virtual machine management, etc.).
- [LxWin](https://www.acontis.com/ja/lxwin.html) - (type 1, bare metal).
- [LynxSecure](https://info.lynx.com/products/lynxsecure-programmable-processor-partitioning-system) - Least privilege real-time separation kernel hypervisor (type 1, bare metal).
- [PikeOS](https://www.sysgo.com/products/pikeos-hypervisor) - Currently (Jan 2019) the only hypervisor worldwide that holds a Common Criteria certification EAL 3+ for its separation performance (type 1, bare metal).
- [QNX Hypervisor](https://blackberry.qnx.com/en/products/hypervisor/index) - (type 1, bare metal).
- [RTS Hypervisor](https://www.real-time-systems.com/product-highlights.html) - (type 1, bare metal).
- [Xen Project Hypervisor](https://xenproject.org/) - (type 1, bare metal).
- [MultiKernel](https://multikernel.io/) - Run multiple, full-fledged Linux OS instances on same CPU (but on separate cores). I.e. this is **NOT** actually a hypervisor technology! 


## Init systems

- [dumb-init](https://github.com/Yelp/dumb-init) - A minimal init system for Linux containers.
- [finit](http://troglobit.com/projects/finit/) - Fast init for Linux systems.
- [minit](http://www.fefe.de/minit/) - A small yet feature-complete init.
- [OpenRC](https://github.com/OpenRC/openrc) - Dependency-based init system that works with the system-provided init program.
- [runit](http://smarden.org/runit/) - A UNIX init scheme with service supervision.
- [systemd](https://github.com/systemd/systemd) - The systemd System and Service Manager.
- [upstart](http://upstart.ubuntu.com/) - Event-based init system.

## IoT platform integrations

- [2019/2020 there existed approx. 600 IoT platforms.](https://iot-analytics.com/iot-platform-companies-landscape-2020/) "IoT" includes domains like healthcare, industry, etc. 
- [Eclipse S-CORE](https://eclipse.dev/score/) - 'Secure-CORE' platform for auomotive and industrial use.
- [IoTDB](https://iotdb.apache.org/) - IoT-specific database solution under Apache Foundation.
- [AvocadoLinux](https://www.avocadolinux.org/) - Ready-made Linux BSPs for most popular 'industrial' SoCs (RPi5, nVidia, NXP), focusing on shipping applications (i.e. no Yocto fumbling).
- [NapiOS](https://napi-x.com/) - 'edge-to-backend' platform for easy sensor-data integration, using 'swupdate' for OTA and 'OverlayFS' for backup/restore/reset. Rockchip RK33/35-focused.


## Kernel patches

- [PREEMPT_RT patch](https://rt.wiki.kernel.org/index.php/Main_Page) - "Controlling a laser with Linux is crazy, but everyone in this room is crazy in his own way. So if you want to use Linux to control an industrial welding laser, I have no problem with you using PREEMPT_RT." -- Linus Torvalds.
- [KMorph](https://github.com/multikernel/kmorph) - Run different kernels on same machine, no containers involved! (e.g. on-the-fly update&takeover)


## Kernel modules

- [AppArmor](https://www.kernel.org/doc/html/v4.15/admin-guide/LSM/apparmor.html) - Linux Security Module that provides MAC style security extension for the Linux kernel.
- [LoadPin](https://www.kernel.org/doc/html/v4.15/admin-guide/LSM/LoadPin.html) - Linux Security Module that ensures all kernel-loaded files (modules, firmware, etc) all originate from the same filesystem, with the expectation that such a filesystem is backed by a read-only device.
- [SELinux](https://www.kernel.org/doc/html/v4.15/admin-guide/LSM/SELinux.html) - Linux Security Module.
- [SMACK](https://www.kernel.org/doc/html/v4.15/admin-guide/LSM/Smack.html) - Linux Security Module providing mandatory access control that includes simplicity in its primary design goals.
- [TOMOYO](https://www.kernel.org/doc/html/v4.15/admin-guide/LSM/tomoyo.html) - Linux Security Module adding name-based MAC to the Linux kernel.
- [Yama](https://www.kernel.org/doc/html/v4.15/admin-guide/LSM/Yama.html) - Linux Security Module that collects system-wide DAC security protections that are not handled by the core kernel itself.

## Kubernetes 

- [Akri](https://github.com/deislabs/akri) - Akri lets you easily expose heterogeneous leaf devices (such as IP cameras and USB devices) as resources in a Kubernetes cluster, while also supporting the exposure of embedded hardware resources such as GPUs and FPGAs.
- [K3s](https://k3s.io/) - The certified Kubernetes distribution built for IoT & Edge computing.
- [microk8s](https://github.com/ubuntu/microk8s) - MicroK8s is a small, fast, single-package Kubernetes for developers, IoT and edge (Ubuntu core/server).
- [minikube](https://github.com/kubernetes/minikube) - minikube implements a local Kubernetes cluster (Linux).

## Kubernetes Edge Computing Platforms

- [Baetyl](https://baetyl.io/en/) - Baetyl, extend cloud computing, data and service seamlessly to edge devices.
- [KubeEdge](https://kubeedge.io/en/) - KubeEdge is built upon Kubernetes and extends native containerized application orchestration and device management to hosts at the Edge.

## Libraries and APIs

- [LibFPrint](https://github.com/Xelef2000/libfprint) - Unified fingerprint-sensor access API.
- [DPDK](https://core.dpdk.org/) - 'DataPlaneDevelopmentKit', for ultra-efficient networking (i.e. using CXL and associated drivers)
- [OpenDDS](https://github.com/OpenDDS/OpenDDS) - opensource DDS-protocol implementation; with distro-libs for arm64-Linux also.
- [CppTimer](https://github.com/berndporr/cppTimer) - C++ wrapper around POSIX (RT-)timers.
- [SimpleBLE](https://simpleble.org/) - BluetoothLE library for embedded (MCU platforms first and foremost).


## MultiMedia

- [VocaLinux](https://vocalinux.com) - Voice-recognition and Control under Linux.


## OTA software updates

- [HERE OTA Connect](https://www.here.com/products/automotive/ota-technology) - Over-the-air software updates for the automotive industry.
- [libostree](https://ostree.readthedocs.io) - Both a shared library and suite of command line tools that combines a "git-like" model for committing and downloading bootable filesystem trees, along with a layer for deploying them and managing the bootloader configuration.
- [Memfault OTA Firmware Updates](https://memfault.com/ota-firmware-updates/) - OTA Update management for devices running any MCU RTOS, Android or Linux.
- [Mender](https://mender.io/) - Open source client-server update manager.
- [RAUC](https://rauc.io/) - Lightweight update client that runs on your Embedded Linux device and reliably controls the procedure of updating your device with a new firmware revision.


## Platforms 
Unified bootloader + kernel + drivers + (basic)userspace + applications(optionally) bundles.
'Basic' userspace may or may not include Wayland/X11-support w. minimum window-manager system (i.e. Weston).

### Desktop-AARCH64
Mostly QualComm SoCs in Chromebooks and PCs.
- [AARCH64-LapTops](https://github.com/aarch64-laptops) - AARCH64-based laptops & pads/handhelds.


### Vendor-supported SoC platforms
- [RZ/G Linux Platform](https://www.renesas.com/eu/en/products/rzg-linux-platform.html) - Renesas' RZ-family (and R-CAR) ARM64-SoC Linux-platform
- [RockChip Linux](https://github.com/linux-rockchip) - RockChip RK35xx a.o. ARM64-SoC Linux support
- [NXP i.MX Linux](https://github.com/nxp-imx) - Linux on i.MX6/7/8/9 SoCs
- [NXP i.MX support](https://github.com/nxp-imx-support) - various tools and libraries for i.MX
- [LibreComputerProject](https://github.com/libre-computer-project) - for most AMLogic SoCs (and some Rockchip).

### Automotive-specific
- [Eclipse LEDA](https://github.com/eclipse-leda) - Yocto for Eclipse LEDA on Linux (NOTE: only userspace!)

### Industrial-specific
- [ARMSoM](https://docs.armsom.org) - Debian/Ubuntu/OpenWRT prebuilt images for various Rockchip RK35xx platforms.
- [GrinnGlobal](https://github.com/grinn-global) - Yocto-distros w. BSP for their ARM32/64 SoMs (Rockchip, Synaptics and i.MX(6))

### RISC-V Specific (or affiliated)
- [RISCstar](https://github.com/riscstar) - RISC-V Linux generally, and secure-boot solutions specifically. See presentations!
- [Banana-Pi](https://docs.banana-pi.org/en/home) - Home to the "Banana-Pi" SpaceMiT-based RISC-V SBC (plus more). Opensource HW&SW!
- [SpacemiT](https://github.com/sanderjo/SpacemiT-K3-X100-A100) - Various info on SpacemiT RISC-V SoCs.


## Process control systems

- [daemontools](http://cr.yp.to/daemontools.html) - Collection of tools for managing services.
- [M/Monit](https://mmonit.com/) - Can monitor and manage distributed computer systems (including their processes), conduct automatic maintenance and repair and execute meaningful causal actions in error situations.
- [s6](https://skarnet.org/software/s6/) - Suite of programs to allow process supervision (a.k.a service supervision).
- [Supervisor](http://supervisord.org/) - A client/server system that allows its users to monitor and control a number of processes.
- [watchdogd](https://github.com/troglobit/watchdogd) - Advanced System & Process Supervisor for (embedded) Linux.


## Tools

### Kernel-Development Tools
- [Review-Prompts](https://github.com/masoncl/review-prompts) - Review kernel patches semi-automatically using chatprompts.
- [Kconfirm](https://github.com/julianbraha/kconfirm) - static check of Kconfig file-hierarchy (Linux-config, Buildroot, Yocto +++)


### SSH-Tools 

#### SSH servers

- [dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) - A relatively small SSH server and client particularly useful for "embedded"-type Linux.
- [sshd](https://www.ssh.com/ssh/sshd/) - Popular OpenSSH server.
- [TinySSH](https://tinyssh.org/) - Minimalistic SSH server which implements only a subset of SSHv2 features.
- [wolfSSH](https://www.wolfssl.com/products/wolfssh/) - Lightweight SSHv2 server library written in ANSI C and targeted for embedded, RTOS, and resource-constrained environments.

#### SSH clients

- [Termius](https://termius.com/) - basic version is free, rest is payware (but, a VERY GOOD tool).


### SysAdm Tools

#### Utils
- [Nemotron](https://developer.nvidia.com/nemotron) - generate custom Bash-extensions(=scripts) using nVidia's "Nemotron" AI-tool.
- [CoreUtils](https://github.com/microsoft/coreutils) - Cross-platform 'coreutils' for WinXX in Rust (run UNIX-scripts in PowerShell)


#### System Config and Control
- [ISD](https://github.com/kainctl/isd) - "Interactive SystemD"; a TUI for using SystemD interactively.
- [WiFiTUI](https://github.com/shazow/wifitui) - TUI for NetworkManager's WiFi-config setup ('nmui' replacement).
- [CronBoard](https://github.com/antoniorodr/Cronboard) - TUI for adding, deleting and monitoring 'cron' jobs.

#### System Monitoring
- [glance](https://nicolargo.github.io/glances/) - 'all-in-one' sysinfo tool w. CLI and web-dashboard, written in Python
- [Perfetto](https://perfetto.dev/) - The very best tracing&monitoring tool for both (ARM-)Linux and Android.

#### Remote Access
- [FreeRDP](https://github.com/FreeRDP) - opensource, multiplatform RDP server and client(s).
- [RustDesk](https://github.com/rustdesk/rustdesk) - remote desktop in Rust!


### Security-tools
- [Wazuh](https://wazuh.com/) - complete security-tools suite.
- [SecurityOnion](https://securityonionsolutions.com/) - same as above, with centraldashboard w. monitoring/logging.
- [pfSense](https://www.pfsense.org/) - "world's most secure firewall".
- [KeePass](https://keepass.info/) - passwords storage solution.
- [OpenVAS](https://www.openvas.org/) - Vulnerability scan/test tool.
- [Snort](https://www.snort.org/) - Network intrusion detection and prevention tool.
- [Zeek](https://zeek.org/) - Network security monitoring.

### Compliance Tools
These are tools that are for security/safety-documentation mainly, 
or to collect SW-info/SBOM-info for such purposes - possibly to provide compliance-documents 
directly(i.e. tool generates report fit for compliance-doc) or indirectly(user converts report into doc).
- [IoT Cypersecurity Compliance](https://github.com/zealience/IoT-Cybersecurity-Compliance/) - EN-18031 compliance checklist.
- [CycloneDX Tools](https://cyclonedx.org/tool-center/) - Tools related to SBOMs primarily in CDX("CycloneDX") format, or to/from conversion thereof.
- [CDXgen](https://cyclonedx.github.io/cdxgen/#/) - Generate various BOMs for (Linux-)SW directly from repositories etc.
- [EN-18031 Vulnerability Checker](https://github.com/zealience/en18031-vulnerability-documentation) - Check SW-projects for (known) CVEs/vulneraibilty, and generate report.


### DeviceTree
- [DTshell](https://github.com/dottspina/dtsh) - list and inspect DT/OF-nodes (works for Zephyr-DTS'es too ...)


### Toolchains

#### Std.C/C++ Support
- [LwMalloc](https://github.com/taehyeon-masu/lwmalloc) - "Lightweight-Malloc", 'malloc()'/'calloc()'/'free()' etc. GlibC-replacement for resource-constrained systems.


### Misc Tools
- [Fzf](https://github.com/junegunn/fzf) - "Fuzzy Finder"; advanced 'find' using fuzzy algorithm(s).
- [Redis Insights](https://redis.io/insight/) - Dashboard/GUI for viewing Redis DB/broker data and inner workings.

#### HW-debug Tools
CANbus tools:
- [CANgaroo](https://github.com/OpenAutoDiagLabs/CANgaroo) - Multi-functional GUI app for both low-level CAN bus analysis as well as high-level data analysis (e.g. CANopen etc.)



### USB

- [UHubCtl](https://github.com/mvp/uhubctl) - Control power on USB-hub ports (ON/OFF/toggle/force-suspend).


## Web servers

- [Apache](http://httpd.apache.org/) - httpd.
- [Barracuda](https://realtimelogic.com/products/barracuda-web-server/) - Optimized for deeply embedded devices in remote-monitoring and control-management applications.
- [Cherokee](http://cherokee-project.com/) - .
- [Hiawatha](https://www.hiawatha-webserver.org/) - An advanced and secure webserver for Unix.
- [lighttpd](https://www.lighttpd.net/) - Designed and optimized for high performance environments and for every server that is suffering load problems.
- [Monkey](http://monkey-project.com/) - Monkey is a lightweight and scalable Web Server with a strong focus on Embedded devices.
- [Mongoose](https://mongoose.ws/) - Embedded web server with a Web UI builder. Provides event-driven non-blocking APIs for TCP, UDP, HTTP, WebSocket, MQTT, and other protocols.
- [nginx](http://nginx.org/) - Web server and reverse proxy server with a strong focus on high concurrency, performance and low memory usage.
- [nostromo](http://www.nazgul.ch/dev_nostromo.html) - nhttpd is a simple, fast and secure HTTP server.
- [sthttpd](https://github.com/blueness/sthttpd) - A simple, small, portable, fast, and secure HTTP server.

## Zero configuration networking

- [Avahi](http://avahi.org/) - Service Discovery for Linux using mDNS/DNS-SD.
- [JmDNS](http://jmdns.sourceforge.net/) - Java implementation of multi-cast DNS and can be used for service registration and discovery in local area networks.

## Books

### System design

- [Building Embedded Linux Systems](https://elinux.org/Building_Embedded_Linux_Systems) - [Book website](https://www.oreilly.com/library/view/building-embedded-linux/9780596529680/).
- [Embedded Linux Primer](https://elinux.org/Embedded_Linux_Primer) - [Book website](http://www.embeddedlinuxprimer.com/).
- [Embedded Linux System Design and Development](https://elinux.org/Embedded_Linux_System_Design_and_Development) - [Book website](https://www.crcpress.com/Embedded-Linux-System-Design-and-Development/Raghavan-Lad-Neelakandan/p/book/9780849340581).
- [Linux for Embedded and Real-time Applications](https://www.elsevier.com/books/linux-for-embedded-and-real-time-applications/abbott/978-0-12-811277-9).
- [Pro Linux Embedded Systems](https://www.springer.com/de/book/9781430272274).

### System programming

- [Advanced Programming in the UNIX Environment](http://www.apuebook.com)
- [The Linux Programming Interface](https://elinux.org/The_Linux_Programming_Interface_-_by_Michael_Kerrisk) - [Book website](https://nostarch.com/tlpi), [free only version](http://man7.org/tlpi/).
- [Linux System Programming](https://www.oreilly.com/library/view/linux-system-programming/9781449341527/).
- [Linux Debugging and Performance Tuning: Tips and Tricks](https://elinux.org/Linux_Debugging_and_Performance_Tuning).

### Kernel development

- [Mastering Linux Kernel Development: A kernel developer's reference manual](https://www.packtpub.com/application-development/mastering-linux-kernel-development)

### Device driver development

- [Essential Linux Device Drivers](https://elinux.org/Essential_Linux_Device_Drivers) - [book website](https://www.elinuxdd.com/).
- [Linux Device Drivers](https://elinux.org/Linux_Device_Drivers) - [book website](http://shop.oreilly.com/product/9780596005900.do), [free only version](https://lwn.net/Kernel/LDD3/).
- [Linux Device Drivers Development: Develop customized drivers for embedded Linux](https://www.packtpub.com/networking-and-servers/linux-device-drivers-development).


### Testing Tools

- [EasyMock](https://github.com/lcarlier/EasyMock) - simplify unit-testing of kernel components and drivers see: [Driver exampe](https://github.com/lcarlier/simpleFifoKernelDriver)
### Heterogenous Processing
Concerns DSP/CPU/MCU-to-MCU/CPU/DSP type communication between heterogenous cores, where 'DSP' can also be FPGA logic.

- [MicroZED Chronicles](https://github.com/ATaylorCEngFIET/MicroZed-Chronicles) - Example code from book on Xilinx 'MicroZED' FPGA board.
- [AutoFPGA](https://github.com/ZipCPU/autofpga) - Generate FPGA design from peripherals description (interconnected by WishBone-bus).


## Blogs

- [HackerBikePacker](https://hackerbikepacker.com/tech/) - lots of instructional info on kernel device-driver development.
- [Popovicu's eLinux and MCU blog](https://popovicu.com/) - Anything from small RISC-V MCUs to RTOSes, to KVM&QEMU on Linux.


## Industry Consortiums and Standards

- [ASA](https://auto-serdes.org/) - Automotive, in-vehicle communications standard at link&phy-layer, used for hi-speed sensor-data aggregation and video IN/OUT-distribution.
- [CentOS Automotive](https://sigs.centos.org/automotive/) - CentOS SIG('SpecialInterestsGroup') for automotive.
- [OpenComputeProject](https://www.opencompute.org) - Cloud and HPC under an opensource umbrella (anything from BMC and bootloaders to cooling and terabit-networking)


## Presentations

- Embedded Linux Conference + OpenIoT Summit Europe 2018 [slides](https://events.linuxfoundation.org/events/elc-openiot-europe-2018/program/slides/) / [video playlist](https://www.youtube.com/playlist?list=PLbzoR-pLrL6qThA7SAbhVfuMbjZsJX1CY)
- Embedded Linux Conference + OpenIoT Summit North America 2018 [video playlist](https://www.youtube.com/watch?v=wirx1SwMlbA&list=PLbzoR-pLrL6qAnHzPdrTxwCUWPja5KnOq)
- Embedded Linux Conference + OpenIoT Summit Europe 2017 [video playlist](https://www.youtube.com/playlist?list=PLbzoR-pLrL6pISWAq-1cXP4_UZAyRtesk)
- Embedded Linux Conference + OpenIoT Summit North America 2017 [video playlist](https://www.youtube.com/playlist?list=PLbzoR-pLrL6pSlkQDW7RpnNLuxPq6WVUR)
- Embedded Linux Conference + OpenIoT Summit Europe 2016 [video playlist](https://www.youtube.com/playlist?list=PLbzoR-pLrL6pRFP6SOywVJWdEHlmQE51q)
- Embedded Linux Conference Europe 2015 [video playlist](https://www.youtube.com/playlist?list=PLGeM09tlguZTP9-9nMQNGiT_2PPFay0Cs)
- Embedded Linux Conference North America 2015 [video playlist](https://www.youtube.com/playlist?list=PLGeM09tlguZTPUxEvsQiDgX0XDjfOL6oR)
- Embedded Linux Conference Europe 2014 [slides](https://elinux.org/ELC_Europe_2014_Presentations)
- Embedded Linux Conference North America 2014 video playlist [slides](https://elinux.org/ELC_2014_Presentations) / [video playlist](https://www.youtube.com/playlist?list=PL_xRWvMmKDbLAOMqMDovw-4F9fEYmf15s)
- Embedded Linux Conference Europe 2013 [slides](https://elinux.org/ELC_Europe_2013_Presentations) / [video playlist](https://www.youtube.com/playlist?list=PLbzoR-pLrL6oxnDyb7IvnNOOBur7z_8tE)
- Embedded Linux Conference North America 2013 [video playlist](https://www.youtube.com/playlist?list=PLbzoR-pLrL6reuY8eZ9S1PRofvdp9O16w)
- Embedded Linux Conference Europe 2012 [slides](https://elinux.org/ELC_Europe_2012_Presentations)
- Embedded Linux Conference North America 2012 [slides](https://elinux.org/ELC_2012_Presentations)
- Embedded Linux Conference Europe 2011 [slides](https://elinux.org/ELC_Europe_2011_Presentations)
- Embedded Linux Conference North America 2011 [slides](https://elinux.org/ELC_2011_Presentations)
- Embedded Linux Conference Europe 2010 [slides](https://elinux.org/ELC_Europe_2010_Presentations)
- Embedded Linux Conference North America 2010 [slides](https://elinux.org/ELC_2010_Presentations)
- Embedded Linux Conference Europe 2009 [slides](https://elinux.org/ELC_Europe_2009_Presentations)
- Embedded Linux Conference North America 2009 [slides](https://elinux.org/ELC_2009_Presentations)
- Embedded Linux Conference Europe 2008 [slides](https://elinux.org/ELC_Europe_2008_Presentations)
- Embedded Linux Conference North America 2008 [slides](https://elinux.org/ELC_2008_Presentations)
- Embedded Linux Conference Europe 2007 [slides](https://elinux.org/ELC_Europe_2007_Presentations)
- Embedded Linux Conference North America 2007 [slides](https://elinux.org/ELC_2007_Presentations)
- Embedded Linux Conference 2006 [slides](https://elinux.org/ELC_2006_Presentations)

## Trainings

### General eLinux Training
- [HackAbone](https://www.hackabone.com/) - Using the TI "BeagleBone" platform(s) as the foundation.

### Linux-security

- [OWASP's security best-practices](https://scriptingxss.gitbook.io/embedded-appsec-best-practices) - GitBook project outlining security 'best practices' from OWASP.


### System

- [Embedded Android (2net)](http://www.2net.co.uk/training/embedded-android).
- [Embedded Android + Automotive (2net)](http://www.2net.co.uk/training/embedded-android-automotive).
- [Embedded Linux Trainging (bootlin)](https://bootlin.com/training/embedded-linux/) - Free slides and lab material, paid sessions.
- [Linux Basics (Linutronix)](https://linutronix.de/en/schulung/linux_anfaenger.php) - From Bootloader to System.
- [Mastering embedded Linux (2net)](http://www.2net.co.uk/training/fast-track-to-embedded-linux).

### Build systems

- [Debian Distribution (Linutronix)](https://linutronix.de/en/schulung/debian_distro.php) - An introduction to ELBE.
- [Embedded Linux development with Buildroot training (bootlin)](https://bootlin.com/training/buildroot/) - Free slides and lab material, paid sessions.
- [Mastering Yocto Project (2net)](http://www.2net.co.uk/training/yocto-project).
- [Yocto (Linutronix)](https://linutronix.de/en/schulung/yocto.php) - An introduction to Yocto.
- [Yocto Project and OpenEmbedded development training (bootlin)](https://bootlin.com/training/yocto/) - Free slides and lab material, paid sessions.

### System programming

- [System programming for embedded Linux (2net)](http://www.2net.co.uk/training/system-programming-linux).

### Kernel and device driver development

- [Embedded Linux device drivers (2net)](http://www.2net.co.uk/training/embedded-linux-device-drivers).
- [Linux kernel and driver development training (bootlin)](https://bootlin.com/training/kernel/) - Free slides and lab material, paid sessions.

### Security

- [Security (Linutronix)](https://linutronix.de/en/schulung/security.php) - Embedded security.
- [Sulka](https://codeberg.org/altidSec/meta-sulka-distro) - Security-focused Yocto-Linux.
- [TrustableSoftwareFramework](https://codethinklabs.gitlab.io/trustable/trustable/index.html) - 'Trustable' core component of TSF.
- [OpenSSF Guides](https://openssf.org/resources/guides/) - Hardening techniques, compiler options to use etc.etc.


### Misc

- [Displaying and rendering graphics with Linux (bootlin)](https://bootlin.com/training/graphics/) - Free slides and lab material, paid sessions.
- [Fastboot (Linutronix)](https://linutronix.de/en/schulung/fastboot.php) - Boot Linux within One Second.
- [Linux Advanced (Linutronix)](https://linutronix.de/en/schulung/linux_advanced.php) - Scheduling mechanisms, real-time, multicore, CPU isolation, IPC development, best practices of application development.
- [Realtime (Linutronix)](https://linutronix.de/en/schulung/realtime_and_more.php) - Linux and Realtime (Preempt-RT).
- [Tracing & Debug (Linutronix)](https://linutronix.de/en/schulung/tracing_and_more.php) - Detailed insight into the Linux Tracing Infrastructure and its powerful features.
- [RcoreOS](https://github.com/rcore-os) - Operating System components written in Rust.


## Developer Hubs

### SoM/SBC Vendors

- [SECO Developer Center](https://developer.seco.com/)

### Linux-on-FPGAs

- [Xilinx Wiki](https://xilinx-wiki.atlassian.net/wiki/spaces/A/overview) - Everything about AMD's Xilinx FPGAs (MPSoC/UltraScale/Zynq).


### Benchmarks and Reviews

- [SBC-Reviews](https://github.com/geerlingguy/sbc-reviews) - Benchmarking popular ARM-SBCs. Also lots of info on Ansible-automation.


### Linux newsreels and gazzetes

- [9to5linux](https://9to5linux.com/) - Everything Linux ...


## Related awesome lists

- [awesome-edge-ai](https://github.com/rcmalli/awesome-edge-ai)
- [awesome-edge-computing](https://github.com/qijianpeng/awesome-edge-computing)
- [Awesome Edge Intelligence](https://github.com/YanLu-nyu/Awesome-Edge-Intelligence)
- [awesome-edge-machine-learning](https://github.com/Bisonai/awesome-edge-machine-learning)
- [awesome-ubuntu-core](https://github.com/fkromer/awesome-ubuntu-core)
- [awesome-yocto-project](https://github.com/fkromer/awesome-yocto-project)

## License

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
