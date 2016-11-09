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
1. Make EMC relevant to the DevOps persona
  1. Focus on open source tools and integration to EMCII
  2. Ensure product roadmaps inclusive of projects and open source tools
2. Enable solutions for private cloud deployments of container and application platforms
  1. Embed persistence features with application management
  2. Ensure storage does not play role in decision between application platforms
  3. Enable application platforms to deploy their own physical infrastructure
3. Simplify the management of SDS
  1. Enable EMC storage platforms to be managed as distributed applications

Messaging
===
1. A modern data center uses resources efficiently
  1. DevOps and Open Source
  2. Software-based and Software-defined
2. Infrastructure in a modern data center is operated as applications
  1. All workloads- stateful and stateless
  2. Satisfies the hierarchy of needs
3. EMC software helps you get there quicker

Tracked Marketing Events
===
Critical dates to consider for exposing features and functionality of projects.
- 4Q16 US - DellWorld
- 1Q17 EU - DockerCon
- 2Q17 US - EMCW, OSCON, MesosCon, DockerCon
- 3Q17 EU - OSCON, MesosCon
- 4Q17 US - KubeCon

4Q16 OSS Project Roadmap
===
Name|Status|Link|Who|Description
---|---|---|---|---
K8 and libStorage|Active|[Issue](https://github.com/emccode/roadmap/issues/133)|@cantbewong|Integrate libStorage to K8
REX-Ray release|Active|[0.7](https://github.com/codedellemc/rexray/milestone/16)|@cduchesne|Ceph, Digital Ocean, OpenStack, architecture updates
ScaleIO and container platforms|Active||@clintonskitson|Influence formal SIO supported solutions
Monitor ScaleIO with Prometheus|Active|[Issue](https://github.com/emccode/roadmap/issues/164)|@mux|Build drivers for monitoring SIO with open source tools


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
ContainerCon Tokyo|Complete|Jul-18|@contbewong
Snap and ScaleIO|Complete|Jul-25|@mux
Mesos 1.0|Complete|Aug-1|@kcoleman
Drone Nationals|Complete|Aug-8|@mux
RackHD home lab|Complete|Aug-22|@codenrhoden
RackHD machine driver release & update|Proposed|Aug-22|@codenrhoden
RackHD CLI release & update|Proposed|Aug-29|@codenrhoden
ScaleIO mesos framework|Proposed|Aug-29|@dvonthenen
Minecraft and persistence|Proposed|Sep-4
REX-Ray AWS EBS and EFS|Proposed|Sep-4|EBS enhanced, EFS community contributed
Storage strategy|Proposed||@clintonskitson
K8 and libStorage|Proposed||@vladimirvivien
Polly 0.1.1|Proposed||@cduchesne
RR 0.4 and libStorage 0.1|Active||@akutz



4Q16 OSS Project Roadmap
===
Name|Status|Issues|Who|Description
---|---|---|---|---
libStorage and REX-Ray release|Proposed|[Issues](https://github.com/emccode/libstorage/milestones/0.2.0)|@cduchesne @akutz @vlad @codenrhoden|Drivers, Containerization, Docker plugin updates, driver decentralization
ScaleIO Mesos Framework|Proposed||@dvonthenen|Lifecycle of ScaleIO platform
Integrate persistence into apps|Proposed||@dvonthenen|Redis, Cassandra
Monitoring|Proposed||@mux|monitoring something
Mesos module libStorage|Proposed|[Issue](https://github.com/emccode/roadmap/issues/137)|@cantbewong|Integrate libStorage to Mesos through module
Polly 0.2|Unresourced|[Issues](https://github.com/emccode/polly/milestones/0.2.0)||GUI, volume scheduler interface, mesos framework integration
Mesos and external resources|Unresourced|||Add ability to offer volumes and physical resources
Docker and libStorage|Unresourced|||Storage native to platforms
Mesos and libStorage|Unresourced|||Storage native to platforms
Rkt and libStorage|Unresourced|||Storage native to platforms
Protection for containers|Unresourced|||Introduce protection to container platforms
RackHD with Mesos|Unresourced|||Create a framework that provides external hardware resources and manages lifecycle of the hardware resources
Rancher to Polly|Unresourced|||Integrate volumes as 1st class
REX-Ray CI with platforms|Unresourced|||Nightly testing of REX-Ray with capable platforms

4Q16 Blog Posts
===

Title|Status|Week|Owner
---|---|---|---
Docker Plugin updates|Proposed||
REX-Ray is easiest way to build a plugin|Proposed||
Mesos manages ScaleIO|Proposed||
Redis and Cassandra with persistence|Proposed||
Getting native with libStorage and Mesos|Proposed||
Docker for Mac and external volumes|Proposed||
Volumes work across application platforms|Proposed||
Joining lifecycle of app+container+hardware|Proposed||
OSS at EMC|Proposed||
An Example of CI with {code} projects|Proposed||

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