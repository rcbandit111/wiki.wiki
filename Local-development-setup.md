Install locally latest stale MariaDB

Grant all permissions
mysql -u root -p
CREATE USER 'root' IDENTIFIED BY 'qwerty';

CREATE DATABASE engine_production;
GRANT ALL PRIVILEGES ON engine_production.* TO 'root'@'%';

CREATE DATABASE engine_warehouse;
GRANT ALL PRIVILEGES ON engine_warehouse.* TO 'root'@'%';

GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost' IDENTIFIED BY 'qwerty' WITH GRANT OPTION;
FLUSH PRIVILEGES;

Install InteliJ community edition or Enterprise trial version

clone the source code:

git clone https://github.com/rcbandit111/wiki.git

import the project as maven project

Compile the project and start it:

<root_folder>java -jar \target\engine.jar
