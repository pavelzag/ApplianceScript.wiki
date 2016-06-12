Welcome to the ApplianceScript wiki!

**The gist:**

The Appliance Script allows easy and automatic creation of an OpenShift Appliance through Sprout

**Prerequisites/Dependencies:**

Python3
Selenium. To install run pip install selenium
Paramiko. To install run pip install paramiko

**How to run:**

Run the following command:
python3 main.py
These are the optional toggles:
* -n Name of the added host
* -host The URL of the added host
* -u Your Sprout user
* -p Your Sprout password

For example:

python3 main.py -n OpenHost -host pavel-hostname.com -u pzagalsk -p mypassword

**Config File**

There's also a config.py file that can be edited and than there's no need to pass any arguments

For any questions please contact zagalsky@redhat.com, Pavel