OmniDB is a Web based tool for easy database management. 

#### Features:
* Simple GUI interface for all database operations
* No need to learn SQL
* Support multiple users for collaboration
* User information securely stored with encryption

## Launch an OmniDB instance

When you launch an instance from the market place AMI, make sure to allow HTTP traffic via the security group configuration, following these steps:

1. Select the "Configure Security Group" tab:
![select_security_group_configuration_tab](https://github.com/proder-app/omnidb/blob/master/img/launch-security-tab.jpg)

2. Select "Add rule":
![add_rule](https://github.com/proder-app/omnidb/blob/master/img/launch-security-add-rule.jpg)

3. Choose type "HTTP" and finish launching:
![launch](https://github.com/proder-app/omnidb/blob/master/img/launch-launch.jpg)

## Use OmniDB to manage database

1. Copy the public IP of your running instance:
![instance_public_ip](https://github.com/proder-app/omnidb/blob/master/img/instance-public-ip.jpg)

2. Go to http://{instance_public_ip} via your browser and log in using username "admin" and password "admin:
![login](https://github.com/proder-app/omnidb/blob/master/img/omnidb-login.jpg)

3. Double click "MariaDB" on the left pane, enter database password "%omnidb%" upon prompted:
![db_pwd](https://github.com/proder-app/omnidb/blob/master/img/omnidb-connet-db-pwd.jpg)

4. Now you are ready to add/remove/manage database tables and edit any data:
![edit_data](https://github.com/proder-app/omnidb/blob/master/img/omnidb-edit-data.jpg)

## Change login password

It's strongly recommended to change your admin password immediately after the first login:

![change_login_pwd](https://github.com/proder-app/omnidb/blob/master/img/omnidb-user-pwd.jpg)


Visit [here](https://omnidb.org/en/documentation-en) for a full documentation of OmniDB!