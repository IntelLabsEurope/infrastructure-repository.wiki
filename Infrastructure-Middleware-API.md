The Infrastructure Middleware API exposes OCCI API to retrieve Infrastructure Information:

List of Kind:

=== List of Kind ===
(Top-Down list from pop to physical resources)

{| class="wikitable"
|-
! Kind !! Endpoint !! Description !! Properties !! Action
|-
| PoP || /pop/ || Point of presence || 
* occi.epa.pop.id (immutable)
* occi.epa.pop.name 
* occi.epa.pop.odl_url
* occi.epa.pop.odl_name
* occi.epa.pop.odl_password 
* occi.epa.pop.lon
* occi.epa.pop.lat
* occi.epa.pop.graph_db_url
* occi.epa.timestamp (immutable)
|| GET, POST, PUT, DELETE
|-
| PoP link || /pop/link/ || Link between two POPs ||
* occi.epa.label (immutable)
* occi.epa.pop.source
* occi.epa.pop.destination
* occi.epa.pop.bw_Gps
* occi.epa.pop.bw_util_Gps
* occi.epa.pop.roundtrip_time_sec
* occi.epa.pop.interface
* occi.epa.pop.ip_address
* occi.epa.timestamp (immutable)
* occi.epa.pop.protocol
* occi.epa.pop.type
* occi.epa.pop.netmask
|| GET, POST, PUT, DELETE
|-
| Stack || /pop/<pop_id>/stack/ || Openstack Stack || 
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** status
** parameters
** timeout
** action
** raw_template
** heat_controller_id
** resources 
|| GET
|-
| Stack link || /pop/<pop_id>/stack/link/ || Link between a stack and its resources ||
* occi.epa.label (immutable)
|| GET
|-
| Vm || /pop/<pop_id>/vm/ || Virtual Machine || 
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** vm_state
** availability_zone
** ramdisk_id
** instance_type_id
** cleaned
** vm_mode
** reservation_id
** disable_terminate
** default_swap_device
** hostname
** launched_on
** display_description
** key_data
** power_state
** default_ephemeral_device
** progress
** project_id
** root_device_name
** node
** ephemeral_gb
** access_ip_v6
** access_ip_v4
** kernel_id
** key_name
** internal_id
** user_id
** project_id
** image_id
** task_state
** root_gb
** locked
** locked_by
** memory_mb
** vcpus
** architecture
** ports
|| GET
|-
| Vm link || /pop/<pop_id>/vm/link/ || Link between a vm and its resources (Volume, Port etc.) ||
* occi.epa.label (immutable)
|| GET
|-
| Volume || /pop/<pop_id>/volume/ || Cinder volume || 
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** migration_status
** availability_zone
** replication_extended_status
** replication_status
** snapshot_id
** ec2_id
** mountpoint
** size
** user_id
** attach_time
** attached_host
** display_description
** cinder-volume
** project_id
** status
** volume_type_id
** provider_location
** consistencygroup_id
** source_vol_id
** provider_auth
** instance_uuid
** bootable
** attach_status
** encryption_key_id
** replication_driver_data
|| GET
|-
| Volume link || /pop/<pop_id>/volume/link/ || Link with cinder volume service and snapshot ||
* occi.epa.label (immutable)
|| GET
|-
| Net || /pop/<pop_id>/net/ || Neutron network || 
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** status
** subnets:
*** host_routes
*** dns_name_server
*** ip_version
*** shared
*** cidr
*** name
** admin_state_up
** segmentation_id
** is_dynamic
** physical_network
** dhcp_agent_id
** shared
** network_type
|| GET
|-
| Port || /pop/<pop_id>/port/ || Neutron port || 
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** status
** vif_type
** admin_state_up
** network_id
** ip_address
** vif_details
** driver
** vnic_type
** subnet_id
** device_owner
** mac_address
** segment
** device_id
|| GET
|-
| Port link || /pop/<pop_id>/port/link/ || Link between port, networks, floating IP, pci device (in case of PCI passthrough) ||
* occi.epa.label (immutable)
|| GET
|-
| Snapshot || /pop/<pop_id>/snapshot/ || Cinder snapshot ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** status
** volume_type_id
** user_id
** display_description
** volume_size
** encryption_key_id
** provider_location
** volume_id
** progress
** project_id
|| GET
|-
| Floating IP ||/pop/<pop_id> /floatingip/ || Neutron Floating IP || 
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** router_id
** network_id
** fixed_port_id
** subnet_id
** floating_ip_address
** mac_address
** port_id
|| GET
|-
| Floating IP link || /pop/<pop_id>/floatingip/link/ || Link between floating ip and its network ||
* occi.epa.label (immutable)
|| GET
|-
| Router || /pop/<pop_id>/router/ || Neutron virtual router ||
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** status
** l3_agent_id
** enable_snat
** gw_port_id
** admin_state_up
** ports
|| GET
|-
| Router link || /pop/<pop_id>/router/link/ || Link between router and its interfaces ||
* occi.epa.label (immutable)
|| GET
|-
| Controller Service || /pop/<pop_id>/controller-service/ || Openstack Service (Nova, Glance, Cinder, Heat, Neutron) ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** endpoints:
*** admin
*** internal
*** public
** extra:
*** name
*** description
|| GET
|-
| Controller Service link || /pop/<pop_id>/controller-service/link/ || Link between Openstack service and the machine where is hosted ||
* occi.epa.label (immutable)
|| GET
|-
| Hypervisor || /pop/<pop_id>/hypervisor/ || Hypervisor used by Nova Compute || 
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** current_workload
** stats
** pci_stats
** vcpus_used
** vcpu
** supported_instances
** hypervisor_type
** local_gb_used
** host_ip
** numa_topology
** cpu_usage
** cpus
** memory_mb
** cpu_info:
*** arch
*** model
*** vendor
*** features
*** topology
** running_vms
** free_disk_gb
** disk_available_at_least
** hypervisor_version
** local_gb
** free_ram_gb
** memory_mb_used
|| GET
|-
| Hypervisor link || /pop/<pop_id>/hypervisor/link/ || Link between hypervisor and the machine where it is running on ||
* occi.epa.label (immutable)
|| GET
|-
| Cinder Volume || /pop/<pop_id>/cinder-volume/ || Cinder Volume service ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** disabled
** disabled_reason
** report_count
** availability_zone
|| GET
|-
| Cinder Volume link || /pop/<pop_id>/cinder-volume/link/ || Link between Cinder Volume service and the machine where it is running on ||
* occi.epa.label (immutable)
|| GET
|-
| Machine || /pop/<pop_id>/machine/ || Physical machine || 
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** OSRelease
** DMIProductName
** cpuset
** DMIBoardAssetTag
** online_cpuset
** DMIChassisVersion
** Architecture
** LinuxCGroup
** DMIBoardName
** DMIChassisVendor
** DMIBIOSVendor
** DMIBoardVendor
** OSVersion
** DMIBIOSDate
** DMIBIOSVersion
** complete_cpuset
** HostName
** DMIChassisAssetTag
** OSName
** DMISysVendor
** allowed_cpuset
** local_memory
** DMIProductVersion
** Backend
|| GET
|-
| Machine link || /pop/<pop_id>/machine/link/ || Link between Machine and NUMA node (if NUMA architecture) or Bridge and Socket (if No NUMA architecture)||
* occi.epa.label (immutable)
|| GET
|-
| NUMA Node || /pop/<pop_id>/numanode/ || NUMA node ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** cpuset
** complete_cpuset
** os_index 
** local_memory
** nodeset
** allowed_nodeset
|| GET
|-
| NUMA node link || /pop/<pop_id>/numanode/link/ || Link between NUMA node and Bridge or Socket ||
* occi.epa.label (immutable)
|| GET
|-
| PCI Bridge || /pop/<pop_id>/bridge/ || PCI Bridge ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** bridge_type
** pci_busid
** pci_link_speed
** os_index
** depth
** bridge_pci
** pci_type
|| GET
|-
| Bridge link || /pop/<pop_id>/bridge/link/ || Link between PCI bridge and PCI devices connected to it ||
* occi.epa.label (immutable)
|| GET
|-
| PCI Device || /pop/<pop_id>/pcidev/ || PCI Device ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** pci_link_speed
** pci_type
** pci_busid
** os_index
|| GET
|-
| PCI Device link || /pop/<pop_id>/pcidev/link/ || Link between PCI Device and respective OS device ||
* occi.epa.label (immutable)
|| GET
|-
| OS Device || /pop/<pop_id>/osdev/ || OS Device (allowed type: Compute, Network, Storage) ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** osdev_type
** name
** mac_address
** SRIOV
** Numvfs
** Totvfs
** DPDK
|| GET
|-
| OS Device link || /pop/<pop_id>/osdev/link/ || Right now only Network device can have connection to SDN physical switch  ||
* occi.epa.label (immutable)
|| GET
|-
| Socket || /pop/<pop_id>/socket/ || Socket ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** allowed_cpuset
** CPUModel
** CPUFamilyNumber
** CPUVendor
** cpuset
** complete_cpuset
** CPUModelNumber
|| GET
|-
| Socket link || /pop/<pop_id>/socket/link/ || Link between socket and cache node ||
* occi.epa.label (immutable)
|| GET
|-
| Cache || /pop/<pop_id>/cache/ || Cache ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** cache_type
** cpuset
** complete_cpuset
** cache_associativity
** cache_linesize
** online_cpuset
** depth 
** cache_size
|| GET
|-
| Cache link || /pop/<pop_id>/socket/link/ || Link to other cache nodes of lower levet or to Core ||
* occi.epa.label (immutable)
|| GET
|-
| Core || /pop/<pop_id>/core/ || Physical Core ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** allowed_cpuset
** cpuset
** complete_cpuset
** online_cpuset
** os_index
|| GET
|-
| Core link || /pop/<pop_id>/core/link/ || Link to Process Units node ||
* occi.epa.label (immutable)
|| GET
|-
| PU || /pop/<pop_id>/pu/ || Processing unit ||
* occi.epa.hostname (immutable)
* occi.epa.pop (immutable)
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** vendor_id
** clflush size
** cpuset
** cpu cores
** bogomips
** online_cpuset
** apicid
** fpu_exception
** stepping
** cache_alignment
** cpu_family
** microcode
** os_index
** core_id
** id
** wp
** cache_size
** cpuid_level
** complete_cpuset
** fpu
** allowed_cpuset
** flags
** initial_apicid
** model_name
** siblings
** model
** physical id
** cpu mhz
** address sizes
|| GET
|-
| Switch || /pop/<pop_id>/switch/ || Physical SDN switch ||
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** hardware
** ip-address
** manufacturer
** serial-number
** software
** switch-features:
*** capabilities
*** max_buffers
*** max_tables
|| GET
|-
| Switch link || /pop/<pop_id>/switch/link/ || Link between Switch and its interfaces controlled by ODL ||
* occi.epa.label (immutable)
|| GET
|-
| Switch Interface || /pop/<pop_id>/switch-interface/ || Switch interface controlled by ODL controller ||
* occi.epa.timestamp (immutable)
* occi.epa.name (immutable)
* occi.epa.category (immutable)
* occi.epa.pop_id (immutable)
* occi.epa.pop (immutable)
* occi.epa.resource_type (immutable)
* occi.epa.attributes: (immutable)
** advertised-features
** configuration
** current-feature
** current-speed": 10000000, 
** flow-capable-node-connector-statistics
*** bytes
**** received
**** transmitted
*** collision-count
*** duration
**** nanosecond
**** second
*** packets
**** received
**** transmitted
*** receive-crc-error
*** receive-drops
*** receive-errors
*** receive-frame-error 
*** receive-over-run-error
*** transmit-drops
**** transmit-errors
** hardware-address
** maximum-speed
** peer-features
** port-number
** state
*** blocked
*** link-down
*** live 
** supported
|| GET
|-
| Switch Interface link || /pop/<pop_id>/switch-interface/link/ || Link between Switch Interface and Network card of Physical Node ||
* occi.epa.label (immutable)
|| GET
|}

= API Usage Details =

== PoP Level information ==

=== /-/ GET ===
Retrieve the list of kinds
* Usage Example
 curl -X GET http://localhost:8888/-/ --header "Accept: application/occi+json"
* Sample response
[[File:Response.json.txt | Sample response]]

=== /pop/ GET ===
Retrieve the list of PoPs
* Usage Example
 curl -X GET http://localhost:8888/pop/ --header "Accept: application/occi+json"
