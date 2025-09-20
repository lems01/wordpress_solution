# Web Solution with WordPress

## 📌 Project Overview
This project demonstrates how to implement a **web solution using WordPress** with a **three-tier architecture** deployed on **AWS EC2 instances**.

---

## Project Architecture
The solution is based on a **Three-Tier Architecture**:

1. **Presentation Layer (PL):**
   - The client-side (browser or user device).

2. **Business Layer (BL):**
   - The application/web server hosting **WordPress**.

3. **Data Access Layer (DAL):**
   - The database server hosting **MySQL** (or MariaDB).

---

## 🔧 Implementation Steps

### 1. Storage Configuration
- Prepare storage infrastructure on two **Linux (RedHat/CentOS)** servers.
- Work with **disks, partitions, and volumes** using tools such as:
  - gdisk
  - LVM (Logical Volume Manager)

### 2. Web and Database Setup
- Deploy **WordPress** on an **EC2 Linux Web Server**.
- Configure a **remote MySQL database** on a separate **EC2 Linux Database Server**.
- Ensure proper connectivity between the **Web Server** and **DB Server**.

---

## ☁️ AWS Infrastructure
- **Client:** Your laptop or PC (browser).
- **Web Server:** EC2 instance (RedHat) hosting **WordPress**.
- **Database Server:** EC2 instance (RedHat) hosting **MySQL/MariaDB**.

> 🔑 Note: For RedHat EC2 instances, connect via SSH using the `ec2-user` instead of `ubuntu`.
> Example:
> ```bash
> ssh ec2-user@<Public-IP>
> ```

---

## Steps
### 1. Prepare a Web Server
- Launch an EC2 instance for **Web Server**. Create 3 volumes in the same AZ as your Web Server EC2, each of 10GiB.
- Attach all three volumes one by one to your Web Server EC2
- Enter into the Linux Terminal to bein configuration. use `lsblk` command to inspect what block devices are attached to the Server. Use `df -h` command to see all mounts and free space on your server.
![lsblk](assets/lsblk.png)

- Use `gdisk` utility to create a single partition on each of the 3 disks
```bash
sudo gdisk /dev/nvme1n1
```
![gdisk](assets/gdisk.png)
Use `lsblk` to show the partitions
![partitions](assets/partitions.png)

- Install `lvm2` package using `sudo yum install lvm2`. Run `sudo lvmdiskscan` command to check for available partitions
![list partitions](assets/list_part.png)- Use `pvcreate` utility to ark each of the 3 disks as physical volumes (PVs) to be used by LVM
```bash
sudo pvcreate /dev/nvme1n1p1
sudo pvcreate /dev/nvme2n1p1
sudo pvcreate /dev/nvme3n1p1
```
- Verify that your physical volume has been created successfully by running `sudo pvs`
![pvs](assets/pvs.png)

- use `vgcreate` utility to add all 3 PVs to volume group (VG). Name the VG **webdata-vg**
```bash
sudo vgcreate webdata-vg /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1
```
- Verify that you VG has been create successfully by running `sudo vgs`
![VGS](assets/vgs.png)

- Use `lvcreate` utility to create 2 logical volumes. **apps-lv** and **logs-lv**. **apps-lv** will be used to store data for the website while, logs-lv will be used to store data for logs.
```bash
sudo lvcreate -n apps-lv -L 14G webdata-vg
sudo lvcreate -n logs-lv -L 14G webdata-vg
```
- Verify that your Logical Volumes have been created by running `sudo lvs`
![Logical Volumes](assets/lvs.png)

- Verify the entire setup
```bash
sudo vgdisplay -v #view complete setup - VF, PV, and LV
sudo lsblk
```
![Entire Volume](assets/entire_vol.png)

- Format the logical volumes with **ext4** filesystem
```
sudo mkfs -t ext4 /dev/webdata-vg/apps-lv
sudo mkfs -t ext4 /dev/webdata-vg/logs-lv
```
- Create **/var/www/html** directory to store websites files `sudo mkdir -p /var/www/html`
- Create **/home/recovery/logs** to store backup of log data `sudo mkdir -p /home/recovery/logs`
- Mount **/var/www/html** on **apps-lv** logical volume
```
sudo mount /dev/webdata-vg/apps-lv /var/www/html/
```
- Use `rsync` utility to backup all the files in the log directory **/var/log** into **/home/recovery/logs**. *This is required before mounting the file system*
```bash
sudo rsync -av /var/log/ /home/recovery/logs/
```
- Mount **/var/log** on **logs-lv** logical volume. *Note that all existing data on /var/log will be deletred which is why it is iport to take a backup*
```bash
sudo mount /dev/webdata-vg/logs-lv /var/log
```
- Restore log files back into **/var/log** directory
```bash
sudo rsync -av /home/recovery/logs/ /var/log
```
- Update `/etc/fstab` file so that the mount configuration will persist after restart of the server.
The UUID of the device will be used to update the `/etc/fstab` file;
```bash
sudo blkid
```
![blkid](assets/blkid.png)
Update `vi /etc/fstab` in this format using your own UUID and remember to remove the leading and ending quotes.
![Update fstab](assets/fstab.png)

