```php
Nodes::Qemu($node)

// Create or restore a virtual machine.
Nodes::createQemu($node, $data = array())

// Directory index
Nodes::QemuVmid($node, $vmid)

// Destroy the vm (also delete all used/owned volumes)
Nodes::deleteQemu($node, $vmid, $data = array())

// Directory index.
Nodes::qemuFirewall($node, $vmid)

// List aliases
Nodes::qemuFirewallAliases($node, $vmid)

// Create IP or Network Alias
Nodes::createQemuFirewallAliase($node, $vmid, $data = array())

// Read alias.
Nodes::qemuFirewallAliasesName($node, $vmid, $name)

// Update IP or Network alias
Nodes::updateQemuFirewallAliaseName($node, $vmid, $name, $data = array())

// Remove IP or Network alias.
Nodes::deleteQemuFirewallAliaseName($node, $vmid, $name)

// List IPSets
Nodes::qemuFirewallIpset($node, $vmid)

// Create new IPSet
Nodes::createQemuFirewallIpset($node, $vmid, $data = array())

// List IPSet content
Nodes::qemuFirewallIpsetName($node, $vmid, $name)

// Add IP or Network to IPSet.
Nodes::addQemuFirewallIpsetName($node, $vmid, $name, $data = array())

// Delete IPSet
Nodes::deleteQemuFirewallIpsetName($node, $vmid, $name)

// Read IP or Network settings from IPSet.
Nodes::qemuFirewallIpsetNameCidr($node, $vmid, $name, $cidr)

// Update IP or Network settings
Nodes::updateQemuFirewallIpsetNameCidr($node, $vmid, $name, $cidr, $data = array())

// Remove IP or Network settings
Nodes::deleteQemuFirewallIpsetNameCidr($node, $vmid, $name, $cidr)

// List rules.
Nodes::qemuFirewallRules($node, $vmid)

// Create new rule.
Nodes::createQemuFirewallRules($node, $vmid, $data = array())

// Get single rule data.
Nodes::qemuFirewallRulesPos($node, $vmid, $pos)

// Modify rule data.
Nodes::updateQemuFirewallRulesPos($node, $vmid, $pos, $data = array())

// Delete rule.
Nodes::deleteQemuFirewallRulesPos($node, $vmid, $pos)

// Read firewall log
Nodes::qemuFirewallLog($node, $vmid, $limit = null, $start = null)

// Get VM firewall options.
Nodes::qemuFirewallOptions($node, $vmid)

// Set Firewall options.
Nodes::setQemuFirewallOptions($node, $vmid, $data = array())

// Lists possible IPSet/Alias reference which are allowed in source/dest properties.
Nodes::qemuFirewallRefs($node, $vmid)

// List all snapshots.
Nodes::qemuSnapshot($node, $vmid)

// Snapshot a VM.
Nodes::createQemuSnapshot($node, $vmid, $data = array())

// List all snapshots.
Nodes::qemuSnapname($node, $vmid, $snapname)

// Delete a VM snapshot.
Nodes::deleteQemuSnapshot($node, $vmid, $snapname)

// Get snapshot configuration
Nodes::qemuSnapnameConfig($node, $vmid, $snapname)

// Update snapshot metadata.
Nodes::updateQemuSnapshotConfig($node, $vmid, $snapname, $data = array())

// Rollback VM state to specified snapshot.
Nodes::QemuSnapshotRollback($node, $vmid, $snapname, $data = array())

// Directory index
Nodes::qemuStatus($node, $vmid)

// Get virtual machine status.
Nodes::qemuCurrent($node, $vmid)

// Resume the virtual machine.
Nodes::qemuResume($node, $vmid, $data = array())

// Reset the virtual machine.
Nodes::qemuReset($node, $vmid, $data = array())

// Shutdown virtual machine. This is similar to pressing the power button on a physical machine.This will send an ACPI event for the guest OS, which should then proceed to a clean shutdown.
Nodes::qemuShutdown($node, $vmid, $data = array())

// Start the virtual machine.
Nodes::qemuStart($node, $vmid, $data = array())

// Stop virtual machine. The qemu process will exit immediately. This is similar to pulling the power plug of a running computer and may damage the VM data
Nodes::qemuStop($node, $vmid, $data = array())

// Reboot virtual machine.
Nodes::qemuReboot($node, $vmid, $data = array())

// Reboot virtual machine.
Nodes::qemuSuspend($node, $vmid, $data = array())

// Suspend the virtual machine.
Nodes::qemuAgent($node, $vmid, $data = array())

// Execute Qemu Guest Agent commands.
Nodes::qemuAgentExec($node, $vmid, $data = array())

// Execute command via Qemu Guest Agent.
Nodes::qemuAgentSetUserPassword($node, $vmid, $data = array())

// Create a copy of virtual machine/template
Nodes::qemuClone($node, $vmid, $data = array())

// Get current virtual machine configuration. This does not include pending configuration changes (see 'pending' API).
Nodes::qemuConfig($node, $vmid)

// Set virtual machine options (asynchrounous API).
Nodes::createQemuConfig($node, $vmid, $data = array())

// Set virtual machine options (synchrounous API) - You should consider using the createQemuConfig (POST) method instead for any actions involving hotplug or storage allocation.
Nodes::setQemuConfig($node, $vmid, $data = array())

// Check if feature for virtual machine is available.
Nodes::qemuFeature($node, $vmid)

// Migrate virtual machine. Creates a new migration task.
Nodes::qemuMigrate($node, $vmid, $data = array())

// Execute Qemu monitor commands.
Nodes::qemuMonitor($node, $vmid, $data = array())

// Move volume to different storage.
Nodes::qemuMoveDisk($node, $vmid, $data = array())

// Get virtual machine configuration, including pending changes.
Nodes::qemuPending($node, $vmid)

// Extend volume size.
Nodes::qemuResize($node, $vmid, $data = array())

// Read VM RRD statistics (returns PNG)
Nodes::qemuRrd($node, $vmid, $ds = null, $timeframe = null)

// Read VM RRD statistics
Nodes::qemuRrddata($node, $vmid, $timeframe = null)

// Send key event to virtual machine.
Nodes::qemuSendkey($node, $vmid, $data = array())

// Returns a SPICE configuration to connect to the CT.
Nodes::qemuSpiceproxy($node, $vmid, $data = array())

// Create a Template.
Nodes::createQemuTemplate($node, $vmid, $data = array())

// Unlink/delete disk images.
Nodes::qemuUnlink($node, $vmid, $data = array())

// Creates a TCP VNC proxy connections.
Nodes::createQemuVncproxy($node, $vmid, $data = array())

// Opens a websocket for VNC traffic.
Nodes::qemuVncwebsocket($node, $vmid, $port = null, $vncticket = null)
```