* Sample response
 [
   {
     "actions": [], 
     "attributes": {}, 
     "identifier": "/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
     "kind": {
       "attributes": {
         "occi.epa.pop.graph_db_url": "muttable", 
         "occi.epa.pop.id": "immutable", 
         "occi.epa.pop.lat": "muttable", 
         "occi.epa.pop.lon": "muttable", 
         "occi.epa.pop.name": "muttable", 
         "occi.epa.pop.odl_name": "muttable", 
         "occi.epa.pop.odl_password": "muttable", 
         "occi.epa.pop.odl_url": "muttable", 
         "occi.epa.timestamp": "immutable"
       }, 
       "location": "/pop/", 
       "related": [
         "http://schemas.ogf.org/occi/core#resource"
       ], 
       "scheme": "http://schemas.ogf.org/occi/epa#", 
       "term": "pop", 
       "title": "Point of Presence"
     }, 
     "links": [], 
     "mixins": []
   }
 ]

=== /pop/{pop_id} GET ===
Retrieve the single PoP
* Usage Example 
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.pop.graph_db_url": "http://neo4j:intel_tnova@134.191.243.7:7474/db/data/", 
    "occi.epa.pop.lat": "53.3720513", 
    "occi.epa.pop.lon": "-6.5130686999999625", 
    "occi.epa.pop.name": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop.odl_name": "admin", 
    "occi.epa.pop.odl_password": "admin", 
    "occi.epa.pop.odl_url": "http://134.191.243.7:9001/restconf/operational/", 
    "occi.epa.timestamp": 1434538341.071382
  }, 
  "identifier": "/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
  "kind": {
    "attributes": {
      "occi.epa.pop.graph_db_url": "muttable", 
      "occi.epa.pop.id": "immutable", 
      "occi.epa.pop.lat": "muttable", 
      "occi.epa.pop.lon": "muttable", 
      "occi.epa.pop.name": "muttable", 
      "occi.epa.pop.odl_name": "muttable", 
      "occi.epa.pop.odl_password": "muttable", 
      "occi.epa.pop.odl_url": "muttable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/pop/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "pop", 
    "title": "Point of Presence"
  }, 
  "links": [], 
  "mixins": []
 }

=== /pop/ POST ===
Insert new PoP
* Usage Example
 curl -X POST http://localhost:8888/pop/ --header "Accept: application/occi+json" --header "Content-Type: text/occi" --header 'Category: pop; scheme="http://schemas.ogf.org/occi/epa#"; class="kind"' 
 -d  'X-OCCI-Attribute: occi.epa.pop.name="Demokritos" X-OCCI-Attribute: occi.epa.pop.lat=53.3720513 X-OCCI-Attribute: occi.epa.pop.lon=-6.5130686999999625 
 X-OCCI-Attribute: occi.epa.pop.graph_db_url="http://neo4j:intel_tnova@localhost:7474/db/data/" X-OCCI-Attribute: occi.epa.pop.odl_url="http://localhost:9001/restconf/operational/" 
 X-OCCI-Attribute: occi.epa.pop.odl_name="admin" X-OCCI-Attribute: occi.epa.pop.odl_password="admin"'
* Sample response
 OK

=== /pop/{pop_id} PUT ===
Update PoP
* Usage Example
 curl -X PUT http://localhost:8888/pop/c47e3080-e64f-4aba-b14f-53f4049da3ff --header "Accept: application/occi+json" --header "Content-Type: text/occi" --header 'Category: pop; scheme="http://schemas.ogf.org/occi/epa#"; class="kind"' 
 -d  'X-OCCI-Attribute: occi.epa.pop.name="Demokritos" X-OCCI-Attribute: occi.epa.pop.lat=53.3720513 X-OCCI-Attribute: occi.epa.pop.lon=-6.5130686999999625 
 X-OCCI-Attribute: occi.epa.pop.graph_db_url="http://neo4j:intel_tnova@localhost:7474/db/data/" X-OCCI-Attribute: occi.epa.pop.odl_url="http://localhost:9001/restconf/operational/" 
 X-OCCI-Attribute: occi.epa.pop.odl_name="admin" X-OCCI-Attribute: occi.epa.pop.odl_password="admin"'
* Sample response
 {
  "actions": [], 
  "attributes": {}, 
  "identifier": "/pop/c47e3080-e64f-4aba-b14f-53f4049da3ff", 
  "kind": {
    "attributes": {
      "occi.epa.pop.graph_db_url": "muttable", 
      "occi.epa.pop.id": "immutable", 
      "occi.epa.pop.lat": "muttable", 
      "occi.epa.pop.lon": "muttable", 
      "occi.epa.pop.name": "muttable", 
      "occi.epa.pop.odl_name": "muttable", 
      "occi.epa.pop.odl_password": "muttable", 
      "occi.epa.pop.odl_url": "muttable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/pop/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "pop", 
    "title": "Point of Presence"
  }, 
  "links": [], 
  "mixins": []
 }

=== /pop/{pop_id} DELETE ===
Delete PoP
* Usage Example 
 curl -X DELETE http://localhost:8888/pop/c47e3080-e64f-4aba-b14f-53f4049da3ff --header "Accept: application/occi+json" --header "Content-Type: text/occi" --header 'Category: pop; scheme="http://schemas.ogf.org/occi/epa#"; class="kind"'
* Sample Response 
 OK

=== /pop/link/ GET ===
Get list of PoP Links
* Usage Example
 curl -X GET http://localhost:8888/pop/link/ --header "Accept: application/occi+json" --header "Content-Type: text/occi"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pop/link/85b0bc30-dff0-4399-8435-4fb2ed6a39ea", 
    "kind": {
      "attributes": {
        "occi.epa.label": "immutable", 
        "occi.epa.pop.bw_Gps": "muttable", 
        "occi.epa.pop.bw_util_Gps": "muttable", 
        "occi.epa.pop.destination": "muttable", 
        "occi.epa.pop.interface": "muttable", 
        "occi.epa.pop.ip_address": "muttable", 
        "occi.epa.pop.netmask": "muttable", 
        "occi.epa.pop.protocol": "muttable", 
        "occi.epa.pop.roundtrip_time_sec": "muttable", 
        "occi.epa.pop.source": "muttable", 
        "occi.epa.pop.type": "muttable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pop/link/", 
      "related": [
        "http://schemas.ogf.org/occi/core#link"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "poplink", 
      "title": "Link between a POP and another POP"
    }, 
    "mixins": [], 
    "source": "/pop/90aacbc4-72b1-4ce8-9591-134af76d49a7", 
    "target": "/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4"
  }
 ]

=== /pop/link/ POST ===
Create PoP link
* Usage Example
 curl -X POST http://localhost:8888/pop/link/ --header "Accept: application/occi+json" --header "Content-Type: text/occi" --header 'Category: poplink; scheme="http://schemas.ogf.org/occi/epa#"; class="kind"' 
 -d 'X-OCCI-Attribute: occi.epa.pop.interface="Interface0" X-OCCI-Attribute: occi.epa.pop.protocol="MPLS" X-OCCI-Attribute: occi.epa.pop.type="Egress" X-OCCI-Attribute: occi.epa.pop.source="Ethernet"
 X-OCCI-Attribute: occi.epa.pop.bw_Gps=100 X-OCCI-Attribute: occi.epa.pop.ip_address="200.202.200.3" X-OCCI-Attribute: occi.epa.pop.netmask="255.255.255.0" X-OCCI-Attribute: occi.epa.pop.destination="20.30.30.2"
 X-OCCI-Attribute: occi.epa.pop.bw_util_Gps=49.8 X-OCCI-Attribute: occi.epa.pop.roundtrip_time_sec=0.023 X-OCCI-Attribute: occi.core.source="http://localhost:8888/pop/90aacbc4-72b1-4ce8-9591-134af76d49a7" 
 X-OCCI-Attribute: occi.core.target="http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4"'
* Sample response
 OK

=== /pop/link/{pop_link_id} GET ===
Get PoP Link
* Usage Example 
 curl -X GET http://localhost:8888/pop/link/85b0bc30-dff0-4399-8435-4fb2ed6a39ea --header "Accept: application/occi+json" --header "Content-Type: text/occi"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.label": "is_connected_to", 
    "occi.epa.pop.bw_Gps": "100", 
    "occi.epa.pop.bw_util_Gps": "49.8", 
    "occi.epa.pop.destination": "20.30.30.2", 
    "occi.epa.pop.interface": "Interface0", 
    "occi.epa.pop.ip_address": "200.202.200.3", 
    "occi.epa.pop.netmask": "255.255.255.0", 
    "occi.epa.pop.protocol": "MPLS", 
    "occi.epa.pop.roundtrip_time_sec": "0.023", 
    "occi.epa.pop.source": "Ethernet", 
    "occi.epa.pop.type": "Egress", 
    "occi.epa.timestamp": 1434701892.961004
  }, 
  "identifier": "/pop/link/85b0bc30-dff0-4399-8435-4fb2ed6a39ea", 
  "kind": {
    "attributes": {
      "occi.epa.label": "immutable", 
      "occi.epa.pop.bw_Gps": "muttable", 
      "occi.epa.pop.bw_util_Gps": "muttable", 
      "occi.epa.pop.destination": "muttable", 
      "occi.epa.pop.interface": "muttable", 
      "occi.epa.pop.ip_address": "muttable", 
      "occi.epa.pop.netmask": "muttable", 
      "occi.epa.pop.protocol": "muttable", 
      "occi.epa.pop.roundtrip_time_sec": "muttable", 
      "occi.epa.pop.source": "muttable", 
      "occi.epa.pop.type": "muttable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/pop/link/", 
    "related": [
      "http://schemas.ogf.org/occi/core#link"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "poplink", 
    "title": "Link between a POP and another POP"
  }, 
  "mixins": [], 
  "source": "/pop/90aacbc4-72b1-4ce8-9591-134af76d49a7", 
  "target": "/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4"
 }

=== /pop/link/{pop_link_id} PUT ===
UPDATE PoP Link
* Usage Example
 curl -X PUT http://localhost:8888/pop/link/85b0bc30-dff0-4399-8435-4fb2ed6a39ea --header "Accept: application/occi+json" --header "Content-Type: text/occi" --header 'Category: poplink; scheme="http://schemas.ogf.org/occi/epa#"; class="kind"'  -d 'X-OCCI-Attribute: occi.epa.pop.interface="Interface0" X-OCCI-Attribute: occi.epa.pop.protocol="MPLS" X-OCCI-Attribute: occi.epa.pop.type="Egress" X-OCCI-Attribute: occi.epa.pop.source="Ethernet"
 X-OCCI-Attribute: occi.epa.pop.bw_Gps=100 X-OCCI-Attribute: occi.epa.pop.ip_address="130.202.200.3" X-OCCI-Attribute: occi.epa.pop.netmask="255.255.255.0" X-OCCI-Attribute: occi.epa.pop.destination="20.30.30.2"
 X-OCCI-Attribute: occi.epa.pop.bw_util_Gps=69.8 X-OCCI-Attribute: occi.epa.pop.roundtrip_time_sec=0.05 X-OCCI-Attribute: occi.core.source="http://localhost:8888/pop/90aacbc4-72b1-4ce8-9591-134af76d49a7" 
 X-OCCI-Attribute: occi.core.target="http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4"'
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.label": "is_connected_to", 
    "occi.epa.pop.bw_Gps": "100", 
    "occi.epa.pop.bw_util_Gps": "69.8", 
    "occi.epa.pop.destination": "20.30.30.2", 
    "occi.epa.pop.interface": "Interface0", 
    "occi.epa.pop.ip_address": "130.202.200.3", 
    "occi.epa.pop.netmask": "255.255.255.0", 
    "occi.epa.pop.protocol": "MPLS", 
    "occi.epa.pop.roundtrip_time_sec": "0.05", 
    "occi.epa.pop.source": "Ethernet", 
    "occi.epa.pop.type": "Egress", 
    "occi.epa.timestamp": 1434701892.961004
  }, 
  "identifier": "/pop/link/85b0bc30-dff0-4399-8435-4fb2ed6a39ea", 
  "kind": {
    "attributes": {
      "occi.epa.label": "immutable", 
      "occi.epa.pop.bw_Gps": "muttable", 
      "occi.epa.pop.bw_util_Gps": "muttable", 
      "occi.epa.pop.destination": "muttable", 
      "occi.epa.pop.interface": "muttable", 
      "occi.epa.pop.ip_address": "muttable", 
      "occi.epa.pop.netmask": "muttable", 
      "occi.epa.pop.protocol": "muttable", 
      "occi.epa.pop.roundtrip_time_sec": "muttable", 
      "occi.epa.pop.source": "muttable", 
      "occi.epa.pop.type": "muttable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/pop/link/", 
    "related": [
      "http://schemas.ogf.org/occi/core#link"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "poplink", 
    "title": "Link between a POP and another POP"
  }, 
  "mixins": [], 
  "source": "/pop/90aacbc4-72b1-4ce8-9591-134af76d49a7", 
  "target": "/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4"
 }

=== /pop/link/{pop_link_id} DELETE ===
Delete PoP
* Usage Example
 curl -X DELETE http://localhost:8888/pop/link/85b0bc30-dff0-4399-8435-4fb2ed6a39ea --header "Accept: application/occi+json" --header "Content-Type: text/occi" --header 'Category: poplink; scheme="http://schemas.ogf.org/occi/epa#"; class="kind"'
* Sample response
 OK

== Virtual Resources ==
In order to call the following API you need to specify the PoP ID that you want to query.

=== /pop/{pop_id}/stack/ GET ===
Get list of stacks
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/stack/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/stack/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "stack", 
      "title": "Stack"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/stack/link/7fe39371-1379-4162-9deb-e904c4f2dc43->11404672-e7e8-4c2d-90c2-2865b9db57e5", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/stack/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "stacklink", 
          "title": "Link between a stack and its resources"
        }, 
        "mixins": [], 
        "source": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
        "target": "/port/11404672-e7e8-4c2d-90c2-2865b9db57e5"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/stack/link/7fe39371-1379-4162-9deb-e904c4f2dc43->355f6acb-02fc-4591-a512-aadbf466e08f", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/stack/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "stacklink", 
          "title": "Link between a stack and its resources"
        }, 
        "mixins": [], 
        "source": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
        "target": "/vm/355f6acb-02fc-4591-a512-aadbf466e08f"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/stack/link/7fe39371-1379-4162-9deb-e904c4f2dc43->77b8756e-068e-4cd2-9737-4ca22057fed5", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/stack/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "stacklink", 
          "title": "Link between a stack and its resources"
        }, 
        "mixins": [], 
        "source": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
        "target": "/net/77b8756e-068e-4cd2-9737-4ca22057fed5"
      }
    ], 
    "mixins": []
  }
 ]

