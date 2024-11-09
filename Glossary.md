## Display name & username
The term "display name" and "username" are used interchangeably throughout the project. Do not be confused when you encounter in one place "username" and "display name" in another.

## Hashing & salt
If you’re new to cryptography, terms like hash and salt may sound unfamiliar. In layman term's, hashing is the process of transforming data (e.g a password) into an irreversible value. By hashing sensitive information, invaders have no way of 
knowing what the initial password was (before being hashed).

For example, when passwords are stored as hashes, they are no longer in plain text, so even if someone had access to the database, he could not directly see the original password. However, there is a method called rainbow tables, which are large, precomputed lists of hashes and their original inputs. These tables allow attackers to reverse hashes by matching them with their corresponding values.

This is where _salt_ comes in...

In cryptography, a salt is random data added as an extra input to a hashing function. Salting strengthens password security by producing unique hashes, even for identical passwords. Essentially, salt adds an extra layer of security, making it impossible for attackers to use shortcuts like rainbow tables to reverse hashed data.


