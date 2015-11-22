# Established TCP/IP Connections

Create the following script and save somewhere suitable : e.g. /Users/yourname/bin/scripts/

lsconnected.sh

    #!/bin/bash
    
    echo "Listing Established Network Connections"
    echo
    echo "trying lsof..."
    lsof -i -P | grep -i established
    echo
    echo "trying netstat..."
    netstat -v | grep -i established
    echo
    echo "complete"

Make the script executable:

    chmod +x lsconnected.sh
    ls -l lsconnected.sh
    -rwxr-xr-x  1 yourname  wheel  205 Nov 21 19:19 lsconnected.sh

For convenience, add a symbolic link to your script somewhere on your path:

    echo $PATH
    /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/mysql/bin/
    ln -s /Users/yourname/bin/scripts/lsconnected.sh /usr/local/bin/lsconnected
    ls -l /usr/local/bin/lsconnected
    lrwxr-xr-x  1 yourname  wheel  39 Nov 22 15:00 /usr/local/bin/lsconnected -> /Users/yourname/bin/scripts/lsconnected.sh

Now you can run your script from the command line by simply typing:

    lsconnected
    
    Listing Established Network Connections

    trying lsof...
    Google    2472 shaun  102u  IPv4 0xae58d8737084ce2b      0t0  TCP pandora.home:51016->ec2-23-23-194-95.compute-1.amazonaws.com:443 (ESTABLISHED)
    Google    2472 shaun  194u  IPv4 0xae58d87370e5ba8b      0t0  TCP pandora.home:51000->ec2-23-23-194-95.compute-1.amazonaws.com:443 (ESTABLISHED)
    com.apple 2563 shaun    6u  IPv4 0xae58d873702c91ab      0t0  TCP pandora.home:51089->live.github.com:443 (ESTABLISHED)
    com.apple 2563 shaun    7u  IPv4 0xae58d873702c91ab      0t0  TCP pandora.home:51089->live.github.com:443 (ESTABLISHED)
    com.apple 2564 shaun    6u  IPv4 0xae58d8736cbd6e2b      0t0  TCP pandora.home:51211->192.30.252.91:443 (ESTABLISHED)
    com.apple 2564 shaun    8u  IPv4 0xae58d8736cbd6e2b      0t0  TCP pandora.home:51211->192.30.252.91:443 (ESTABLISHED)
    
    trying netstat...
    tcp4       0      0  pandora.home.51211     192.30.252.91.https    ESTABLISHED 131072 132432   2564      0
    tcp4       0      0  pandora.home.51089     live.github.com.https  ESTABLISHED 131072 132432   2563      0
    tcp4       0      0  pandora.home.51016     ec2-23-23-194-95.https ESTABLISHED 131072 131768   2472      0
    tcp4       0      0  pandora.home.51000     ec2-23-23-194-95.https ESTABLISHED 131072 131768   2472      0
    tcp4       0      0  pandora.home.50883     17.143.161.146.5223    ESTABLISHED 131072 131768     83      0
    tcp4       0      0  pandora.home.50864     17.172.232.8.5223      ESTABLISHED 131072 1048576     83      0
    
    complete

Check the program behind the process (PID) with:

    ps 2472
    PID   TT  STAT      TIME COMMAND
    2472   ??  S      0:38.32 /Applications/Google Chrome.app/Contents/MacOS/Google Chrome
    
And look up any suspicious IP addresses / domain names using a service such as : [whois](http://whois.domaintools.com/)

    IP Location	United States United States San Francisco Github Inc.
    ASN	United States AS36459 GITHUB - GitHub, Inc. (registered Nov 13, 2012)
    Whois Server	whois.arin.net
    IP Address	192.30.252.91
    NetRange:       192.30.252.0 - 192.30.255.255
    CIDR:           192.30.252.0/22
    NetName:        GITHUB-NET4-1
    NetHandle:      NET-192-30-252-0-1
    Parent:         NET192 (NET-192-0-0-0-0)
    NetType:        Direct Assignment
    OriginAS:       AS36459, AS27357
    Organization:   GitHub, Inc. (GITHU)
    RegDate:        2012-11-15
    Updated:        2013-01-05
    Ref:            http://whois.arin.net/rest/net/NET-192-30-252-0-1
    
    OrgName:        GitHub, Inc.
    OrgId:          GITHU
    Address:        88 Colin P Kelly Jr Street
    City:           San Francisco
    StateProv:      CA
    PostalCode:     94107
    Country:        US
    RegDate:        2012-10-22
    Updated:        2014-04-26
    Comment:        https://github.com
    Comment:        Please contact us directly for matters pertaining to abuse.
    Comment:        Urgent matters including DDoS are handled 24x7.
    Ref:            http://whois.arin.net/rest/org/GITHU
    
    OrgNOCHandle: GITHU-ARIN
    OrgNOCName:   GitHub Ops
    OrgNOCPhone:  +1-415-735-4488 
    OrgNOCEmail:  
    OrgNOCRef:    http://whois.arin.net/rest/poc/GITHU-ARIN
    
    OrgTechHandle: GITHU-ARIN
    OrgTechName:   GitHub Ops
    OrgTechPhone:  +1-415-735-4488 
    OrgTechEmail:  
    OrgTechRef:    http://whois.arin.net/rest/poc/GITHU-ARIN
    
    OrgAbuseHandle: GITHU1-ARIN
    OrgAbuseName:   GitHub Abuse
    OrgAbusePhone:  +1-415-857-5430 
    OrgAbuseEmail:  
    OrgAbuseRef:    http://whois.arin.net/rest/poc/GITHU1-ARIN
    