=== /pop/{pop_id}/stack/{stack_id} GET ===
Get a stack
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/stack/7fe39371-1379-4162-9deb-e904c4f2dc43 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"status\": \"COMPLETE\", \"parameters\": {\"parameters\": {\"private_net_name\": \"test_net\", \"public_net\": \"external\", \"private_net_cidr\": \"10.11.12.0/24\"}, 
 \"resource_registry\": {\"resources\": {}}}, \"heat_controller_id\": \"789aba3889444127a9624f4b7e5b5509\", \"timeout\": 60, \"action\": \"CREATE\", \"status_reason\": \"Stack CREATE completed successfully\", 
 \"resources\": [\"355f6acb-02fc-4591-a512-aadbf466e08f\", \"d56ecfea-6f8a-4a2c-9a1b-a836cf2fe422\", \"77b8756e-068e-4cd2-9737-4ca22057fed5\", \"11404672-e7e8-4c2d-90c2-2865b9db57e5\"], 
 \"raw_template\": {\"heat_template_version\": \"2014-10-16\", \"description\": \"HOT template to create a DPI\\n\", \"parameters\": {\"private_net_name\": {\"type\": \"string\", 
 \"description\": \"Name of private network to be created\"}, \"public_net\": {\"type\": \"string\", \"description\": \"ID or name of public network for which floating IP addresses will be allocated\\n\"}, 
 \"private_net_cidr\": {\"type\": \"string\", \"description\": \"Private network address (CIDR notation)\"}}, \"resources\": {\"server1_port1\": {\"type\": \"OS::Neutron::Port\", \"properties\": 
 {\"network_id\": {\"get_resource\": \"private_net\"}, \"fixed_ips\": [{\"subnet_id\": {\"get_resource\": \"private_subnet\"}}]}}, \"private_subnet\": {\"type\": \"OS::Neutron::Subnet\", \"properties\": 
 {\"network_id\": {\"get_resource\": \"private_net\"}, \"cidr\": {\"get_param\": \"private_net_cidr\"}}}, \"private_net\": {\"type\": \"OS::Neutron::Net\", \"properties\": {\"name\": {\"get_param\": \"private_net_name\"}}}, 
 \"server1\": {\"type\": \"OS::Nova::Server\", \"properties\": {\"image\": \"cirros\", \"name\": \"Inspection\", \"flavor\": \"m1.tiny\", \"networks\": [{\"port\": {\"get_resource\": \"server1_port1\"}}]}}}}}", 
    "occi.epa.category": "orchestration", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "test", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "stack", 
    "occi.epa.timestamp": 1434629231.209124
  }, 
  "identifier": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/stack/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "stack", 
    "title": "Stack"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "has_resource"
      }, 
      "identifier": "/stack/link/7fe39371-1379-4162-9deb-e904c4f2dc43->11404672-e7e8-4c2d-90c2-2865b9db57e5", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/stack/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "stacklink", 
        "title": "Link between a stack and its resources"
      }, 
      "mixins": [], 
      "source": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
      "target": "/port/11404672-e7e8-4c2d-90c2-2865b9db57e5"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "has_resource"
      }, 
      "identifier": "/stack/link/7fe39371-1379-4162-9deb-e904c4f2dc43->355f6acb-02fc-4591-a512-aadbf466e08f", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/stack/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "stacklink", 
        "title": "Link between a stack and its resources"
      }, 
      "mixins": [], 
      "source": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
      "target": "/vm/355f6acb-02fc-4591-a512-aadbf466e08f"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "has_resource"
      }, 
      "identifier": "/stack/link/7fe39371-1379-4162-9deb-e904c4f2dc43->77b8756e-068e-4cd2-9737-4ca22057fed5", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/stack/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "stacklink", 
        "title": "Link between a stack and its resources"
      }, 
      "mixins": [], 
      "source": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43", 
      "target": "/net/77b8756e-068e-4cd2-9737-4ca22057fed5"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/vm/ GET ===
Get list of VMs
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/vm/ --header "Accept: application/occi+json"
* Sample response
[[File:SampleVmResponse.json.txt]]

=== /pop/<pop_id>/vm/{vm_id} GET ===
Get VM
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/vm/ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"vm_state\": \"active\", \"internal_id\": null, \"availability_zone\": \"nova\", \"ramdisk_id\": \"\", \"instance_type_id\": \"2\", \"cleaned\": 0, \"vm_mode\": null, 
 \"reservation_id\": \"r-r1fob1wj\", \"disable_terminate\": 0, \"user_id\": \"d719c3652ff64911a3c896e9c11f53e3\", \"default_swap_device\": null, 
 \"hostname\": \"test-ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa\", \"launched_on\": \"controller\", \"display_description\": \"test\", 
 \"key_data\": \"ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDEgQInSaN3A0Tod6rxGjAkP+rkXUOz6oXZwknoysof7NpFgBDbMiL5KyVPX0NEZUGTdZZgQaLu2ildcFZOQ4IWeczCF0JJa2LlluqvJU0tQbvpDupJHiRVV8lNxJBg
 Tivz7EOw71ICzUrhGm5aPmJ0XNTPYdCNKASviDnj4IPLBjmBv+mQQyC/aIVbXTYAS1rRzEcJRpZvFZy0VWmxlnmitmejM7DvNoPPeHE720L/nQpEBV0F+EZ7vhjqwtLKDubBPw+FC5hwMGRWeKtOxWqPaWGwn0YSY2Ula3BKmOYt8s96UYkTUFheJ7Vie6wnjcriSDfYdh8L9uMNMbIB3Yqx 
 Generated- by-Nova\\n\", \"power_state\": 1, \"default_ephemeral_device\": null, \"progress\": 0, \"project_id\": \"b6488d1a9ff34bcfb3f95d0d4399b0b3\", \"root_device_name\": \"/dev/vda\", \"node\": \"controller\", 
 \"ephemeral_gb\": 0, \"access_ip_v6\": null, \"access_ip_v4\": null, \"kernel_id\": \"\", \"key_name\": \"odl-keypair\", \"image_id\": \"83da27be-a376-4920-ab3a-812473258cfd\", \"host\": \"controller\", 
 \"ephemeral_key_uuid\": null, \"task_state\": null, \"shutdown_terminate\": 0, \"cell_name\": null, \"root_gb\": 20, \"locked\": 0, \"locked_by\": null, \"launch_index\": 1, \"memory_mb\": 2048, \"vcpus\": 1, 
 \"architecture\": null, \"auto_disk_config\": 1, \"os_type\": null, \"config_drive\": \"\", \"ports\": [\"f18a3c74-e3de-4271-9284-e47af46471ba\"]}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "test-ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "vm", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/vm/ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/vm/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "vm", 
    "title": "Virtual Machine"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "has_port"
      }, 
      "identifier": "/vm/link/ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa->f18a3c74-e3de-4271-9284-e47af46471ba", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/vm/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "vmlink", 
        "title": "Link between a vm and its resources"
      }, 
      "mixins": [], 
      "source": "/vm/ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa", 
      "target": "/port/f18a3c74-e3de-4271-9284-e47af46471ba"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "deployed_on"
      }, 
      "identifier": "/vm/link/ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa->hypervisor-2", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/vm/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "vmlink", 
        "title": "Link between a vm and its resources"
      }, 
      "mixins": [], 
      "source": "/vm/ee3fa7b8-ad1f-46c7-8944-b7dc2640dcaa", 
      "target": "/hypervisor/hypervisor-2"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/port/ GET ===
Get list of Ports
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/port/ --header "Accept: application/occi+json"
* Sample response
[[File:SamplePortResponse.json.txt]]

=== /pop/{pop_id}/port/{port_id} GET ===
Get Port
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/port/86950ef4-1eab-4bf6-bacb-1598e193ec2f --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"status\": \"ACTIVE\", \"vif_type\": \"ovs\", \"admin_state_up\": 1, \"network_id\": \"d3e368a4-ca0e-45be-b10a-7c4a61da66b3\", \"ip_address\": \"192.168.6.29\", 
 \"vif_details\": {\"port_filter\": true}, \"driver\": \"opendaylight\", \"vnic_type\": \"normal\", \"subnet_id\": \"eefe82a4-8f82-412c-8a8f-bd85d70995e4\", \"device_owner\": \"compute:nova\", 
 \"mac_address\": \"fa:16:3e:5b:c5:89\", \"segment\": \"bf6e193e-ade0-4835-be4e-3b0b98d1ca4f\", \"device_id\": \"3b335d02-9a59-440e-9873-c5e928ce55e5\"}", 
    "occi.epa.category": "network", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "port", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/port/86950ef4-1eab-4bf6-bacb-1598e193ec2f", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/port/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "port", 
    "title": "Neutron port"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "on_network"
      }, 
      "identifier": "/port/link/86950ef4-1eab-4bf6-bacb-1598e193ec2f->d3e368a4-ca0e-45be-b10a-7c4a61da66b3", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/port/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "portlink", 
        "title": "Link between a port and its resources"
      }, 
      "mixins": [], 
      "source": "/port/86950ef4-1eab-4bf6-bacb-1598e193ec2f", 
      "target": "/net/d3e368a4-ca0e-45be-b10a-7c4a61da66b3"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/net/ GET ===
Get list of Virtual Networks
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/net/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/net/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "net", 
      "title": "Neutron Network"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/net/77b8756e-068e-4cd2-9737-4ca22057fed5", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/net/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "net", 
      "title": "Neutron Network"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/net/d3e368a4-ca0e-45be-b10a-7c4a61da66b3", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/net/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "net", 
      "title": "Neutron Network"
    }, 
    "links": [], 
    "mixins": []
  }
 ]

=== /pop/{pop_id}/net/{net_id} GET ===
Get Virtual Network
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"status\": \"ACTIVE\", \"subnets\": {\"51247c69-5c84-49e1-bd6b-bcb0943ce0cc\": {\"attributes\": {\"host_routes\": [], \"dns_name_servers\": [], \"enable_dhcp\": 1, 
 \"ipv6_ra_mode\": null, \"gateway_ip\": \"10.2.0.1\", \"ipv6_address_mode\": null, \"ip_version\": 4, \"shared\": 0, \"cidr\": \"10.2.0.0/16\"}, \"name\": \"external-subnet\"}}, 
 \"admin_state_up\": 1, \"segmentation_id\": null, \"is_dynamic\": 0, \"physical_network\": \"external\", \"dhcp_agent_id\": \"8ca40d31-bbd5-4176-82f6-13a3150be2cc\", \"shared\": 0, \"network_type\": \"flat\"}", 
    "occi.epa.category": "network", 
    "occi.epa.name": "external", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "net", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/net/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "net", 
    "title": "Neutron Network"
  }, 
  "links": [], 
  "mixins": []
 }

