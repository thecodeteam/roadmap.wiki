Industry Trends
===
1. Container to Application Platform progression
  1. Runtime opportunities expand beyond containers
  2. Applications have the value
  3. Enterprise concerns for all workloads, scale, scheduling, HA, clustering, security, protection, and monitoring
  4. Pure-play application platforms
  5. Postponing of standardization
  6. Application stores
2. Persistent storage for applications and containers
  1. Additional use cases are possible with containers
  2. Applications can be storage-aware
  3. Storage as 1st class resource
  4. Storage sprawl for application platforms
  5. Native storage platform support
3. Simplify operating micro-services, applications, and containers as a service
  1. Two layer application scheduling from all
  2. Multiple micro-services managed as a service or application
  3. Distributed persistent applications managed like micro-services
  4. Storage platforms as scale-out persistent applications
4. Platform self-actualization of resources
  1. Bare metal provisioning for application platforms
  2. Container images replace configuration management importance
5. DevOps and Open Source
  1. Enterprises embrace developer oriented approaches to operations unlocking containers, open source software, and automation benefits

Goals
===
1. Make Dell EMC relevant to the DevOps persona
  1. Focus on open source tools and integration to EMCII
  2. Ensure product roadmaps inclusive of projects and open source tools
2. Enable solutions for private cloud deployments of container and application platforms
  1. Embed persistence features with application management
  2. Ensure storage does not play role in decision between application platforms
  3. Enable application platforms to deploy their own physical infrastructure
3. Simplify the management of SDS
  1. Enable Dell EMC storage platforms to be managed as distributed applications

Messaging
===
1. A modern data center uses resources efficiently
  1. DevOps and Open Source
  2. Software-based and Software-defined
2. Integration and standard interfaces win over abstraction
3. Applications get closer to infrastructure
4. Persistent applications thrive in cloud native


Tracked Marketing Events
===
Critical dates to consider for exposing features and functionality of projects.
- 4Q16 US - Dell World
- 1Q17 US - Open Source Leadership Summit, Scale 15x, SXSW, Cloud Native Con + KubeCon EMEA
- 2Q17 US - DockerCon, Dell EMC World, Founders Forum London
- 3Q17 US - Open Source Summit, MesosCon
- 4Q17 US - Founders Forum NYC, Cloud Native Con + KubeCon US

