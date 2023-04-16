## SDN
```php
Cluster::getSDN()
Cluster::updateSDN()
```

## Controllers
```php
Cluster::getControllers()
Cluster::createController($data = array())
Cluster::getController($id)
Cluster::updateController($id, $data = array())
Cluster::deleteController($id)
```

## DNS
```php
Cluster::getDNSs()
Cluster::createDNS($data = array())
Cluster::getDNS($id)
Cluster::updateDNS($id, $data = array())
Cluster::deleteDNS($id)
```

## IPAMS
```php
Cluster::getIPAMs()
Cluster::createIPAM($data = array())
Cluster::getIPAM($id)
Cluster::updateIPAM($id, $data = array())
Cluster::deleteIPAM($id)
```

## vNets
```php
Cluster::getvNets()
Cluster::createvNet($data = array())
Cluster::getvNet($id)
Cluster::updatevNet($id, $data = array())
Cluster::deletevNet($id)
```

## Subnets
```php
Cluster::getSubnets($vnet)
Cluster::createSubnet($vnet, $data = array())
Cluster::getSubnet($vnet, $subnet)
Cluster::updateSubnet($vnet, $subnet, $data = array())
Cluster::deleteSubnet($vnet, $subnet)
```

## Zones
```php
Cluster::getZones()
Cluster::createZone($data = array())
Cluster::getZone($id)
Cluster::updateZone($id, $data = array())
Cluster::deleteZone($id)
```