=== /pop/{pop_id}/volume/ GET ===
Get list of Cinder Volumes
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/volume/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/volume/6148d6a1-fe9c-407d-90a2-386dc20058a2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/volume/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "volume", 
      "title": "Cinder volume"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/volume/link/6148d6a1-fe9c-407d-90a2-386dc20058a2->cinder-service-2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/volume/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "volumelink", 
          "title": "Link between a volume and its resources"
        }, 
        "mixins": [], 
        "source": "/volume/6148d6a1-fe9c-407d-90a2-386dc20058a2", 
        "target": "/cinder-volume/cinder-service-2"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/volume/link/6148d6a1-fe9c-407d-90a2-386dc20058a2->c06fddc4-5b03-4d6a-b4e2-401f548758ef", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/volume/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "volumelink", 
          "title": "Link between a volume and its resources"
        }, 
        "mixins": [], 
        "source": "/volume/6148d6a1-fe9c-407d-90a2-386dc20058a2", 
        "target": "/snapshot/c06fddc4-5b03-4d6a-b4e2-401f548758ef"
      }
    ], 
    "mixins": []
  }
 ]

=== /pop/{pop_id}/volume/{volume_id} GET ===
Get Cinder Volume
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/volume/6148d6a1-fe9c-407d-90a2-386dc20058a2 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"migration_status\": null, \"availability_zone\": \"nova\", \"provider_geometry\": null, \"replication_extended_status\": null, \"replication_status\": \"disabled\", 
 \"snapshot_id\": null, \"ec2_id\": null, \"mountpoint\": null, \"size\": 10, \"user_id\": \"d719c3652ff64911a3c896e9c11f53e3\", \"attach_time\": null, \"attached_host\": null, 
 \"display_description\": \"\", \"cinder_volume\": \"cinder-service-2\", \"project_id\": \"b6488d1a9ff34bcfb3f95d0d4399b0b3\", \"status\": \"available\", \"volume_type_id\": null, 
 \"provider_location\": \"10.2.1.9:3260,iqn.2010-10.org.openstack:volume-6148d6a1-fe9c-407d-90a2-386dc20058a2 iqn.2010-10.org.openstack:volume-6148d6a1-fe9c-407d-90a2-386dc20058a2 0\", 
 \"consistencygroup_id\": null, \"source_volid\": null, \"provider_auth\": \"CHAP sgjPfawNbHBypBXU6vM4 NshD2CuRp5a6ZEzh\", \"instance_uuid\": null, \"bootable\": 0, \"attach_status\": \"detached\", 
 \"_name_id\": null, \"encryption_key_id\": null, \"replication_driver_data\": null}", 
    "occi.epa.category": "storage", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "neo4j_volume", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "volume", 
    "occi.epa.timestamp": 1434633138.292108
  }, 
  "identifier": "/volume/6148d6a1-fe9c-407d-90a2-386dc20058a2", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/volume/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "volume", 
    "title": "Cinder volume"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "deployed_on"
      }, 
      "identifier": "/volume/link/6148d6a1-fe9c-407d-90a2-386dc20058a2->cinder-service-2", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/volume/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "volumelink", 
        "title": "Link between a volume and its resources"
      }, 
      "mixins": [], 
      "source": "/volume/6148d6a1-fe9c-407d-90a2-386dc20058a2", 
      "target": "/cinder-volume/cinder-service-2"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "has_snapshot"
      }, 
      "identifier": "/volume/link/6148d6a1-fe9c-407d-90a2-386dc20058a2->c06fddc4-5b03-4d6a-b4e2-401f548758ef", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/volume/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "volumelink", 
        "title": "Link between a volume and its resources"
      }, 
      "mixins": [], 
      "source": "/volume/6148d6a1-fe9c-407d-90a2-386dc20058a2", 
      "target": "/snapshot/c06fddc4-5b03-4d6a-b4e2-401f548758ef"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/snapshot/ GET ===
Get list of Cinder Snapshots
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/snapshot/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/snapshot/c06fddc4-5b03-4d6a-b4e2-401f548758ef", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/snapshot/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "snapshot", 
      "title": "Cinder snapshot"
    }, 
    "links": [], 
    "mixins": []
  }
 ]

=== /pop/{pop_id}/snapshot/{snapshot_id} GET ===
Get Cinder Snapshot
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/snapshot/c06fddc4-5b03-4d6a-b4e2-401f548758ef --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"status\": \"available\", \"volume_type_id\": null, \"user_id\": \"d719c3652ff64911a3c896e9c11f53e3\", \"display_description\": \"\", \"cgsnapshot_id\": null, 
 \"volume_size\": 10, \"encryption_key_id\": null, \"provider_location\": null, \"volume_id\": \"6148d6a1-fe9c-407d-90a2-386dc20058a2\", \"progress\": \"100%\", \"project_id\": \"b6488d1a9ff34bcfb3f95d0d4399b0b3\"}", 
    "occi.epa.category": "storage", 
    "occi.epa.hostname": "", 
    "occi.epa.name": "snap_1", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "snapshot", 
    "occi.epa.timestamp": 1434633138.292108
  }, 
  "identifier": "/snapshot/c06fddc4-5b03-4d6a-b4e2-401f548758ef", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/snapshot/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "snapshot", 
    "title": "Cinder snapshot"
  }, 
  "links": [], 
  "mixins": []
 }

=== /pop/{pop_id}/floatingip/ GET ===
Get list of Floating IPs
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/floatingip/ --header "Accept: application/occi+json"
* Sample response
 

[
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/floatingip/c53e3376-715f-4c0d-9da6-cda76a2f61af", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/floatingip/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "floatingip", 
      "title": "Neutron Floating IP"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/floatingip/link/c53e3376-715f-4c0d-9da6-cda76a2f61af->a5a1a3e2-46de-499d-855e-5f373ba1b4c3", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/floatingip/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "floatingiplink", 
          "title": "Link between a floating IP and its resources"
        }, 
        "mixins": [], 
        "source": "/floatingip/c53e3376-715f-4c0d-9da6-cda76a2f61af", 
        "target": "/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3"
      }
    ], 
    "mixins": []
  }
 ]

=== /pop/{pop_id}/floatingip/{floatingip_id} GET ===
Get Floating IP
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/floatingip/c53e3376-715f-4c0d-9da6-cda76a2f61af --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"router_id\": \"0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5\", \"network_id\": \"a5a1a3e2-46de-499d-855e-5f373ba1b4c3\", \"fixed_port_id\": \"c846d8e3-380f-4b70-9257-b639fec69fd7\", 
 \"subnet_id\": \"51247c69-5c84-49e1-bd6b-bcb0943ce0cc\", \"floating_ip_address\": \"10.2.100.12\", \"mac_address\": \"fa:16:3e:b9:cf:34\", \"port_id\": \"15f6c10a-6529-4b7a-9a3f-a9eae9e52553\"}", 
    "occi.epa.category": "network", 
    "occi.epa.name": "", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "floatingip", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/floatingip/c53e3376-715f-4c0d-9da6-cda76a2f61af", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/floatingip/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "floatingip", 
    "title": "Neutron Floating IP"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "on_network"
      }, 
      "identifier": "/floatingip/link/c53e3376-715f-4c0d-9da6-cda76a2f61af->a5a1a3e2-46de-499d-855e-5f373ba1b4c3", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/floatingip/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "floatingiplink", 
        "title": "Link between a floating IP and its resources"
      }, 
      "mixins": [], 
      "source": "/floatingip/c53e3376-715f-4c0d-9da6-cda76a2f61af", 
      "target": "/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/router/ GET ===
Get list of Router
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/router/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/router/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/router/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "router", 
      "title": "Neutron router"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/router/link/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5->1eb3eba2-19f1-485c-af03-7498a4898518", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/router/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "routerlink", 
          "title": "Link between a router and its resources"
        }, 
        "mixins": [], 
        "source": "/router/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5", 
        "target": "/port/1eb3eba2-19f1-485c-af03-7498a4898518"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/router/link/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5->682d2e05-bc75-4755-b518-307bc818394a", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/router/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "routerlink", 
          "title": "Link between a router and its resources"
        }, 
        "mixins": [], 
        "source": "/router/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5", 
        "target": "/port/682d2e05-bc75-4755-b518-307bc818394a"
      }
    ], 
    "mixins": []
  }
 ]

=== /pop/{pop_id}/router/{router_id} GET ===
Get Router
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/router/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"status\": \"ACTIVE\", \"l3_agent_id\": \"cc7a6a40-19a6-4818-afac-d9c49d3de22c\", \"enable_snat\": 1, \"gw_port_id\": \"1eb3eba2-19f1-485c-af03-7498a4898518\", 
 \"admin_state_up\": 1, \"ports\": [\"1eb3eba2-19f1-485c-af03-7498a4898518\", \"682d2e05-bc75-4755-b518-307bc818394a\"]}", 
    "occi.epa.category": "network", 
    "occi.epa.name": "router1", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "router", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/router/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/router/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "router", 
    "title": "Neutron router"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "has_port"
      }, 
      "identifier": "/router/link/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5->1eb3eba2-19f1-485c-af03-7498a4898518", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/router/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "routerlink", 
        "title": "Link between a router and its resources"
      }, 
      "mixins": [], 
      "source": "/router/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5", 
      "target": "/port/1eb3eba2-19f1-485c-af03-7498a4898518"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "has_port"
      }, 
      "identifier": "/router/link/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5->682d2e05-bc75-4755-b518-307bc818394a", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/router/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "routerlink", 
        "title": "Link between a router and its resources"
      }, 
      "mixins": [], 
      "source": "/router/0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5", 
      "target": "/port/682d2e05-bc75-4755-b518-307bc818394a"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/controller-service/ GET ===
Get list of Controller Services
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/controller-service/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/controller-service/d79afaa392cd4b629087d63e1daa24af", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.controller_service": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/controller-service/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "controller-service", 
      "title": "Openstack Controller service"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/controller-service/link/d79afaa392cd4b629087d63e1daa24af->controller_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/controller-service/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "controller-servicelink", 
          "title": "Link between a controller service and its resources"
        }, 
        "mixins": [], 
        "source": "/controller-service/d79afaa392cd4b629087d63e1daa24af", 
        "target": "/machine/controller_Machine_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/controller-service/f1cd79d570b349f18bff2fb14e2b16ed", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.controller_service": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/controller-service/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "controller-service", 
      "title": "Openstack Controller service"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/controller-service/link/f1cd79d570b349f18bff2fb14e2b16ed->controller_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/controller-service/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "controller-servicelink", 
          "title": "Link between a controller service and its resources"
        }, 
        "mixins": [], 
        "source": "/controller-service/f1cd79d570b349f18bff2fb14e2b16ed", 
        "target": "/machine/controller_Machine_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/controller-service/789aba3889444127a9624f4b7e5b5509", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.controller_service": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/controller-service/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "controller-service", 
      "title": "Openstack Controller service"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/controller-service/link/789aba3889444127a9624f4b7e5b5509->controller_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/controller-service/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "controller-servicelink", 
          "title": "Link between a controller service and its resources"
        }, 
        "mixins": [], 
        "source": "/controller-service/789aba3889444127a9624f4b7e5b5509", 
        "target": "/machine/controller_Machine_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/controller-service/link/789aba3889444127a9624f4b7e5b5509->7fe39371-1379-4162-9deb-e904c4f2dc43", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/controller-service/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "controller-servicelink", 
          "title": "Link between a controller service and its resources"
        }, 
        "mixins": [], 
        "source": "/controller-service/789aba3889444127a9624f4b7e5b5509", 
        "target": "/stack/7fe39371-1379-4162-9deb-e904c4f2dc43"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/controller-service/8ff4891b08bf411a91b3d89f2eef32f9", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.controller_service": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/controller-service/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "controller-service", 
      "title": "Openstack Controller service"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/controller-service/link/8ff4891b08bf411a91b3d89f2eef32f9->controller_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/controller-service/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "controller-servicelink", 
          "title": "Link between a controller service and its resources"
        }, 
        "mixins": [], 
        "source": "/controller-service/8ff4891b08bf411a91b3d89f2eef32f9", 
        "target": "/machine/controller_Machine_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/controller-service/61584aba1fa24d2499fc45189b9906fe", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.controller_service": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/controller-service/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "controller-service", 
      "title": "Openstack Controller service"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/controller-service/link/61584aba1fa24d2499fc45189b9906fe->controller_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/controller-service/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "controller-servicelink", 
          "title": "Link between a controller service and its resources"
        }, 
        "mixins": [], 
        "source": "/controller-service/61584aba1fa24d2499fc45189b9906fe", 
        "target": "/machine/controller_Machine_0"
      }
    ], 
    "mixins": []
  }
 ]

