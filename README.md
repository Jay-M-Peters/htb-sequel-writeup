## Objective 
 The goal of this lab is to perform enumeration against the target machine. It focuses on identifying services (MySQL database) and exploring contents to locate the hidden flag. This exercise emphasizes proper documentation of the enumeration process as well as methods used to navigate and extract information from the MySQL server.

## Reconnaissance:

![Full-Port-Scan](images/nmap-full-scan.png)

I began with a full port scan using Nmap to identify all open ports on the target machine, as well as the services and versions running on them. I used a full port scan to ensure that no non-standard services were missed. The results showed that port 3306 was open and running a MySQL service (MariaDB). This indicated that a database server was exposed and accessible for further enumeration.While attempting authentication, I was granted access as the root user on the MySQL service. This indicated that the root account was misconfigured to allow remote access, which represents a significant security misconfiguration.

``` nmap -p- --min-rate=1000 -sV -sC 10.129.95.232```

After identifying that port 3306 was running a MySQL (MariaDB) service, I attempted to connect to the database to determine if authentication was needed. I used the command below to attempt to log in as the root user:

mysql -h 10.129.95.232 -u root -p

While attempting authentication, I was granted access as the root user on the MySQL service. This indicated that the root account was misconfigured to allow remote access, which represents a significant security misconfiguration.

![Show-Databases](images/show-databases.png)

After being granted access to the MySQL service I continued to enumerate the service. I wanted to gain access to these tables in the database to view the contents of this database and information it may store. To identify available databases, I executed the following command:

SHOW DATABASES;

The output as shown above displayed default MySQL databases including information_schema, mysql, and performance_schema. After reviewing the documentation I confirmed these are standard databases used for metadata and internal management. However, I noticed an additional database named “HTB”. This database appeared to be a custom database which needed to be further investigated.

![Show-Tables](images/show-tables.png)

To access the HTB table the following command was executed:

use htb;

Once inside the database, I enumerated its structure by listing all available tables:

show tables;

The results returned were two tables, which were named config and users. To continue to enumerate the following command was used to discover the contents of each:

select * from users;
select * from config;

![FLAG](images/config-table-flag.png)

Upon investigation the contents of the config table using select * from config; I identified a value that contained the HTB flag. This flag was stored directly in the table, confirming that sensitive information was easily accessible due to this database misconfiguration.

## Lessons Learned:

In this lesson I learned the importance of doing a full port scan to see all available ports as well as the services they are running. It showed the importance of having proper configuration of databases that are being hosted on open ports. Furthermore, it highlighted the importance of proper configuration of these databases to not allow access to potential threat actors. The biggest take away was the process of enumeration, moving from port discovery, to service identification and then database exploration. It showed me how each step continues to build upon the previous step in discovery.