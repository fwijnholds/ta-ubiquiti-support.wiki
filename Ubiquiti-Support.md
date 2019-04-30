# Welcome to the Add-on for Ubiquiti wiki! 

As a big fan of Ubiquiti and Splunk I wrote this Add-on. Only to discover that the waters of Ubiquities Sysloggings are really really murky. The feedback I've had is really awesome, and it drove a lot of additional field extractions. 

# Sourcetypes
The current release knows following sourcetypes; 

### ubnt:dhcp
This sourcetype is awesome and is produced by the USG. Do enable debug logging in your controller, as this makes logs a lot juicier and actually needs debugging enabled for logging to fill the DHCP Datamodel. 

### ubnt:edgeswitch
This adds field extractions for the Edgeswitches Ubiquiti produces. Mainly port status.

### ubnt:fw
One of my favorite sourcetypes. CIM compliant firewall logs 

### ubnt:hostapd
I am not quite sure what produced these logs. This is on the list of things to discover. 

### ubnt:mcad
I am not quite sure what produced these logs. This is on the list of things to discover. 

### ubnt:link
This is only being put out to syslog if you have debug logging enabled and puts out the results of the link speed test over syslog including the latency to the test server and the particular test server has been chosen.

### ubnt:sudo
I am not quite sure what produced these logs. This is on the list of things to discover. 

### ubnt:threat
The loggings of the IPS functionality lives here. This implementation of Suricata is still in BETA and currently very much useless as it will only say it blocked something. If you have figured out how to hack your way around it on the USG please let me know. I have requested improvement for the feature here; if you want it as well please +1 it. 

https://community.ubnt.com/t5/UniFi-Feature-Requests/Request-IPS-Signatures-over-syslog/idi-p/2550634


# Usefull searches:

If you have ES in your Splunk environment, here's a little something I cooked up to get assets in the ES to complete. Again you need debug logging enabled to make this work! 

Using the lookup editor, I created a csv called owner_list.csv. This has the following fields: 

`category,is_expected,nt_host,owner,requires_av,should_timesync,should_update`

This is totally optional, I like all those fields to populate, and add values for by hand from time to time for especially for my domotica stuff.  

`index=* sourcetype="ubnt:dhcp" src_mac="*" src_ip="*"| dedup src_ip 
| rename src_ip as ip
| rename src_mac as mac
| rename src_nt_host AS nt_host
| eval dns = nt_host
| eval priority="normal"
| eval src_is_expected="true"
| eval lat= your-lat
| eval long = your-lon
| lookup owner_list.csv nt_host OUTPUTNEW owner, category, requires_av, should_timesync, should_update, is_expected
| eval city = "your-city"
| eval country = "your-country"
| eval bunit = "none"
| eval pci_domain = "N/A"
| table ip mac nt_host dns owner priority lat long city country bunit category pci_domain is_expected should_timesync should_update requires_av
| outputlookup assets_ubiquiti.csv`