=== /pop/{pop_id}/controller-service/{controller-service_id} GET ===
Get Controller Service
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/controller-service/d79afaa392cd4b629087d63e1daa24af --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"endpoints\": {\"admin\": \"http://10.2.1.9:8776/v1/%(tenant_id)s\", \"internal\": \"http://10.2.1.9:8776/v1/%(tenant_id)s\", \"public\": \"http://10.2.1.9:8776/v1/%(tenant_id)s\"}, 
 \"extra\": {\"name\": \"cinder\", \"description\": \"Cinder Service\"}}", 
    "occi.epa.category": "", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "volume", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "controller-service", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/controller-service/d79afaa392cd4b629087d63e1daa24af", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.controller_service": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/controller-service/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "controller-service", 
    "title": "Openstack Controller service"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "runs_on"
      }, 
      "identifier": "/controller-service/link/d79afaa392cd4b629087d63e1daa24af->controller_Machine_0", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/controller-service/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "controller-servicelink", 
        "title": "Link between a controller service and its resources"
      }, 
      "mixins": [], 
      "source": "/controller-service/d79afaa392cd4b629087d63e1daa24af", 
      "target": "/machine/controller_Machine_0"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/hypervisor/ GET ===
Get list of Hypervisors
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/hypervisor/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/hypervisor/hypervisor-1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/hypervisor/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "hypervisor", 
      "title": "Hypervisor"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/hypervisor/link/hypervisor-1->compute1_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/hypervisor/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "hypervisorlink", 
          "title": "Link between an hypervisor and its resources"
        }, 
        "mixins": [], 
        "source": "/hypervisor/hypervisor-1", 
        "target": "/machine/compute1_Machine_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/hypervisor/hypervisor-2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/hypervisor/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "hypervisor", 
      "title": "Hypervisor"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/hypervisor/link/hypervisor-2->controller_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/hypervisor/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "hypervisorlink", 
          "title": "Link between an hypervisor and its resources"
        }, 
        "mixins": [], 
        "source": "/hypervisor/hypervisor-2", 
        "target": "/machine/controller_Machine_0"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/hypervisor/{hypervisor_id} GET ===
Get Hypervisor
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/hypervisor/hypervisor-2 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"current_workload\": 0, \"stats\": {\"num_task_None\": 15, \"io_workload\": 0, \"num_instances\": 15, \"num_vm_active\": 15, \"num_proj_b6488d1a9ff34bcfb3f95d0d4399b0b3\": 15, 
 \"num_os_type_None\": 15}, \"pci_stats\": [], \"vcpus_used\": 15, \"supported_instances\": [[\"i686\", \"qemu\", \"hvm\"], [\"i686\", \"kvm\", \"hvm\"], 
 [\"x86_64\", \"qemu\", \"hvm\"], [\"x86_64\", \"kvm\", \"hvm\"]], \"hypervisor_type\": \"QEMU\", \"local_gb_used\": 230, \"host_ip\": \"10.2.1.9\", 
 \"numa_topology\": {\"cells\": [{\"mem\": {\"total\": 32056, \"used\": 0}, \"cpu_usage\": 0, \"cpus\": \"0,1,2,3,4,5,6,7\", \"id\": 0}]}, \"memory_mb\": 32056, 
 \"cpu_info\": {\"arch\": \"x86_64\", \"model\": \"Haswell\", \"vendor\": \"Intel\", \"features\": [\"ssse3\", \"pge\", \"avx\", \"fxsr\", \"clflush\", \"sep\", \"rtm\", \"vme\", \"dtes64\", \"invpcid\", 
 \"msr\", \"sse\", \"xsave\", \"vmx\", \"erms\", \"xtpr\", \"cmov\", \"hle\", \"smep\", \"pcid\", \"est\", \"pat\", \"monitor\", \"smx\", \"tsc\", \"lm\", \"abm\", \"nx\", \"syscall\", \"tm\", \"sse4.1\", 
 \"pae\", \"sse4.2\", \"pclmuldq\", \"acpi\", \"fma\", \"tsc-deadline\", \"popcnt\", \"mmx\", \"osxsave\", \"cx8\", \"mce\", \"mtrr\", \"rdtscp\", \"ht\", \"pse\", \"lahf_lm\", \"pdcm\", \"mca\", \"pdpe1gb\", 
 \"apic\", \"fsgsbase\", \"f16c\", \"ds\", \"invtsc\", \"pni\", \"tm2\", \"avx2\", \"aes\", \"sse2\", \"ss\", \"bmi1\", \"bmi2\", \"pbe\", \"de\", \"fpu\", \"cx16\", \"pse36\", \"ds_cpl\", \"movbe\", \"rdrand\", \"x2apic\"], 
 \"topology\": {\"cores\": 4, \"threads\": 2, \"sockets\": 1}}, \"vcpus\": 8, \"running_vms\": 15, \"free_disk_gb\": -181, \"disk_available_least\": -215, \"hypervisor_version\": 2001002, \"service_id\": 13, 
 \"local_gb\": 49, \"free_ram_mb\": -13512, \"memory_mb_used\": 45568}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "QEMU_controller", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "hypervisor", 
    "occi.epa.timestamp": 1434542552.804702
  }, 
  "identifier": "/hypervisor/hypervisor-2", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/hypervisor/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "hypervisor", 
    "title": "Hypervisor"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "runs_on"
      }, 
      "identifier": "/hypervisor/link/hypervisor-2->controller_Machine_0", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/hypervisor/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "hypervisorlink", 
        "title": "Link between an hypervisor and its resources"
      }, 
      "mixins": [], 
      "source": "/hypervisor/hypervisor-2", 
      "target": "/machine/controller_Machine_0"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/cinder-volume/ GET ===
Get list of Cinder Volume services
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/cinder-volume/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cinder-volume/cinder-service-2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cinder-volume/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cinder-volume", 
      "title": "Cinder volume service"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cinder-volume/link/cinder-service-2->controller_Machine_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cinder-volume/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cinder-volumelink", 
          "title": "Link between a cinder volume service and its resources"
        }, 
        "mixins": [], 
        "source": "/cinder-volume/cinder-service-2", 
        "target": "/machine/controller_Machine_0"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/cinder-volume/{cinder-volume_id} GET ===
Get Cinder Volume service
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/cinder-volume/cinder-service-2 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"disabled\": 0, \"disabled_reason\": null, \"report_count\": 103455, \"availability_zone\": \"nova\"}", 
    "occi.epa.category": "storage", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "controller@lvm", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "cinder-volume", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/cinder-volume/cinder-service-2", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/cinder-volume/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "cinder-volume", 
    "title": "Cinder volume service"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "runs_on"
      }, 
      "identifier": "/cinder-volume/link/cinder-service-2->controller_Machine_0", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/cinder-volume/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "cinder-volumelink", 
        "title": "Link between a cinder volume service and its resources"
      }, 
      "mixins": [], 
      "source": "/cinder-volume/cinder-service-2", 
      "target": "/machine/controller_Machine_0"
    }
  ], 
  "mixins": []
 }

== Physical Resources ==
In order to call the following API you need to specify the PoP ID that you want to query in the call.

=== /pop/{pop_id}/machine/ GET ===
Get list of Physical Hosts
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/machine/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/machine/compute1_Machine_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/machine/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "machine", 
      "title": "Physical machine"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/machine/link/compute1_Machine_0->compute1_Socket_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/machine/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "machinelink", 
          "title": "Link between a machine and its resources"
        }, 
        "mixins": [], 
        "source": "/machine/compute1_Machine_0", 
        "target": "/socket/compute1_Socket_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/machine/link/compute1_Machine_0->compute1_Bridge_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/machine/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "machinelink", 
          "title": "Link between a machine and its resources"
        }, 
        "mixins": [], 
        "source": "/machine/compute1_Machine_0", 
        "target": "/bridge/compute1_Bridge_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/machine/controller_Machine_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/machine/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "machine", 
      "title": "Physical machine"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/machine/link/controller_Machine_0->controller_Socket_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/machine/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "machinelink", 
          "title": "Link between a machine and its resources"
        }, 
        "mixins": [], 
        "source": "/machine/controller_Machine_0", 
        "target": "/socket/controller_Socket_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/machine/link/controller_Machine_0->controller_Bridge_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/machine/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "machinelink", 
          "title": "Link between a machine and its resources"
        }, 
        "mixins": [], 
        "source": "/machine/controller_Machine_0", 
        "target": "/bridge/controller_Bridge_0"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/machine/{machine_id} GET ===
Get Physical Host
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/machine/compute1_Machine_0 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"OSRelease\": \"4.0.4-201.fc21.x86_64\", \"DMIProductName\": \"To be filled by O.E.M.\", \"cpuset\": \"0x000000ff\", \"DMIBoardAssetTag\": \"To be filled by O.E.M.\", 
 \"online_cpuset\": \"0x000000ff\", \"DMIChassisVersion\": \"To Be Filled By O.E.M.\", \"Architecture\": \"x86_64\", \"LinuxCgroup\": \"/\", \"DMIBoardName\": \"Q87M-D2H\", 
 \"DMIChassisVendor\": \"Gigabyte Technology Co., Ltd.\", \"DMIBIOSVendor\": \"American Megatrends Inc.\", \"DMIBoardVendor\": \"Gigabyte Technology Co., Ltd.\", 
 \"OSVersion\": \"#1 SMP Thu May 21 15:58:47 UTC 2015\", \"DMIBIOSDate\": \"01/17/2014\", \"DMIBIOSVersion\": \"F7\", \"complete_cpuset\": \"0x000000ff\", \"HostName\": \"compute1\", 
 \"DMIChassisAssetTag\": \"To Be Filled By O.E.M.\", \"OSName\": \"Linux\", \"DMISysVendor\": \"Gigabyte Technology Co., Ltd.\", \"DMIBoardVersion\": \"x.x\", \"allowed_cpuset\": \"0x000000ff\", 
 \"os_index\": \"0\", \"DMIChassisType\": \"3\", \"local_memory\": \"16702722048\", \"DMIProductVersion\": \"To be filled by O.E.M.\", \"Backend\": \"Linux\"}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "compute1", 
    "occi.epa.name": "compute1_Machine_0", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "machine", 
    "occi.epa.timestamp": 1434629230.607863
  }, 
  "identifier": "/machine/compute1_Machine_0", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/machine/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "machine", 
    "title": "Physical machine"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/machine/link/compute1_Machine_0->compute1_Socket_0", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/machine/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "machinelink", 
        "title": "Link between a machine and its resources"
      }, 
      "mixins": [], 
      "source": "/machine/compute1_Machine_0", 
      "target": "/socket/compute1_Socket_0"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/machine/link/compute1_Machine_0->compute1_Bridge_0", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/machine/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "machinelink", 
        "title": "Link between a machine and its resources"
      }, 
      "mixins": [], 
      "source": "/machine/compute1_Machine_0", 
      "target": "/bridge/compute1_Bridge_0"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/bridge/ GET ===
Get list of PCI Bridges
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/bridge/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/bridge/compute1_Bridge_16", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/bridge/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "bridge", 
      "title": "PCI Bridge"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/compute1_Bridge_16->compute1_PCIDev_4096", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/compute1_Bridge_16", 
        "target": "/pcidev/compute1_PCIDev_4096"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/compute1_Bridge_16->compute1_PCIDev_4097", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/compute1_Bridge_16", 
        "target": "/pcidev/compute1_PCIDev_4097"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/bridge/controller_Bridge_16", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/bridge/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "bridge", 
      "title": "PCI Bridge"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/controller_Bridge_16->controller_PCIDev_4097", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/controller_Bridge_16", 
        "target": "/pcidev/controller_PCIDev_4097"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/controller_Bridge_16->controller_PCIDev_4096", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/controller_Bridge_16", 
        "target": "/pcidev/controller_PCIDev_4096"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/bridge/compute1_Bridge_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/bridge/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "bridge", 
      "title": "PCI Bridge"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/compute1_Bridge_0->compute1_Bridge_16", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/compute1_Bridge_0", 
        "target": "/bridge/compute1_Bridge_16"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/compute1_Bridge_0->compute1_PCIDev_32", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/compute1_Bridge_0", 
        "target": "/pcidev/compute1_PCIDev_32"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/compute1_Bridge_0->compute1_PCIDev_400", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/compute1_Bridge_0", 
        "target": "/pcidev/compute1_PCIDev_400"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/compute1_Bridge_0->compute1_PCIDev_498", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/compute1_Bridge_0", 
        "target": "/pcidev/compute1_PCIDev_498"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/bridge/controller_Bridge_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/bridge/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "bridge", 
      "title": "PCI Bridge"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/controller_Bridge_0->controller_PCIDev_498", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/controller_Bridge_0", 
        "target": "/pcidev/controller_PCIDev_498"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/controller_Bridge_0->controller_PCIDev_400", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/controller_Bridge_0", 
        "target": "/pcidev/controller_PCIDev_400"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/controller_Bridge_0->controller_PCIDev_32", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/controller_Bridge_0", 
        "target": "/pcidev/controller_PCIDev_32"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/bridge/link/controller_Bridge_0->controller_Bridge_16", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/bridge/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "bridgelink", 
          "title": "Link between a PCI bridge and its resources"
        }, 
        "mixins": [], 
        "source": "/bridge/controller_Bridge_0", 
        "target": "/bridge/controller_Bridge_16"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/bridge/{bridge_id} GET ===
