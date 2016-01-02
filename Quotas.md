The quotas module allows to set arbitrary limits on various factors, where the
limits can be different per (predefined) factor value.

Currently supported factors:
* Client Address: The IP of the connecting client.
* Sender: The email address of the party sending the email.
* Recipient: The email address of the recipient.
* Sasl Username: The SASL Username that was used to connect to.

Each combination of predefined factor and factor value (stored in the *quota*
table) is assigned a quota profile. Next, a quota profile has one or more profile
periods. These periods determine the maximum amount of messages accepted over
that period.

For example, say you're an ESP that has two offerings (packages *large* and
*small*) and you're using SASL authentication. Your user *john@doe.com*
has the small package, the *jane@doe.com* SASL user pays for the large
package. With the *large* package you can send 500 emails per 5 minutes, and
a total of 10.000 per 24 hours. The *small* package allows for a total of 150
messages per 24 hours.

To implement this scenario you'd make sure your database contains the following
entries.
```
quota:
+-----+----------------+----------------+----------+---------+------------+
| id  | selector       | value          | is_regex | profile | instigator |
+-----+----------------+----------------+----------+---------+------------+
|   1 | sasl_username  | john@doe.com   |        0 |       1 |       NULL |
|   2 | sasl_username  | jane@doe.com   |        0 |       2 |       NULL |
+-----+----------------+----------------+----------+---------+------------+

quota_profile:
+----+----------------------------+
| id | class | name               |
+----+----------------------------+
|  1 |     1 | small-sasl         |
|  2 |     1 | large-sasl         |
+----+----------------------------+

quota_class:
+----+-------------------------------+
| id | instance | name               |
+----+-------------------------------+
|  1 |        1 | Paying Customers   |
+----+-------------------------------+

quota_profile_period:
+----+---------+--------+-------+
| id | profile | period | curb  |
+----+---------+--------+-------+
|  1 |       1 |  86400 |   150 |
|  2 |       2 |    300 |   500 |
|  3 |       2 |  86400 | 10000 |
+----+---------+--------+-------+
```

The *quota_class* table allows to group multiple quota profiles together. In the
future this will be used to (optionally) automatically move set quotas up (or
down) to a different profile within that class.

### Regexes
Some times it's not possible to know all the factor values that you need a quota
for in advance. For example, when you want to do rate limiting based on IP
addresses. For this reason, you can use a regex in the quota table,

That could look like this:
```
+-----+----------------+----------------+----------+---------+------------+
| id  | selector       | value          | is_regex | profile | instigator |
+-----+----------------+----------------+----------+---------+------------+
|   1 | client_address | 127.0.0.1      |        0 |       3 |       NULL |
|   2 | client_address | ^.*$           |        1 |       4 |       NULL |
+-----+----------------+----------------+----------+---------+------------+
```

Now, assuming you also enabled *quotas.account-client-address* in the
configuration. Whenever a message comes in, ClueGetter will first check if there
is a row where
```selector = 'client_address' AND value = '<IP>' AND is_regex = 0```

If there is no such row, it will check for rows where
```selector = 'client_address' AND is_regex = 1```

In case there is a message from an IP not seen before, the quota table will look
as follows after processing it:
```
+-----+----------------+----------------+----------+---------+------------+
| id  | selector       | value          | is_regex | profile | instigator |
+-----+----------------+----------------+----------+---------+------------+
|   1 | client_address | 127.0.0.1      |        0 |       3 |       NULL |
|   2 | client_address | ^.*$           |        1 |       4 |       NULL |
|   3 | client_address | 127.0.0.128    |        0 |       4 |          2 |
+-----+----------------+----------------+----------+---------+------------+
```