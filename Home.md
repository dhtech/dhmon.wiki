Welcome to the dhmon wiki!

Scratch space for now:

    apt-get install snmp-mibs-downloader
    # Enable MIBS
    cat << _EOF_ > /etc/snmp/snmp.conf
    mibs ALL
    mibdirs /usr/share/mibs/ietf:/usr/share/mibs/iana:/usr/share/mibs/netsnmp:/usr/share/mibs/cisco
    _EOF_
    # Add cisco to /etc/snmp-mibs-downloader/snmp-mibs-downloader.conf on AUTOLOAD
    cat << _EOF_ > /etc/snmp-mibs-downloader/cisco.conf
    HOST=ftp://ftp.cisco.com
    ARCHIVE=v2.tar.gz
    ARCHTYPE=tgz
    DIR=pub/mibs/v2/
    ARCHDIR=auto/mibs/v2
    CONF=ciscolist
    DEST=cisco
    _EOF_
    zcat /usr/share/doc/snmp-mibs-downloader/examples/ciscolist.gz  | grep -Ev '(CISCO-802-TAP-MIB|CISCO-IP-TAP-CAPABILITY|CISCO-IP-TAP-MIB|CISCO-SYS-INFO-LOG-MIB|CISCO-TAP2-CAPABILITY|CISCO-TAP2-MIB|CISCO-TAP-MIB|CISCO-USER-CONNECTION-TAP-MIB)' | sudo tee /etc/snmp-mibs-downloader/ciscolist
    download-mibs