Get Bridge
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/bridge/compute1_Bridge_16 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"bridge_type\": \"1-1\", \"pci_busid\": \"0000:00:01.0\", \"pci_link_speed\": \"0.000000\", \"os_index\": \"16\", \"depth\": \"1\", \"bridge_pci\": \"0000:[01-01]\", 
 \"pci_type\": \"0604 [8086:0c01] [1458:5000] 06\"}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "compute1", 
    "occi.epa.name": "compute1_Bridge_16", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "bridge"
  }, 
  "identifier": "/bridge/compute1_Bridge_16", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/bridge/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "bridge", 
    "title": "PCI Bridge"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/bridge/link/compute1_Bridge_16->compute1_PCIDev_4096", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/bridge/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "bridgelink", 
        "title": "Link between a PCI bridge and its resources"
      }, 
      "mixins": [], 
      "source": "/bridge/compute1_Bridge_16", 
      "target": "/pcidev/compute1_PCIDev_4096"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/bridge/link/compute1_Bridge_16->compute1_PCIDev_4097", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/bridge/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "bridgelink", 
        "title": "Link between a PCI bridge and its resources"
      }, 
      "mixins": [], 
      "source": "/bridge/compute1_Bridge_16", 
      "target": "/pcidev/compute1_PCIDev_4097"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/pcidev/ GET ===
Get list of PCI Devices
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/pcidev/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/controller_PCIDev_400", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/controller_PCIDev_400->controller_OSDev_eno1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/controller_PCIDev_400", 
        "target": "/osdev/controller_OSDev_eno1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/compute1_PCIDev_400", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/compute1_PCIDev_400->compute1_OSDev_eno1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/compute1_PCIDev_400", 
        "target": "/osdev/compute1_OSDev_eno1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/compute1_PCIDev_32", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/compute1_PCIDev_32->compute1_OSDev_card0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/compute1_PCIDev_32", 
        "target": "/osdev/compute1_OSDev_card0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/compute1_PCIDev_32->compute1_OSDev_controlD64", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/compute1_PCIDev_32", 
        "target": "/osdev/compute1_OSDev_controlD64"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/compute1_PCIDev_32->compute1_OSDev_renderD128", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/compute1_PCIDev_32", 
        "target": "/osdev/compute1_OSDev_renderD128"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/controller_PCIDev_32", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/controller_PCIDev_32->controller_OSDev_controlD64", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/controller_PCIDev_32", 
        "target": "/osdev/controller_OSDev_controlD64"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/controller_PCIDev_32->controller_OSDev_renderD128", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/controller_PCIDev_32", 
        "target": "/osdev/controller_OSDev_renderD128"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/controller_PCIDev_32->controller_OSDev_card0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/controller_PCIDev_32", 
        "target": "/osdev/controller_OSDev_card0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/controller_PCIDev_498", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/controller_PCIDev_498->controller_OSDev_sda", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/controller_PCIDev_498", 
        "target": "/osdev/controller_OSDev_sda"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/compute1_PCIDev_498", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/compute1_PCIDev_498->compute1_OSDev_sda", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/compute1_PCIDev_498", 
        "target": "/osdev/compute1_OSDev_sda"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/compute1_PCIDev_4096", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/compute1_PCIDev_4096->compute1_OSDev_enp1s0f0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/compute1_PCIDev_4096", 
        "target": "/osdev/compute1_OSDev_enp1s0f0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/compute1_PCIDev_4097", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/compute1_PCIDev_4097->compute1_OSDev_enp1s0f1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/compute1_PCIDev_4097", 
        "target": "/osdev/compute1_OSDev_enp1s0f1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/controller_PCIDev_4096", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/controller_PCIDev_4096->controller_OSDev_enp1s0f0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/controller_PCIDev_4096", 
        "target": "/osdev/controller_OSDev_enp1s0f0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pcidev/controller_PCIDev_4097", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pcidev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pcidev", 
      "title": "PCI Device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/pcidev/link/controller_PCIDev_4097->controller_OSDev_enp1s0f1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/pcidev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "pcidevlink", 
          "title": "Link between a PCI device and its resources"
        }, 
        "mixins": [], 
        "source": "/pcidev/controller_PCIDev_4097", 
        "target": "/osdev/controller_OSDev_enp1s0f1"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/pcidev/{pcidev_id} GET ===
Get Bridge
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/pcidev/compute1_PCIDev_4097 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"pci_link_speed\": \"0.000000\", \"pci_busid\": \"0000:01:00.1\", \"os_index\": \"4097\", \"sriov\": {\"numvfs\": \"0\", \"totalvfs\": \"63\"}, \"pci_type\": \"0200 [8086:1528] [8086:0001] 01\"}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "compute1", 
    "occi.epa.name": "compute1_PCIDev_4097", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "pcidev"
  }, 
  "identifier": "/pcidev/compute1_PCIDev_4097", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/pcidev/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "pcidev", 
    "title": "PCI Device"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/pcidev/link/compute1_PCIDev_4097->compute1_OSDev_enp1s0f1", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/pcidev/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "pcidevlink", 
        "title": "Link between a PCI device and its resources"
      }, 
      "mixins": [], 
      "source": "/pcidev/compute1_PCIDev_4097", 
      "target": "/osdev/compute1_OSDev_enp1s0f1"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/osdev/ GET ===
Get list of Operating System Devices
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/osdev/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/controller_OSDev_sda", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/controller_OSDev_card0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/controller_OSDev_controlD64", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/controller_OSDev_enp1s0f1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/osdev/link/controller_OSDev_enp1s0f1->openflow:9513652377056575652:33", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/osdev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "osdevlink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/osdev/controller_OSDev_enp1s0f1", 
        "target": "/switch-interface/openflow:9513652377056575652:33"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/compute1_OSDev_sda", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/compute1_OSDev_enp1s0f1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/osdev/link/compute1_OSDev_enp1s0f1->openflow:9513652377056575652:36", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/osdev/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "osdevlink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/osdev/compute1_OSDev_enp1s0f1", 
        "target": "/switch-interface/openflow:9513652377056575652:36"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/compute1_OSDev_enp1s0f0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/compute1_OSDev_controlD64", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/controller_OSDev_enp1s0f0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/controller_OSDev_renderD128", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/compute1_OSDev_renderD128", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/compute1_OSDev_card0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/compute1_OSDev_eno1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/osdev/controller_OSDev_eno1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/osdev/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "osdev", 
      "title": "Operating system device"
    }, 
    "links": [], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/osdev/{osdev_id} GET ===
Get Operating System Device
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/osdev/controller_OSDev_enp1s0f1 --header "Accept: application/occi+json"
* Sample response
Notice that in the links section there is the link to the switch interface of the SDN physical switch
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"osdev_type\": \"2\", \"name\": \"enp1s0f1\", \"Address\": \"a0:36:9f:30:0a:8e\"}", 
    "occi.epa.category": "network", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "controller_OSDev_enp1s0f1", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "osdev"
  }, 
  "identifier": "/osdev/controller_OSDev_enp1s0f1", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/osdev/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "osdev", 
    "title": "Operating system device"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/osdev/link/controller_OSDev_enp1s0f1->openflow:9513652377056575652:33", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/osdev/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "osdevlink", 
        "title": "Link between a OS device and its resources"
      }, 
      "mixins": [], 
      "source": "/osdev/controller_OSDev_enp1s0f1", 
      "target": "/switch-interface/openflow:9513652377056575652:33"
    }
  ], 
  "mixins": []
 }
=== /pop/{pop_id}/socket/ GET ===
Get list of Sockets
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/socket/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/socket/compute1_Socket_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/socket/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "socket", 
      "title": "Socket"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/socket/link/compute1_Socket_0->compute1_Cache_0x000000ff_3_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/socket/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "socketlink", 
          "title": "Link between a socket and its resources"
        }, 
        "mixins": [], 
        "source": "/socket/compute1_Socket_0", 
        "target": "/cache/compute1_Cache_0x000000ff_3_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/socket/controller_Socket_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/socket/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "socket", 
      "title": "Socket"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/socket/link/controller_Socket_0->controller_Cache_0x000000ff_3_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/socket/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "socketlink", 
          "title": "Link between a socket and its resources"
        }, 
        "mixins": [], 
        "source": "/socket/controller_Socket_0", 
        "target": "/cache/controller_Cache_0x000000ff_3_0"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/socket/{socket_id} GET ===
Get Socket
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/socket/compute1_Socket_0 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"allowed_cpuset\": \"0x000000ff\", \"CPUModel\": \"Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz\", \"CPUFamilyNumber\": \"6\", \"CPUVendor\": \"GenuineIntel\", 
 \"cpuset\": \"0x000000ff\", \"complete_cpuset\": \"0x000000ff\", \"online_cpuset\": \"0x000000ff\", \"CPUModelNumber\": \"60\", \"os_index\": \"0\"}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "compute1", 
    "occi.epa.name": "compute1_Socket_0", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "socket"
  }, 
  "identifier": "/socket/compute1_Socket_0", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/socket/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "socket", 
    "title": "Socket"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/socket/link/compute1_Socket_0->compute1_Cache_0x000000ff_3_0", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/socket/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "socketlink", 
        "title": "Link between a socket and its resources"
      }, 
      "mixins": [], 
      "source": "/socket/compute1_Socket_0", 
      "target": "/cache/compute1_Cache_0x000000ff_3_0"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/cache/ GET ===
