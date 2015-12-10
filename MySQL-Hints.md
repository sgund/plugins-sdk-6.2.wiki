## Case Sensivity

L2G requires lower_case_table_names = 0

http://dev.mysql.com/doc/refman/5.0/en/identifier-case-sensitivity.html

## my.cnf on Mac

Placing my.cnf in /etc/ like below does not work any longer
http://forums.mysql.com/read.php?11,366143,376017#msg-376017

try /usr/local/mysql
http://stackoverflow.com/questions/26815027/osx-10-10-yosemite-my-cnf-not-being-read-not-working

## Liferay refuses version/old database dumps can't be imported, though they were working fine before

Every now and then old tables and indexes remain in the database allthough they are dropped without error. In MySQL Workbench sheme inspector these are visible and dropable, even if they are hidden in table overview.