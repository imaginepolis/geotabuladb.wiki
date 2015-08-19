
Welcome to the GeoTabulaDB wiki!
================================

GeoTabulaDb is a simple library to connect to a geodatabase and get geojson for displaying in a web page. 

#Example of Usage

This howto walks through the steps required to setup the environment and build a simple web-based application to display a shape and analyse their non spacial related data.
# Workspace Setup
## Packages Installation
### Ubuntu 14.04
```
# Postgres
sudo apt-get install postgresql postgresql-contrib postgresql-client pgadmin3
sudo apt-get install postgis postgresql-9.3-postgis-scripts
# NodeJS
sudo apt-get install nodejs npm

# Change postgres auth method
sudo sed -i 's&local   all             all                                     peer&local   all             all                                     md5&g' /etc/postgresql/9.3/main/pg_hba.conf
sudo service postgresql restart
```
### Fedora 22
```
# Postgres
sudo yum install postgresql
sudo yum install postgis
# NodeJS
sudo yum install nodejs
```
### Mac OSX 10.x
```
# Postgres
ToDo
# NodeJS
ToDo
```
## PostGIS setup
```
# Create geotabula user
sudo -i -u postgres
createuser -P -s -e geotabula
psql -h localhost -U geotabula geotabula
# Create geotabula database and enable Postgis
createdb -O geotabula geotabula
psql -c "CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" geotabula
```

## Release History
* 0.0.1 Initial Release