@@ -0,0 +1,16 @@
#!/bin/bash

# Script: Ops 301 Class 02 Ops Challenge Solution
# Author: hyon kil
# Date of lates revision: 14 Mar 2023
# Purpose: Appends the current date and time to the filename

# Main

#Copies /var/log/syslog to the current working directory
#Appends the current date and time to the filename
today=$(date +"%Y-%m-%d")
cp /var/log/syslog syslog-${today}

@@ -3,7 +3,7 @@
# Script: Ops 301 Class 03 Ops Challenge Solution
# Author: hyonluv
# Date of lates revision: 15 Mar 2023
# Purpose: Appends the current date and time to the filename
# Purpose: Use chmod to modify the permissions of the files in a directory

# Main
# End