Feb-Apr 2017 OSS Project Roadmap
===
Name|Status|Link|Who|Description
---|---|---|---|---
REX-Ray release|Complete|[0.8](https://github.com/codedellemc/rexray/milestone/13)|@team|Docker plugin, Azure, GCE, S3FS, OpenStack, Digital Ocean
REX-Ray release|Active|[0.9](https://github.com/codedellemc/rexray/milestone/14)|@team|Stability, Security, Usability
K8 and ScaleIO|Complete|[Issue](https://github.com/codedellemc/roadmap/issues/166)|@vladimirvivien|Integrate ScaleIO to K8
REX-Ray Mesos Framework|Unresourced|||Running RR as long-running controller
REX-Ray Kubernetes Daemon Set|Unresourced|||Running RR as long-running controller
Integrate persistence into apps|Unresourced|||Redis, Cassandra
Roadie gear|Unresourced|||Show demo with hardware
InfraKit and RackHD|Unresourced by @team|[in-flight](https://github.com/codedellemc/infrakit.rackhd)|Aaron Spiegel|Deploy bare metal with Docker

CY17Q3 Blog Posts
===
Release Week|Title|Status|Category|Owner
---|---|---|---|---
Jul-03|We'll be at GopherCon, And We're Hiring!|complete|events|@jonas and @vlad
Jul-10|What's new with storage in K8s [1.7](https://github.com/kubernetes/kubernetes/issues?page=1&q=is%3Aissue+is%3Aopen+milestone%3Av1.7&utf8=%E2%9C%93)?|Complete|technical|@kenny and @steve
Jul-17|Data Analytics Using Container Persistence Through SMACK|Complete|technical|@mannyrodp
Jul-24|An Introduction to the ZOP Stack and Kubernetes Instrumentation|Complete|technical|@david
Jul-24|Who's Who in the Container Zoo|active|deep thoughts|@clint
Jul-31|Going (cloud) Native|active|Direct2Dell|@josh
Jul-31|Cassandra in Containers at Large Scale|Committed|technical|@chrisd
Aug-07|Adding Persistent Storage to Prometheus and the ZOP Stack|proposed|technical|@david
Aug-14|Stateful Sets and Persistent Volumes in Kubernetes(101 on Stateful Set showing a Postgres DB using external storage)|Committed|technical|@kenny
Aug-21|REX-Ray with VMware Driver Preview [TBD for VMworld if we have it]|proposed|This or ZenHub for the week|--
Aug-21|How ZenHub Got Us Out of GitHub Issue Hell|proposed|technical|@travis
Aug-28|Do you have what it takes to be a {code} Catalyst?|committed|technical|@jonas
Aug-28|CSI? What are the fundamental technologies in CSI|proposed|technical|@kenny
Aug-28|Where to find us at Software Circus|committed|event|@april
Sept-04|Kubernetes and ScaleIO Updates in 1.7 and 1.8|proposed|technical|@vlad
Sept-04|Where to find us at OS Summit and MesosCon NA|committed|event|@april
Sept-11|REX-Ray 0.10 Release|committed|technical|@kenny
Sept-11|Open Source & Virtual Reality|active|Direct2Dell|@josh
Sept-18|What we learned OS Community Leaders |committed|deep thoughts|@jonas
Sept-25|OpenTracing for Storage Operations in Kubernetes|proposed|technical|@david
Sept-25|DC/OS 1.10, incl RR 0.9 upgrades|Proposed|technical|@steve

Top Tier Ideas

Release Week|Title|Status|Category|Owner
---|---|---|---|---
--|CSI? What are the fundamental technologies in CSI
--|ScaleIO Updates in Kubernetes 1.8 (not till December)|technical|proposed|@kenny
--|Instrumentation of Kubernetes|proposed|technical|@david
--|REX-Ray is easiest way to build a Docker Managed Plugin|proposed|technical|--
--|Using the REX-Ray VMware Driver with Kubernetes|proposed|technical|@kenny
--|What's New with Storage in Kubernetes [1.8](https://github.com/kubernetes/kubernetes/milestone/36) Date TBD|proposed|technical|@steve
--|Scaling Postgres on Kubernetes with ScaleIO ( a post about running Crunchy Data's Postgres Operator with ScaleIO )|proposed|technical|@vlad
--|ZenHub|proposed|technical|@travis


Supplemental Ideas

Release Week|Title|Status|Category|Owner
---|---|---|---|---
--|Minecraft server (new C++ version) running on k8s, using external volume|--|--|--
--|Survey of Kubernetes distros that support bare metal target - can suggest using the result with ScaleIO|--|--|--
--|Digital Ocean Docker Plugin|--|--
--|Docker for Azure|--|--|--
--|REX-Ray for Azure|--|--|--
--|REX-Ray for S3 Fuse|--|--|--
--|REX-Ray for OpenStack|--|--|--
--|REX-Ray for Digital Ocean|--|--|--
--|REX-Ray for OpenStack|--|--|--
--|REX with multiple storage configurations|--|--|
--|Openshift and libStorage|--|--|--
--|Joining lifecycle of app+container+hardware|--|--|--
--|Vault secrets with REX-Ray|--|--|--
--|How to Contribute|--|--|--

CY17Q4 Blog Posts
===
Release Week|Title|Status|Category|Owner
---|---|---|---|---
Oct-02|--|--|--|--
Oct-09|CSI Instrumentation using OpenTracing|proposed|technical|@david
Oct-16|Kubernetes + ScaleIO + Cassandra Speeds and Feeds Post|proposed|technical|@chrisd
Oct-23|--|--|--|--

FY18Q2 May-July 2017 Blog Posts
===
Release Week|Title|Status|Category|Owner
---|---|---|---|---
May-01|REX-Ray 0.9 features and cool stuff, and in the Docker Store|Complete|technical|@kenny
May-01|Pre-DEW: Where to find {code}, session info|Complete|deep thoughts|@amanda
May-08|DEW Blog 01: DevHighFive Project Pravega|Complete|Technical|@Matt & @amanda
May-08|DEW Blog 02: Deep Dive into Security with REX-Ray|Complete|technical|@Travis
May-08|DEW Blog 03: Enterprise Container Adoption Puts Pressure on Storage|Complete|@kenny
May-08|DEW Blog 04: NEW Reference Architecture|Complete|Technical|@mesosphere & @amanda
May-15|Virtual Shutdown week|||
May-15|Cloud Native Storage|Complete|deep thoughts|@clint
May-22|DEW Decks Are Ready|Complete|technical|@kenny
May-29|How to use Dynamic Volume Provisioning with Kubernetes|Complete|technical|@Vlad
Jun-01|Open Organizations Book Launch|Complete|deep thoughts|@jonasrosland
Jun-05|-- | -- |-- | --
Jun-12|Docker for Private Clouds using InfraKit with RackHD|Complete|technical|@Aaron Spiegel
Jun-19|The {code} Community turns 2!|Complete|deep thoughts|@jonasrosland
Jun-19|REX-Ray Filesystem Types and How to Map them|Complete|technical|@travis
Jun-26|Container Storage Architectures: How does Kubernetes, Docker, and Mesos Compare?|Complete|technical|@kenny
Jun-26|REX-Ray 0.9.2 Release and What's New|complete|technical|@kenny
Jul-03|We'll be at GopherCon, And We're Hiring!|complete|events|@jonas and @vlad
Jul-10|What's new with storage in K8s [1.7](https://github.com/kubernetes/kubernetes/issues?page=1&q=is%3Aissue+is%3Aopen+milestone%3Av1.7&utf8=%E2%9C%93)?|Complete|technical|@kenny and @steve
Jul-17|Data Analytics Using Container Persistence Through SMACK|Complete|technical|@mannyrodp
Jul-24|Cassandra in Containers at Large Scale|Committed|technical|@chrisd
Jul-24|Who's Who in the Container Zoo|active|deep thoughts|@clint

FY18Q1 Feb-Apr 2017 Blog Posts
===
Release Week|Title|Status|Category|Owner
---|---|---|---|---
Feb-02|Docker 1.13 Plugin's What's New|Complete|technical|@kenny
Feb-06|DevOps & Laundry|Complete|deep thoughts|@josh
Feb-06|Docker for AWS (EBS/EFS)|Complete|technical|@kenny
Feb-13|Modern Data Center/Reflections Post|Complete|deep thoughts|@clint
Feb-13|Launch of {code} Labs|Complete|deep thoughts|@stephanie
Feb-20|Events in 2017|Complete|events|@amanda
Feb-27|REX-Ray Launch with Docker 1.13 Plugin - 0.8 Release|Complete|technical|@kenny
Feb-27|Scale15x Pre-Show|Complete|events|@stephanie
Mar-06|SXSW and And Josh on Panel Pre-Show|Complete|events|@jonas
Mar-06|Toward a new contract with infrastructure|Complete|deep thoughts|@clint
Mar-13|ScaleIO Has Official Support in Kubernetes 1.6|complete|technical|@vlad
Mar-13|FittedCloud with REX-Ray|complete|community/technical|@jonas
Mar-27|Kubernetes 1.6 storage updates|Complete|technical|@steve
Mar-27|CNCF KubeCon Berlin Pre-Show|Complete|events|@jonas
Mar-27|Dell Tech CNCF Platinum Membership|Complete|deep thoughts|@josh
Apr-03|CNCF KubeCon Berlin Wrap Up and Weave in {code} Success|Complete|deep thoughts|@steve
Apr-10|One Vagrant that rules them all|Complete|technical|@kenny
Apr-10|What is Cloud Native?|Complete|deep thoughts|@clint
Apr-10|{code} at DockerCon and what to expect (include InfraKit)|Complete|events|@jonas
Apr-24|What is Cloud Native Storage?|proposed|deep thoughts|@clint

1Q17 Blog Posts
===
Release Week|Title|Status|Owner
---|---|---|---
Jan-02|2017 Predictions|Complete|@josh
Jan-02|CHQ migration|Complete|@cantbewong
Jan-09|ScaleIO Framework 0.3|Complete|@davidvonthenen
Jan-23|Hello FlexRex |Complete|@cantbewong
Jan-23|REX 0.7|Complete|@cantbewong
Jan-31|{code} Community|Complete|@jonasrosland

4Q16 OSS Project Roadmap
===
Name|Status|Link|Who|Description
---|---|---|---|---
REX-Ray release|Complete|[0.7](https://github.com/codedellemc/rexray/milestone/16)|@cduchesne @akutz @codenrhoden|Ceph, client/agent/controller updates
ScaleIO Mesos Framework|Complete|[0.2](https://github.com/codedellemc/scaleio-framework/milestone/1) [0.3](https://github.com/codedellemc/scaleio-framework/milestone/2)|@dvonthenen|Phase 2 with MVP of SDS management
Monitor ScaleIO with Prometheus|Complete|[Issue](https://github.com/emccode/roadmap/issues/164)|@mux|Build drivers for monitoring SIO with open source tools
Integrate persistence into apps|Unresourced|||Redis, Cassandra
Mesos module libStorage|Unresourced|[Issue](https://github.com/emccode/roadmap/issues/137)|@cantbewong|Integrate libStorage to Mesos through module
Polly 0.2|Unresourced|[Issues](https://github.com/emccode/polly/milestones/0.2.0)||GUI, volume scheduler interface, mesos framework integration
Mesos and external resources|Unresourced|||Add ability to offer volumes and physical resources
Protection for containers|Unresourced|||Introduce protection to container platforms
RackHD with Mesos|Unresourced|||Create a framework that provides external hardware resources and manages lifecycle of the hardware resources
RackHD with InfraKit|Unresourced|||Create integration to allow Docker provisioning through new InfraKit framework


4Q16 Blog Posts
===
Title|Status|Week|Owner
---|---|---|---
RackHD machine driver release & update|Complete|Oct-11|@codenrhoden
ContainerCon Berlin|Complete|Oct-14|
RackHD CLI release & update|Complete|Oct-20|@codenrhoden
REX and cloud native|Complete|Nov-9|@kenny
libStorage and K8|Complete|Nov-16|@kenny
Catalyst Launch|Complete|Dec-5|@jonasrosland
REX-Ray Ceph update|Complete|Dec-5|@kenny
Kubernetes and storage today|Complete|Dec-20|@steve

3Q16 OSS Project Roadmap
===
Name|Status|Link|Who|Description
---|---|---|---|---
ScaleIO Mesos Framework 0.1|Complete|[here](https://blog.codedellemc.com/2016/09/29/scaleio-framework-for-apache-mesos/)|@dvonthenen|Configure persistence on Mesos agents and deploy SIO
Docker Machine and RackHD|Complete|[here](https://blog.codedellemc.com/2016/10/11/rackhd-machine-driver-v0-2-0/)|@codenrhoden|RackHD to include pool provisioning and full orchestration
REX-Ray and libStorage release|Complete|[REX-Ray Milestone](https://github.com/emccode/rexray/milestone/10) [libStorage Milestone](https://github.com/emccode/libstorage/milestone/12)|@akutz @vlad @akirawong @pheng|Iterative updates with drivers for VFS, AWS EC2, AWS EFS
Polly|Unresourced|[Issue](https://github.com/emccode/polly/issues/91)||New caching layer for scale
Monitor ScaleIO and Snap|Complete|[Here](https://blog.emccode.com/2016/07/26/monitoring-emc-scaleio-with-grafana-using-intel-sdis-snap/)|@mux|Integrate SIO and Snap for monitoring


3Q16 Blog Posts
===
Title|Status|Week|Owner
---|---|---|---
ContainerCon Tokyo|Complete|Jul-18|@cantbewong
Snap and ScaleIO|Complete|Jul-25|@mux
Mesos 1.0|Complete|Aug-1|@kcoleman
Drone Nationals|Complete|Aug-8|@mux
RackHD home lab|Complete|Aug-22|@codenrhoden
ScaleIO mesos framework|Complete|Sep-29|@dvonthenen
Minecraft and persistence|Complete|Sep-8|@akirawong @pheng

2Q16 Blog Posts
===

Title|Status|Week|Owner
---|---|---|---
Code and Modern Ops|Complete|Apr-1
Docker 1.11 and Swarm|Complete|Apr-18|@clintonskitson
EMCW Passport|Complete|Apr-25|@mux
Partner Posts|Complete|May-2|
{code} sessions|Complete|May-9|@kenny
EMCW2016 Review|Complete|May-9|@jonasrosland
CF+Mesos (cf summit)|Complete|May-22|@jonasrosland
OSCON2016 Review|Complete|May-22|@cantbewong
Docker 1.12 and storage|Complete|Jun-20|@cduchesne
ECS and collectd|Complete|Jun-27|@mux

2Q16 OSS Project Roadmap
===

Name|Status|Issues|Person|Description
---|---|---|---|---
REX-Ray 0.4|Complete||@akutz|Updates to include security, client/server modes, profiles, and multiple drivers configs
Polly 0.1.1|Complete||@dvonthenen|Stability and usability enhancements
ECS and Collectd|Complete|[Here](https://blog.emccode.com/2016/06/27/monitoring-emc-elastic-cloud-storage-with-grafana/)|@mux and @jonasrosland|Monitor ECS with open source tools
RackHD with Kubernetes|Complete||@codenrhoden|Machine lifecycle management from k8
RackHD with Docker Machine|Complete||@kenny|Updates to include de-provisioning
Polly|Complete||@cantbewong|A storage scheduler for container platforms
libStorage|Complete|[Issues](https://github.com/emccode/roadmap/issues?q=is%3Aissue+label%3A%22project%2FDocker+LibStorage%22)|@akutz|Implement a portable and remotable plugin architecture for storage across open source projects.

1Q16 OSS Project Roadmap
===

Name|Status|Issues|DRI|Description
---|---|---|---|---
RackHD with Docker Machine|Complete|[here](http://blog.emccode.com/2016/03/16/announcing-the-docker-machine-driver-for-rackhd/)|@kacole2|Create plugin for Docker Machine to for consuming physical resources from RackHD
Kubernetes with REX-Ray|Complete|[here](http://blog.emccode.com/2016/03/03/docker-toolbox-with-kubernetes-rex-ray-and-persistent-volumes/)|@clintonskitson|Demo RR with Kubernetes
Jujucharms with ScaleIO|Complete||@drumulonimbus|Enable ScaleIO with Ubuntu Jujucharms
ECS and Cloud Foundry|Complete|[Here](http://blog.emccode.com/2016/01/05/emc-ecs-with-cloud-foundry/)|@spiegela|Create ECS service broker
REX-Ray with Config Mgmt|Complete|[Here](http://blog.emccode.com/2016/02/09/automating-docker-swarm-and-rex-ray-installs-in-gce-with-ansible/)|@codenrhoden|Create plugins for Ansible and Puppet for installing and configuring RR
External Volumes with Mesosphere and CF|Paused|[Issues](https://github.com/emccode/roadmap/labels/project%2FExternal%20Volumes%20with%20Mesosphere%20and%20CF)||Create a special cloud formation template for deploying and configuring RR with Mesosphere

1Q16 Blog Posts
===

Title|Status|Week|Owner
---|---|---|---
CF, ECS, and Service Broker|Complete|Jan-04|@spiegela
REX-Ray 0.3 with VirtualBox|Complete|Jan-04|@clintonskitson
mesos-module-dvdi 0.4.0|Complete|Jan-11|@cantbewong
REX-Ray and Docker Toolbox|Complete|Jan-18|@clintonskitson
Mesos Frameworks + Persistence and PaaS|Complete|Jan-18|@jonasrosland
OpenStack Heat with Docker Swarm and REX-Ray|Complete|Jan-25|@drumulonimbus
Scale conference|Complete|Feb-1|@cantbewong
Docker 1.10 and Volumes|Complete|Feb-1|@kacole2
REX-Ray and Automation|Complete|Feb-8|@codenrhoden
Heard of mesos-playa?|Complete|Feb-8|@clintonskitson
Persistence and Elasticsearch framework for Mesos|Complete|Feb-15|@dvonthenen
Challenges with Containers Part 1|Complete|Feb-22|@koensayr
Kubernetes & REX-Ray|Complete|Feb-22|@clintonskitson
CF and Mesos|Complete|Mar-7|@codenrhoden
RackHD with Docker Machine|Complete|Mar-14|@kacole2
What is juju and storage opp|Complete|Mar-21|@drumonlibus
Code and Modern Operations at EMCW2016|Complete|Mar-28|@clintonskitson

4Q15 OSS Project Roadmap
===

Name|Status|Issues|DRI|Description
---|---|---|---|---
Openstack Fuel Plugin for ScaleIO|Complete|[Here](http://blog.emccode.com/2015/12/15/scaleio-integration-with-mirantis-openstack/)|@adrianmo @msalem2|Finish the Openstack Fuel Plugin for ScaleIO
PaaS on Mesos with Volumes P1|Complete|[Here](http://blog.emccode.com/2016/01/21/highly-available-cassandra-data-services-on-mesos/)|@jonasrosland|Demonstrate other platforms on Mesos for managing applications with persistent storage
RackHD P1|Complete|[Here](http://blog.emccode.com/2015/12/08/introducing-rackhd-automate-bare-metal/)|@kacole2|Support the initial OSS presence for RackHD
Mesos Platform Training|Complete|[Here](https://github.com/emccode/training/tree/master/mesos-workshop)|@cantbewong|Create workshop for Mesos platform including persistent storage
Docker Platform Training 1.9|Complete|[Here](https://github.com/emccode/training/tree/master/docker-workshops/docker-storage-networking)|@kacole2|Update training to include new storage and networking features of the Docker platform
Mesos and Storage Scheduling P2|Complete|[Here](https://github.com/emccode/mesos-module-dvdi/releases/tag/v0.3.0)|@cantbewong @dvonthenen|Updates to mesos-module-dvdi, for containerization and current versions.
Docker Swarm and Persistent Volumes|Complete|[Here](http://blog.emccode.com/2015/11/03/use-docker-swarm-with-a-data-persistence-layer/)|@jonasrosland|Enable and demonstrate the usage of persistent Volumes in Docker Swarm.
REX-Ray 0.3|Complete|[Here](https://github.com/emccode/rexray/releases/tag/v0.3.0)|@akutz|Add REX-Ray drivers and features.
REX-Ray Doc updates|Complete|[Here](http://rexray.readthedocs.org/en/stable/)|@emccode|Update documentation for consumers and devs

4Q15 Blog Posts
===

Title|Status|Owner
---|---|---
Dockercon EU 2015|Complete|@kacole2
4Q15 Projects|Complete|@clintonskitson
RackHD P1|Complete|@kacole2


3Q15 OSS Project Roadmap
===

Name|Status|Issues|DRI|Description
---|---|---|---|---
Docker and Storage Scheduling|Complete|[Issues](https://github.com/emccode/roadmap/issues?q=is%3Aissue+label%3A%22project%2FDocker+and+Storage+Scheduling%22)|@kacole2|Enable a seamless experience for a Hyper-Converged pure Docker platform with ScaleIO as it’s storage layer.
Mesos and Storage Scheduling P1|Complete|[Issues](https://github.com/emccode/roadmap/issues?q=is%3Aissue+label%3A%22project%2FMesos+and+Storage+Scheduling%22)|@cantbewong|Create the ability to consume external volumes with any Mesos framework.
Mesos and Docker Persistent Volumes|Complete|[Issues](https://github.com/emccode/roadmap/issues?q=is%3Aissue+label%3A%22project%2FMesos+and+Docker+Persistent+Volumes%22)|@jonasrosland|Enable persistent storage for containers to be consumed through Volume based storage for Docker.
Cloud Formation and Storage Scheduling|Complete|[Issues](https://github.com/emccode/roadmap/issues?q=is%3Aissue+label%3A%22project%2FCloud+Formation+and+Storage+Scheduling%22)|@drumulonimbus|Enable storage scheduling to be performed for Docker during deployment
REX-Ray 0.2|Complete|[Issues](https://github.com/emccode/roadmap/issues?q=is%3Aissue+label%3A"project%2FREX-Ray+0.2")|@akutz|Updates to include OSS best practices alignment, testing, and framework updates.


Debt
===

Name|Status|Issues|Description
---|---|---|---
Infrastructure Debt|15Q4|Complete|[Issues](https://github.com/emccode/roadmap/labels/debt%2FInfrastructure)|Issues that don't drive value but are necessary
Project Repo Cleanup|15Q4|Complete|
DevOps Repo Consolidation|16Q1|Complete|Consolidate things like Puppet modules to one repo