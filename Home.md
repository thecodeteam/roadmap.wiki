2016 Themes
===
1. Persistent applications and containers
2. Container runtimes native with storage
3. Global storage scheduling for all container platforms
4. Two layer scheduling
5. Bare metal provisioning for platforms
6. Applying container management to other containerizations technologies
6. Containers and Enterprise - HA, Clustering, Security, Container Schedulers
7. The many modes of PaaS with Persistence
8. * as {code}
9. Containers != Cloud Native Applications
10. Un-Structured looks like Structured and vice versa

2Q16 Blog Posts
===

Title|Status|Week|Owner
---|---|---|---
Code and Modern Ops|Complete|Apr-1
Docker 1.11 and Swarm|Complete|Apr-18|@clintonskitson
DCOS Launch|Proposed|Apr-18|
REX-Ray 0.3.3 and AWS|Proposed|Apr-18|
REX-Ray 0.3.3, Vagrant and SIOv2|Proposed|Apr-18|
OSS at EMC|Proposed|Apr-25|
Partner Posts|Proposed|Apr-25|
{code} passport|Proposed|Apr-25|
RR 0.4 and Polly 0.1|Proposed|May-2|@clintonskitson
{code} sessions|Proposed|May-2|@kenny
{code} sessions|Proposed|May-2|@jonasrosland
{code} sessions|Proposed|May-2|@codenrhoden
{code} sessions|Proposed|May-2|@clintonskitson
{code} sessions|Proposed|May-2|@cduchesne
State of persistence in the eco-system|Proposed|May-16|
Strategy - Mesos|Proposed||@clintonskitson
Strategy - REX-Ray|Proposed||@clintonskitson
Different flavors of PaaS with persistence|Proposed||
Containers and NFS the right way|Proposed||
Using RackHD with OS, CF, and Docker P2|Proposed||
An Example of CI with {code} projects|Proposed||
Containers and Cloud Native|Proposed||
\*aaS, SD*, and * as {code}|Proposed||


2Q16 OSS Project Roadmap
===

Name|Status|Issues|Description
---|---|---|---
Rancher to Polly|Proposed||Integrate volumes as 1st class
Polly|Active||A storage scheduler for container platforms
libStorage drivers|Approved||Add new drivers to libStorage and migrate existing to 0.4
mesos-module-dvdi into Mesos|Approved||Absorb the dvdi module into Mesos
Application Demos|Proposed||Create demos of applications using persistence features
Integrate persistence into apps|Proposed||Integrate application frameworks into persistence features
PaaS on Mesos with Volumes P2|Approved||Provide persistence for other application platforms on Mesos
SDS Framework|Proposed||Build tool for declaratively managing lifecycle of SDS platforms
RackHD with Mesos|Proposed||Create a framework that provides external hardware resources and manages lifecycle of the hardware resources
RackHD with Docker Machine|Approved||Updates to include de-provisioning
RackHD with Kubernetes|Approved||Machine lifecycle management from k8
Containerized HDFS with persistence|Proposed|||
DSSD and containers|Proposed|||
Volumes working across container platforms|Proposed|||
Frameworks for ECS and ScaleIO|||

1Q16 OSS Project Roadmap
===

Name|Status|Issues|DRI|Description
---|---|---|---|---
RackHD with Docker Machine|Complete|[here](http://blog.emccode.com/2016/03/16/announcing-the-docker-machine-driver-for-rackhd/)|@kacole2|Create plugin for Docker Machine to for consuming physical resources from RackHD
Kubernetes with REX-Ray|Complete|[here](http://blog.emccode.com/2016/03/03/docker-toolbox-with-kubernetes-rex-ray-and-persistent-volumes/)|@clintonskitson|Demo RR with Kubernetes
Jujucharms with ScaleIO|Complete||@drumulonimbus|Enable ScaleIO with Ubuntu Jujucharms
REX-Ray 0.4|Approved||@akutz @clintonskitson|Updates to include security, client/server modes, profiles, and multiple drivers configs
ECS and Cloud Foundry|Complete|[Here](http://blog.emccode.com/2016/01/05/emc-ecs-with-cloud-foundry/)|@spiegela|Create ECS service broker
Docker LibStorage|Active|[Issues](https://github.com/emccode/roadmap/issues?q=is%3Aissue+label%3A%22project%2FDocker+LibStorage%22)|@akutz|Implement an incremental approach to creating libStorage for external Volume Management for Docker and Linux.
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
{code} at EMCW|Proposed|Apr-4|
{code} at EMCW|Proposed|Apr-11|
{code} at EMCW|Proposed|Apr-18|
{code} at EMCW|Proposed|Apr-25|
{code} at EMCW|Proposed|May-1|
Strategy - Mesos|In Progress||@clintonskitson
Strategy - REX-Ray|Proposed||@clintonskitson
Docker Swarm 1.1, Docker Machine, and Persistence|In Progress||@clintonskitson
Different flavors of PaaS with persistence|Proposed||@clintonskitson
Containers and NFS the right way|Proposed||@clintonskitson
State of persistence in the eco-system|Proposed||@clintonskitson
Using RackHD with OS, CF, and Docker P2|Proposed||@kacole2
15Q4 and 16Q1|Proposed||@clintonskitson
An Example of CI with {code} projects|Proposed||@kacole2
Containers and Cloud Native|Proposed||@koensayr
\*aaS, SD*, and * as {code}|Proposed||
Cloud Native Infrastructure|Proposed||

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
DevOps Repo Consolidation|16Q1|Approved|Consolidate things like Puppet modules to one repo