Get list of Caches
* Usage Example
 curl -X GET http://localhost:8888/pop/55ef7cce-1e9b-4b8f-9839-d40ceeb670f4/cache/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000044_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000044_2_0->compute1_Cache_0x00000044_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000044_2_0", 
        "target": "/cache/compute1_Cache_0x00000044_1_1"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000044_2_0->compute1_Cache_0x00000044_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000044_2_0", 
        "target": "/cache/compute1_Cache_0x00000044_1_2"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000044_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000044_2_0->controller_Cache_0x00000044_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000044_2_0", 
        "target": "/cache/controller_Cache_0x00000044_1_2"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000044_2_0->controller_Cache_0x00000044_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000044_2_0", 
        "target": "/cache/controller_Cache_0x00000044_1_1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000044_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000044_1_2->compute1_Core_0x00000044", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000044_1_2", 
        "target": "/core/compute1_Core_0x00000044"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000044_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000044_1_1->controller_Core_0x00000044", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000044_1_1", 
        "target": "/core/controller_Core_0x00000044"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000044_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000044_1_2->controller_Core_0x00000044", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000044_1_2", 
        "target": "/core/controller_Core_0x00000044"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000044_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000044_1_1->compute1_Core_0x00000044", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000044_1_1", 
        "target": "/core/compute1_Core_0x00000044"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000011_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000011_1_2->controller_Core_0x00000011", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000011_1_2", 
        "target": "/core/controller_Core_0x00000011"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000011_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000011_1_1->compute1_Core_0x00000011", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000011_1_1", 
        "target": "/core/compute1_Core_0x00000011"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000011_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000011_1_2->compute1_Core_0x00000011", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000011_1_2", 
        "target": "/core/compute1_Core_0x00000011"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000011_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000011_1_1->controller_Core_0x00000011", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000011_1_1", 
        "target": "/core/controller_Core_0x00000011"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000022_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000022_1_2->compute1_Core_0x00000022", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000022_1_2", 
        "target": "/core/compute1_Core_0x00000022"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000022_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000022_1_1->controller_Core_0x00000022", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000022_1_1", 
        "target": "/core/controller_Core_0x00000022"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000022_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000022_1_2->controller_Core_0x00000022", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000022_1_2", 
        "target": "/core/controller_Core_0x00000022"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000022_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000022_1_1->compute1_Core_0x00000022", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000022_1_1", 
        "target": "/core/compute1_Core_0x00000022"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000022_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000022_2_0->compute1_Cache_0x00000022_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000022_2_0", 
        "target": "/cache/compute1_Cache_0x00000022_1_2"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000022_2_0->compute1_Cache_0x00000022_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000022_2_0", 
        "target": "/cache/compute1_Cache_0x00000022_1_1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000022_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000022_2_0->controller_Cache_0x00000022_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000022_2_0", 
        "target": "/cache/controller_Cache_0x00000022_1_2"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000022_2_0->controller_Cache_0x00000022_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000022_2_0", 
        "target": "/cache/controller_Cache_0x00000022_1_1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000088_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000088_2_0->compute1_Cache_0x00000088_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000088_2_0", 
        "target": "/cache/compute1_Cache_0x00000088_1_2"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000088_2_0->compute1_Cache_0x00000088_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000088_2_0", 
        "target": "/cache/compute1_Cache_0x00000088_1_1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000088_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000088_2_0->controller_Cache_0x00000088_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000088_2_0", 
        "target": "/cache/controller_Cache_0x00000088_1_2"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000088_2_0->controller_Cache_0x00000088_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000088_2_0", 
        "target": "/cache/controller_Cache_0x00000088_1_1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000088_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000088_1_2->compute1_Core_0x00000088", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000088_1_2", 
        "target": "/core/compute1_Core_0x00000088"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000088_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000088_1_1->controller_Core_0x00000088", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000088_1_1", 
        "target": "/core/controller_Core_0x00000088"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000088_1_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000088_1_2->controller_Core_0x00000088", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000088_1_2", 
        "target": "/core/controller_Core_0x00000088"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000088_1_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000088_1_1->compute1_Core_0x00000088", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000088_1_1", 
        "target": "/core/compute1_Core_0x00000088"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x000000ff_3_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x000000ff_3_0->compute1_Cache_0x00000044_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x000000ff_3_0", 
        "target": "/cache/compute1_Cache_0x00000044_2_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x000000ff_3_0->compute1_Cache_0x00000088_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x000000ff_3_0", 
        "target": "/cache/compute1_Cache_0x00000088_2_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x000000ff_3_0->compute1_Cache_0x00000022_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x000000ff_3_0", 
        "target": "/cache/compute1_Cache_0x00000022_2_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x000000ff_3_0->compute1_Cache_0x00000011_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x000000ff_3_0", 
        "target": "/cache/compute1_Cache_0x00000011_2_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x00000011_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000011_2_0->controller_Cache_0x00000011_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
          /cache/compute1_Cache_0x00000044_2_0  "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000011_2_0", 
        "target": "/cache/controller_Cache_0x00000011_1_1"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x00000011_2_0->controller_Cache_0x00000011_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x00000011_2_0", 
        "target": "/cache/controller_Cache_0x00000011_1_2"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/controller_Cache_0x000000ff_3_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x000000ff_3_0->controller_Cache_0x00000088_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x000000ff_3_0", 
        "target": "/cache/controller_Cache_0x00000088_2_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x000000ff_3_0->controller_Cache_0x00000044_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x000000ff_3_0", 
        "target": "/cache/controller_Cache_0x00000044_2_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x000000ff_3_0->controller_Cache_0x00000011_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x000000ff_3_0", 
        "target": "/cache/controller_Cache_0x00000011_2_0"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/controller_Cache_0x000000ff_3_0->controller_Cache_0x00000022_2_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/controller_Cache_0x000000ff_3_0", 
        "target": "/cache/controller_Cache_0x00000022_2_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/cache/compute1_Cache_0x00000011_2_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/cache/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "cache", 
      "title": "Physical cache"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000011_2_0->compute1_Cache_0x00000011_1_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000011_2_0", 
        "target": "/cache/compute1_Cache_0x00000011_1_1"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/cache/link/compute1_Cache_0x00000011_2_0->compute1_Cache_0x00000011_1_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/cache/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "cachelink", 
          "title": "Link between a cache node and its resources"
        }, 
        "mixins": [], 
        "source": "/cache/compute1_Cache_0x00000011_2_0", 
        "target": "/cache/compute1_Cache_0x00000011_1_2"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/cache/{cache_id} GET ===
Get Cache
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/cache/compute1_Cache_0x00000044_2_0 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"cache_type\": \"0\", \"cpuset\": \"0x00000044\", \"complete_cpuset\": \"0x00000044\", \"cache_associativity\": \"8\", \"cache_linesize\": \"64\", \"online_cpuset\": \"0x00000044\", 
 \"depth\": \"2\", \"allowed_cpuset\": \"0x00000044\", \"cache_size\": \"262144\"}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "compute1", 
    "occi.epa.name": "compute1_Cache_0x00000044_2_0", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "cache"
  }, 
  "identifier": "/cache/compute1_Cache_0x00000044_2_0", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/cache/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "cache", 
    "title": "Physical cache"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/cache/link/compute1_Cache_0x00000044_2_0->compute1_Cache_0x00000044_1_1", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/cache/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "cachelink", 
        "title": "Link between a cache node and its resources"
      }, 
      "mixins": [], 
      "source": "/cache/compute1_Cache_0x00000044_2_0", 
      "target": "/cache/compute1_Cache_0x00000044_1_1"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/cache/link/compute1_Cache_0x00000044_2_0->compute1_Cache_0x00000044_1_2", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/cache/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "cachelink", 
        "title": "Link between a cache node and its resources"
      }, 
      "mixins": [], 
      "source": "/cache/compute1_Cache_0x00000044_2_0", 
      "target": "/cache/compute1_Cache_0x00000044_1_2"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/core/ GET ===
Get list of Cores
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/core/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/compute1_Core_0x00000088", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000088->compute1_PU_3", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000088", 
        "target": "/pu/compute1_PU_3"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000088->compute1_PU_7", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000088", 
        "target": "/pu/compute1_PU_7"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/controller_Core_0x00000088", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000088->controller_PU_3", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000088", 
        "target": "/pu/controller_PU_3"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000088->controller_PU_7", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000088", 
        "target": "/pu/controller_PU_7"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/compute1_Core_0x00000022", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000022->compute1_PU_5", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000022", 
        "target": "/pu/compute1_PU_5"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000022->compute1_PU_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000022", 
        "target": "/pu/compute1_PU_1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/controller_Core_0x00000022", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000022->controller_PU_5", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000022", 
        "target": "/pu/controller_PU_5"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000022->controller_PU_1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000022", 
        "target": "/pu/controller_PU_1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/controller_Core_0x00000011", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000011->controller_PU_4", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000011", 
        "target": "/pu/controller_PU_4"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000011->controller_PU_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000011", 
        "target": "/pu/controller_PU_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/compute1_Core_0x00000011", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000011->compute1_PU_4", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000011", 
        "target": "/pu/compute1_PU_4"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000011->compute1_PU_0", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000011", 
        "target": "/pu/compute1_PU_0"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/compute1_Core_0x00000044", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000044->compute1_PU_6", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000044", 
        "target": "/pu/compute1_PU_6"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/compute1_Core_0x00000044->compute1_PU_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/compute1_Core_0x00000044", 
        "target": "/pu/compute1_PU_2"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/core/controller_Core_0x00000044", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/core/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "core", 
      "title": "Physical core"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000044->controller_PU_6", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000044", 
        "target": "/pu/controller_PU_6"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/core/link/controller_Core_0x00000044->controller_PU_2", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/core/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "corelink", 
          "title": "Link between a core and its resources"
        }, 
        "mixins": [], 
        "source": "/core/controller_Core_0x00000044", 
        "target": "/pu/controller_PU_2"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/core/{core_id} GET ===
Get Core
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/core/controller_Core_0x00000044 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"allowed_cpuset\": \"0x00000044\", \"cpuset\": \"0x00000044\", \"complete_cpuset\": \"0x00000044\", \"online_cpuset\": \"0x00000044\", \"os_index\": \"2\"}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "controller_Core_0x00000044", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "core"
  }, 
  "identifier": "/core/controller_Core_0x00000044", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/core/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "core", 
    "title": "Physical core"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/core/link/controller_Core_0x00000044->controller_PU_6", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/core/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "corelink", 
        "title": "Link between a core and its resources"
      }, 
      "mixins": [], 
      "source": "/core/controller_Core_0x00000044", 
      "target": "/pu/controller_PU_6"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "internal"
      }, 
      "identifier": "/core/link/controller_Core_0x00000044->controller_PU_2", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/core/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "corelink", 
        "title": "Link between a core and its resources"
      }, 
      "mixins": [], 
      "source": "/core/controller_Core_0x00000044", 
      "target": "/pu/controller_PU_2"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/pu/ GET ===
Get list of Processing Units
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/pu/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_7", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_3", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_4", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_6", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/controller_PU_5", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_6", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_7", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_4", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_5", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_3", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_0", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/pu/compute1_PU_1", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/pu/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "pu", 
      "title": "Processing unit"
    }, 
    "links": [], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/pu/{pu_id} GET ===
Get Processing Units
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/pu/controller_PU_7 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"vendor_id\": \"genuineintel\", \"clflush size\": \"64\", \"cpuset\": \"0x00000080\", \"cpu cores\": \"4\", \"bogomips\": \"7184.08\", \"online_cpuset\": \"0x00000080\", \"apicid\": \"7\",
 \"fpu_exception\": \"yes\", \"stepping\": \"3\", \"cache_alignment\": \"64\", \"cpu family\": \"6\", \"microcode\": \"0x1a\", \"os_index\": \"7\", \"core id\": \"3\", \"id\": \"7\", \"wp\": \"yes\", 
 \"cache size\": \"8192 kb\", \"cpuid level\": \"13\", \"complete_cpuset\": \"0x00000080\", \"fpu\": \"yes\", \"allowed_cpuset\": \"0x00000080\", \"flags\": \"fpu vme de pse tsc msr pae mce 
 cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc 
  aperfmperf eagerfpu pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm 
 abm ida arat pln pts dtherm tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm xsaveopt\", \"initial apicid\": \"7\", 
 \"model name\": \"intel(r) core(tm) i7_4790 cpu @ 3.60ghz\", \"siblings\": \"8\", \"model\": \"60\", \"physical id\": \"0\", \"cpu mhz\": \"3993.609\", \"address sizes\": \"39 bits physical, 48 bits virtual\"}", 
    "occi.epa.category": "compute", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "controller_PU_7", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "pu"
  }, 
  "identifier": "/pu/controller_PU_7", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/pu/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "pu", 
    "title": "Processing unit"
  }, 
  "links": [], 
  "mixins": []
 }

== Network landscape ==
In order to call the following API you need to specify the PoP ID that you want to query in the call.


The following picture shows the current physical network configuration of the testbed.

[[File:Network landscape.jpg|center|428px]]

=== /pop/{pop_id}/switch/ GET ===
Get list of SDN Physical Switch controlled by Opendaylight
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/switch/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/switch/openflow:9513652377056575652", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/switch/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "switch", 
      "title": "Physical switch"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:LOCAL", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switchlink", 
          "title": "Link between Switch and its interfaces"
        }, 
        "mixins": [], 
        "source": "/switch/openflow:9513652377056575652", 
        "target": "/switch-interface/openflow:9513652377056575652:LOCAL"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:34", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switchlink", 
          "title": "Link between Switch and its interfaces"
        }, 
        "mixins": [], 
        "source": "/switch/openflow:9513652377056575652", 
        "target": "/switch-interface/openflow:9513652377056575652:34"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:35", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switchlink", 
          "title": "Link between Switch and its interfaces"
        }, 
        "mixins": [], 
        "source": "/switch/openflow:9513652377056575652", 
        "target": "/switch-interface/openflow:9513652377056575652:35"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:33", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switchlink", 
          "title": "Link between Switch and its interfaces"
        }, 
        "mixins": [], 
        "source": "/switch/openflow:9513652377056575652", 
        "target": "/switch-interface/openflow:9513652377056575652:33"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:36", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switchlink", 
          "title": "Link between Switch and its interfaces"
        }, 
        "mixins": [], 
        "source": "/switch/openflow:9513652377056575652", 
        "target": "/switch-interface/openflow:9513652377056575652:36"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/switch/{switch_id} GET ===
