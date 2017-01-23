### 2017.01.11
* typeahead (autocomplete)
    * Bootstrap 3 Typeahead : https://github.com/bassjobsen/Bootstrap-3-Typeahead

### 2017.01.23
* create database realestats;
* grant all privileges on realestate.* to realty@localhost identified by '1111';
* create table
    * building_address
    * road_address
    * jibun_address
* my.cnf (for import csv file)
    * local-infile=1
    * secure-file-priv=/Users/cspark/Documents/realestate
* import csv file
    * iconv -c -f cp949 -t utf-8 build_seoul.txt > build_seoul_utf8.txt
    * LOAD DATA INFILE "file_path" INTO TABLE database_name.table_name FIELDS TERMINATED BY "|";