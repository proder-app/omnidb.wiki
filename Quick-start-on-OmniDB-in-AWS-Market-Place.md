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

1. Copy the public IP of your running instance and open http://{instance_public_ip} in your browser:
![instance_public_ip](https://github.com/proder-app/omnidb/blob/master/img/instance-public-ip.jpg)

2. Log in to OmniDB with username "root". Password is the EC2 instance ID, which can be found in EC2 console as below:
![instance_id](https://github.com/proder-app/omnidb/blob/master/img/instance-id.jpg)

3. Double click "MariaDB" on the left pane, enter EC2 instance ID as the password when prompted:
![db_pwd](https://github.com/proder-app/omnidb/blob/master/img/omnidb-connet-db-pwd.jpg)

4. Now you are ready to add/remove/manage database tables and edit any data:
![edit_data](https://github.com/proder-app/omnidb/blob/master/img/omnidb-edit-data.jpg)

## Manage users

You can edit "root" password or add new users via the top right user icon:

![change_login_pwd](https://github.com/proder-app/omnidb/blob/master/img/omnidb-user-pwd.jpg)


Visit [here](https://omnidb.org/en/documentation-en) for a full documentation of OmniDB!