Get SDN Physical Switch
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/switch/openflow:9513652377056575652 --header "Accept: application/occi+json"
* Sample response
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": {
      "hardware": "P-3930", 
      "ip-address": "10.2.1.5", 
      "manufacturer": "Pica8, Inc.", 
      "serial-number": "D2030034426PI000005", 
      "software": "PicOS 2.3.4", 
      "switch-features": {
        "capabilities": [
          "flow-node-inventory:flow-feature-capability-flow-stats", 
          "flow-node-inventory:flow-feature-capability-port-stats", 
          "flow-node-inventory:flow-feature-capability-table-stats", 
          "flow-node-inventory:flow-feature-capability-group-stats"
        ], 
        "max_buffers": 256, 
        "max_tables": 254
      }
    }, 
    "occi.epa.category": "network", 
    "occi.epa.name": "Pica8 Open vSwitch", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "physical", 
    "occi.epa.timestamp": ""
  }, 
  "identifier": "/switch/openflow:9513652377056575652", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/switch/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "switch", 
    "title": "Physical switch"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:LOCAL", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/switch/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "switchlink", 
        "title": "Link between Switch and its interfaces"
      }, 
      "mixins": [], 
      "source": "/switch/openflow:9513652377056575652", 
      "target": "/switch-interface/openflow:9513652377056575652:LOCAL"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:34", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/switch/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "switchlink", 
        "title": "Link between Switch and its interfaces"
      }, 
      "mixins": [], 
      "source": "/switch/openflow:9513652377056575652", 
      "target": "/switch-interface/openflow:9513652377056575652:34"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:35", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/switch/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "switchlink", 
        "title": "Link between Switch and its interfaces"
      }, 
      "mixins": [], 
      "source": "/switch/openflow:9513652377056575652", 
      "target": "/switch-interface/openflow:9513652377056575652:35"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:33", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/switch/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "switchlink", 
        "title": "Link between Switch and its interfaces"
      }, 
      "mixins": [], 
      "source": "/switch/openflow:9513652377056575652", 
      "target": "/switch-interface/openflow:9513652377056575652:33"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/switch/link/openflow:9513652377056575652->openflow:9513652377056575652:36", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/switch/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "switchlink", 
        "title": "Link between Switch and its interfaces"
      }, 
      "mixins": [], 
      "source": "/switch/openflow:9513652377056575652", 
      "target": "/switch-interface/openflow:9513652377056575652:36"
    }
  ], 
  "mixins": []
 }

=== /pop/{pop_id}/switch-interface/ GET ===
Get list of Switch interfaces controlled by Opendaylight
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/switch-interface/ --header "Accept: application/occi+json"
* Sample response
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/switch-interface/openflow:9513652377056575652:33", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/switch-interface/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "switch-interface", 
      "title": "Physical switch interfaces"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch-interface/link/openflow:9513652377056575652:36->openflow:9513652377056575652", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch-interface/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switch-interfacelink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/switch-interface/openflow:9513652377056575652:33", 
        "target": "/switch/openflow:9513652377056575652"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch-interface/link/openflow:9513652377056575652:36->controller_OSDev_enp1s0f1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch-interface/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switch-interfacelink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/switch-interface/openflow:9513652377056575652:33", 
        "target": "/osdev/controller_OSDev_enp1s0f1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/switch-interface/openflow:9513652377056575652:LOCAL", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/switch-interface/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "switch-interface", 
      "title": "Physical switch interfaces"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch-interface/link/openflow:9513652377056575652:36->openflow:9513652377056575652", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch-interface/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switch-interfacelink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/switch-interface/openflow:9513652377056575652:LOCAL", 
        "target": "/switch/openflow:9513652377056575652"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/switch-interface/openflow:9513652377056575652:36", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/switch-interface/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "switch-interface", 
      "title": "Physical switch interfaces"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch-interface/link/openflow:9513652377056575652:36->openflow:9513652377056575652", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch-interface/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switch-interfacelink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/switch-interface/openflow:9513652377056575652:36", 
        "target": "/switch/openflow:9513652377056575652"
      }, 
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch-interface/link/openflow:9513652377056575652:36->compute1_OSDev_enp1s0f1", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch-interface/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switch-interfacelink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/switch-interface/openflow:9513652377056575652:36", 
        "target": "/osdev/compute1_OSDev_enp1s0f1"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/switch-interface/openflow:9513652377056575652:35", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/switch-interface/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "switch-interface", 
      "title": "Physical switch interfaces"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch-interface/link/openflow:9513652377056575652:36->openflow:9513652377056575652", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch-interface/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switch-interfacelink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/switch-interface/openflow:9513652377056575652:35", 
        "target": "/switch/openflow:9513652377056575652"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/switch-interface/openflow:9513652377056575652:34", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/switch-interface/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "switch-interface", 
      "title": "Physical switch interfaces"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/switch-interface/link/openflow:9513652377056575652:36->openflow:9513652377056575652", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/switch-interface/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "switch-interfacelink", 
          "title": "Link between a OS device and its resources"
        }, 
        "mixins": [], 
        "source": "/switch-interface/openflow:9513652377056575652:34", 
        "target": "/switch/openflow:9513652377056575652"
      }
    ], 
    "mixins": []
  }
 ]
=== /pop/{pop_id}/switch-interface/{switch-interface_id} GET ===
Get SDN Physical Switch
* Usage Example
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/switch-interface/openflow:9513652377056575652:33 --header "Accept: application/occi+json"
* Sample response
Notice that in the links section there is the link to the physical network card of the controller
 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": {
      "advertised-features": "hundred-mb-hd autoeng hundred-mb-fd one-gb-fd fiber ten-gb-fd", 
      "configuration": "", 
      "current-feature": "autoeng copper ten-gb-fd", 
      "current-speed": 10000000, 
      "flow-capable-node-connector-statistics": {
        "bytes": {
          "received": 47049406, 
          "transmitted": 63291037
        }, 
        "collision-count": 0, 
        "duration": {
          "nanosecond": 888000000, 
          "second": 772920
        }, 
        "packets": {
          "received": 467445, 
          "transmitted": 296887
        }, 
        "receive-crc-error": 0, 
        "receive-drops": 9558, 
        "receive-errors": 0, 
        "receive-frame-error": 0, 
        "receive-over-run-error": 0, 
        "transmit-drops": 0, 
        "transmit-errors": 0
      }, 
      "hardware-address": "48:6E:73:02:00:A4", 
      "maximum-speed": 10000000, 
      "peer-features": "hundred-mb-fd one-gb-fd fiber ten-gb-fd", 
      "port-number": "33", 
      "state": {
        "blocked": false, 
        "link-down": false, 
        "live": false
      }, 
      "supported": "hundred-mb-hd autoeng hundred-mb-fd one-gb-fd fiber ten-gb-fd"
    }, 
    "occi.epa.category": "network", 
    "occi.epa.name": "te-1/1/33", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "physical", 
    "occi.epa.timestamp": ""
  }, 
  "identifier": "/switch-interface/openflow:9513652377056575652:33", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/switch-interface/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "switch-interface", 
    "title": "Physical switch interfaces"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/switch-interface/link/openflow:9513652377056575652:33->openflow:9513652377056575652", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/switch-interface/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "switch-interfacelink", 
        "title": "Link between a OS device and its resources"
      }, 
      "mixins": [], 
      "source": "/switch-interface/openflow:9513652377056575652:33", 
      "target": "/switch/openflow:9513652377056575652"
    }, 
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "wired"
      }, 
      "identifier": "/switch-interface/link/openflow:9513652377056575652:33->controller_OSDev_enp1s0f1", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/switch-interface/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "switch-interfacelink", 
        "title": "Link between a OS device and its resources"
      }, 
      "mixins": [], 
      "source": "/switch-interface/openflow:9513652377056575652:33", 
      "target": "/osdev/controller_OSDev_enp1s0f1"
    }
  ], 
  "mixins": []
 }

== Additional Information == 
All the get calls provide a querying mechanism based on query parameters

=== Query parameters usage ===
Retrieve all the Neutron ports having status value equal to DOWN
 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/port/?status=DOWN --header "Accept: application/occi+json"

=== Sample response ===
 [
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/port/1eb3eba2-19f1-485c-af03-7498a4898518", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/port/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "port", 
      "title": "Neutron port"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/port/link/1eb3eba2-19f1-485c-af03-7498a4898518->a5a1a3e2-46de-499d-855e-5f373ba1b4c3", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/port/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "portlink", 
          "title": "Link between a port and its resources"
        }, 
        "mixins": [], 
        "source": "/port/1eb3eba2-19f1-485c-af03-7498a4898518", 
        "target": "/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3"
      }
    ], 
    "mixins": []
  }, 
  {
    "actions": [], 
    "attributes": {}, 
    "identifier": "/port/d93a6b5e-9579-4b34-bc8d-a9eacca317e2", 
    "kind": {
      "attributes": {
        "occi.epa.attributes": "immutable", 
        "occi.epa.category": "immutable", 
        "occi.epa.hostname": "immutable", 
        "occi.epa.name": "immutable", 
        "occi.epa.pop": "immutable", 
        "occi.epa.pop_id": "immutable", 
        "occi.epa.resource_type": "immutable", 
        "occi.epa.timestamp": "immutable"
      }, 
      "location": "/port/", 
      "related": [
        "http://schemas.ogf.org/occi/core#resource"
      ], 
      "scheme": "http://schemas.ogf.org/occi/epa#", 
      "term": "port", 
      "title": "Neutron port"
    }, 
    "links": [
      {
        "actions": [], 
        "attributes": {}, 
        "identifier": "/port/link/d93a6b5e-9579-4b34-bc8d-a9eacca317e2->a5a1a3e2-46de-499d-855e-5f373ba1b4c3", 
        "kind": {
          "attributes": {
            "occi.epa.label": "immutable"
          }, 
          "location": "/port/link/", 
          "related": [
            "http://schemas.ogf.org/occi/core#link"
          ], 
          "scheme": "http://schemas.ogf.org/occi/epa#", 
          "term": "portlink", 
          "title": "Link between a port and its resources"
        }, 
        "mixins": [], 
        "source": "/port/d93a6b5e-9579-4b34-bc8d-a9eacca317e2", 
        "target": "/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3"
      }
    ], 
    "mixins": []
  }
 ]

Retrieving the first port (1eb3eba2-19f1-485c-af03-7498a4898518) from the previous results list, we can verify that it has status equal to DOWN

 curl -X GET http://localhost:8888/pop/7e4e8d5e-38ff-44aa-a3ac-7a0893700599/port/1eb3eba2-19f1-485c-af03-7498a4898518 --header "Accept: application/occi+json"

 {
  "actions": [], 
  "attributes": {
    "occi.epa.attributes": "{\"status\": \"DOWN\", \"vif_type\": \"binding_failed\", \"admin_state_up\": 1, \"network_id\": \"a5a1a3e2-46de-499d-855e-5f373ba1b4c3\", \"ip_address\": \"10.2.100.10\", 
 \"driver\": null, \"vnic_type\": \"normal\", \"subnet_id\": \"51247c69-5c84-49e1-bd6b-bcb0943ce0cc\", \"device_owner\": \"network:router_gateway\", \"mac_address\": \"fa:16:3e:10:56:e1\", 
 \"segment\": null, \"device_id\": \"0e7f56b5-7ba8-48c0-8d85-c1b024b1efd5\"}", 
    "occi.epa.category": "network", 
    "occi.epa.hostname": "controller", 
    "occi.epa.name": "", 
    "occi.epa.pop": "Intel Ireland's Leixlip Campus, Kildare, Ireland", 
    "occi.epa.pop_id": "55ef7cce-1e9b-4b8f-9839-d40ceeb670f4", 
    "occi.epa.resource_type": "port", 
    "occi.epa.timestamp": 1434536853.240091
  }, 
  "identifier": "/port/1eb3eba2-19f1-485c-af03-7498a4898518", 
  "kind": {
    "attributes": {
      "occi.epa.attributes": "immutable", 
      "occi.epa.category": "immutable", 
      "occi.epa.hostname": "immutable", 
      "occi.epa.name": "immutable", 
      "occi.epa.pop": "immutable", 
      "occi.epa.pop_id": "immutable", 
      "occi.epa.resource_type": "immutable", 
      "occi.epa.timestamp": "immutable"
    }, 
    "location": "/port/", 
    "related": [
      "http://schemas.ogf.org/occi/core#resource"
    ], 
    "scheme": "http://schemas.ogf.org/occi/epa#", 
    "term": "port", 
    "title": "Neutron port"
  }, 
  "links": [
    {
      "actions": [], 
      "attributes": {
        "occi.epa.label": "on_network"
      }, 
      "identifier": "/port/link/1eb3eba2-19f1-485c-af03-7498a4898518->a5a1a3e2-46de-499d-855e-5f373ba1b4c3", 
      "kind": {
        "attributes": {
          "occi.epa.label": "immutable"
        }, 
        "location": "/port/link/", 
        "related": [
          "http://schemas.ogf.org/occi/core#link"
        ], 
        "scheme": "http://schemas.ogf.org/occi/epa#", 
        "term": "portlink", 
        "title": "Link between a port and its resources"
      }, 
      "mixins": [], 
      "source": "/port/1eb3eba2-19f1-485c-af03-7498a4898518", 
      "target": "/net/a5a1a3e2-46de-499d-855e-5f373ba1b4c3"
    }
  ], 
  "mixins": []
 }


-----
<!-- Leave this line at the end in order to be able to generate a PDF version of this page -->
[{{fullurl:{{FULLPAGENAMEE}}|action=mpdf}} PDF Export]

