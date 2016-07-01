Goals
===
1. Enable open source infrastructure and integration to EMCII
2. Storage does not play role in decision between application platforms
3. Applications on platforms can natively be storage aware
4. Application platforms can deploy their own physical infrastructure
5. EMC storage platforms can be managed as applications

Themes
===
1. Application platforms and the Enterprise - HA, Clustering, Security, Container Schedulers, Protection, Monitoring
2. Persistent applications and containers
3. Storage features and implementation common among container runtimes and schedulers
4. EMC storage platforms are just scale-out persistent applications
5. Two layer application scheduling from all
6. Bare metal provisioning for application platforms
7. Applying container management to other containerizations technologies
8. * as {code}

OSS Goal and Theme Timelines
===
Critical dates to consider for exposing features and functionality of projects.
- 4Q16 US - DellWorld
- 1Q17 EU - DockerCon
- 2Q17 US - EMCW, OSCON, MesosCon, DockerCon
- 3Q17 EU - OSCON, MesosCon

Goal|Projects|Theme|2Q16|3Q16|4Q16|1Q17|2Q17|3Q17
---|---|---|---|---|---|---|---|---
1|[REX-Ray](https://github.com/emccode/rexray/milestones)|Features|X|||||
1||Security||X||||
1|[libStorage](https://github.com/emccode/libstorage/milestones)|Core|X|X||||
1||Embed Upstream|X|X|X|||
1||Drivers||X|X|||
1||Features||||X|X|
1||Scalability||||X|X|
1||Availability||||X||
1||Security|||||X|
2|[Polly](https://github.com/emccode/polly/milestones)|Features|X|||X|X|
2||Core||X||||
2||Usability|||X|||
2||Availability||||X||
2||Tenancy|||||X|
2||Security|||||X|
2||Scalability||||||X
3|Persistent Applications with storage|||X|X|||
4|RackHD in platforms||||X|X|X|
5|ScaleIO as a persistent application|||||X|X|
1|Protection|||||||X
1|Monitoring|||||||X

Partner Activity
===
Partner|2Q16|3Q16|4Q16|1Q17|2Q17
---|---|---|---|---|---
Rancher|X|X|||
Mesosphere||X|X||
Docker||||X|X
Google|X||||
CoreOS||X|||
Hashicorp|||||X


2H16 OSS Product Roadmap
===
Name|Status|Issues|Description
---|---|---|---
libStorage 0.2|Proposed|[Issues](https://github.com/emccode/libstorage/milestones/0.2.0)|Service and client auth, encryption with volumes, storage pools, dynamic service configuration, drivers
libStorage 0.3|Proposed|[Issues](https://github.com/emccode/libstorage/milestones/0.3.0)|
Polly 0.2|Proposed|[Issues](https://github.com/emccode/polly/milestones/0.2.0)|GUI, volume scheduler interface, mesos framework integration
Polly 0.3|Proposed|[Issues](https://github.com/emccode/polly/milestones/0.3.0)|Scalability, security
REX-Ray 0.5|Proposed|[Issues](https://github.com/emccode/rexray/milestones/0.5.0)|Security, tenancy
SDS Framework|Proposed||Build tool for declaratively managing lifecycle of SDS platforms
Mesos and external resources|Proposed||Add ability to offer volumes and physical resources
Docker and libStorage|Proposed||Storage native to platforms
Mesos and libStorage|Proposed||Storage native to platforms
Rkt and libStorage|Proposed||Storage native to platforms
Integrate persistence into apps|Proposed||Integrate application frameworks into persistence features
Protection for containers|Proposed||Introduce protection to container platforms
RackHD with Mesos|Proposed||Create a framework that provides external hardware resources and manages lifecycle of the hardware resources
Rancher to Polly|Proposed||Integrate volumes as 1st class
REX-Ray CI with platforms|Proposed||Nightly testing of REX-Ray with capable platforms
libStorage to Snap|Proposed||Instrumentation for storage infrastructure

2H16 Technical Marketing Roadmap
===

Name|Status|Issues|Description
---|---|---|---
Product presentation updates|Proposed||
Application Demos|Proposed|||Create demos of applications using persistence features
EU - DockerCon, MesosCon, OSCON|Proposed||
EMC {code} Summit|Proposed||
OSS and your customers|Proposed||

2H16 Blog Posts
===

Title|Status|Week|Owner
---|---|---|---
REX-Ray and/or libStorage|Proposed||@clintonskitson
Introducing a ScaleIO framework for Mesos|Proposed|
Volume scheduling for schedulers|Proposed|
Docker for Mac and external volumes|Proposed|
Volumes work across application platforms|Proposed|
Joining lifecycle of app+container+hardware|Proposed|
OSS at EMC|Proposed||
State of persistence in the eco-system|Proposed||
Strategy - Mesos|Proposed||
Strategy - REX-Ray|Proposed||
Different flavors of PaaS with persistence|Proposed||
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
K8 and libStorage|Active|Jul-7|@vladimirvivien
Polly 0.1.1|Active|Jul-11|@cduchesne
RR 0.4 and libStorage 0.1|Active|Jul-11|@akutz
RackHD CLI|Proposed||@codenrhoden
Mesos and libStorage|Proposed||@cantbewong
REX-Ray and AWS|Active||@mux
Portable storage driver framework|Proposed||
{code} sessions|Proposed||@clintonskitson
{code} sessions|Proposed||@cduchesne

2Q16 OSS Project Roadmap
===

Name|Status|Issues|Person|Description
---|---|---|---|---
REX-Ray 0.4|Active||@akutz|Updates to include security, client/server modes, profiles, and multiple drivers configs
libStorage and Kubernetes|Active||@vladimivivien|Integrate libstorage to k8
RackHDCLI|Active||@codenrhoden|Functional CLI for RackHD management and integration opporunities
mesos-module-libstorage|Active||@cantbewong|Create new module for libstorage integration
Polly 0.1.1|Active||@dvonthenen|Stability and usability enhancements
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