- Test the configuration and reload the daemon
```bash
sudo mount -a
sudo systemctl daemon-reload
``` 
- Verify your setup bu running `df -h`, output must look like this:
![storage output](assets/df.png)

### 2. Prepare the Database Server
Launch a second REDHAT EC2 instance that will have a role - 'DB Server'.
Repeat the same steps for the DB Server just like the webserver, but instead of `apps-lv` create `db-lv` and mount it to `/db` directory of `/var/www/html/`

### 3. Install WordPress on your Web Server EC2
- Update the repository
```bash
sudo yum -y update
```
- Install wget, Apache and it's dependencies
```bash
sudo yum install wget httpd php php-mysqlnd php-fpm php-json
```
- Start Apache
```bash
sudo systemctl enable httpd 
sudo systemctl start httpd
```
- Install PHP and it's dependecies
```bash
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

sudo yum install yum-utils http://rpms.remirepo.net/enterprise/remi-release-8.rpm

sudo yum module list php

sudo yum module reset php

sudo yum module enable php:remi-7.4

sudo yum install php php-opcache php-gd php-curl php-mysqlnd

sudo systemctl start php-fpm

sudo systemctl enable php-fpm

sudo setsebool -P httpd_execmem 1

```
- Restart Apache
```bash
sudo systemctl restart httpd
```
- Download wordpress and copy wordpress to `/var/www/html`
```bash
mkdir wordpress

cd wordpress

sudo wget http://wordpress.org/latest.tar.gz

sudo tar -xzvf latest.tar.gz

sudo rm -rf latest.tar.gz

sudo cp -R wordpress /var/www/html/

```

- Configure SELinux Polices
```bash
sudo chown -R apache:apache /var/www/html/wordpress

sudo chcon -t httpd_sys_rw_content_t /var/www/html/wordpress -R

sudo setsebool -P httpd_can_network_connect=1
```

### 4. Install MySQL on your DB Server EC2
```bash
sudo yum update
sudo yum install mysql-server
```
Verify that the service is up and running by using `sudo systemctl status mysqld`, if it is not running, restart the service the the script below
```bash
sudo systemctl restart mysqld
sudo systemctl enable mysqld

```

StrongPassword123!

### 5. Configure DB to work with WordPress

```bash
sudo mysql
```

```sql
CREATE DATABASE wordpress;
CREATE USER `admin`@`<web-server-private-ip-address>` IDENTIFIED BY 'P@ssw0rd!';
GRANT ALL ON wordpress.* TO 'admin'@'<web-server-private-ip-address>';
FLUSH PRIVILEGES;
exit
```

### 6. Configure WordPress to connect to remote database.
Open MySQL port 3306 on the DB Server EC2. Allow access to the DB Server only from the Web Server's IP address, so in the inbound Rule configuration specify source as /32 
![Inbound Rule](assets/inbound.png)

- Install MySQL client and test that you can connect from your Web Server to your DB server by using `mysql-client`
```bash
sudo yum install mysql
sudo mysql -u admin -p -h <db-server-private-ip-address>
```
- Verify that you can successfully execute `SHOW DATABASES;` command and see a list of existing databases.
- Enable TCP port 80 in inbound Rules configuration for your Web Server EC2 (enable from everywhere 0.0.0.0/0) or from your workstation's IP
- Access the wordpress website from your browser using *`http://<Web-Server_Public_Address>/wordpress/`*
![wordpress](assets/wp.png)

- Fill out your DB credentials
![DB Credentials](db_cred.png)
If you see the message below, it means your WordPress has successfilly connected to your remote MySQL database
![Connected Successsfully](assets/success_wp.png)


## 🧩 Key Learnings
- Understanding of **Three-Tier Architecture**.
- Storage and **disk management on Linux**.
- WordPress deployment connected to a **remote database**.
- Hands-on practice with **RedHat Linux** and **AWS EC2 instances**.

---

