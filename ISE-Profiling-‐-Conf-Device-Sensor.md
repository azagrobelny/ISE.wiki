Na podstawie https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/200292-Configure-Device-Sensor-for-ISE-Profilin.html

#1 Enable CDP/LLDP
------------

#2 Configuration on Switch
------------

#3 Ruch ze switchy po udp-21730 do ise 
------------
device-sensor accounting
device-sensor notify all-changes
destination-ports sensor-exporter 21730

#4
------------
device-sensor filter-list cdp list cdp-list
 tlv name device-name
 tlv name platform-type
!
device-sensor filter-list lldp list lldp-list
 tlv name system-description
!
device-sensor filter-spec lldp include list lldp-list
device-sensor filter-spec cdp include list cdp-list
!
device-sensor accounting
device-sensor notify all-changes




