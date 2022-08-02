# Credential Input Formats:

## --user-as-password 
This should be self explanatory.... it will use the username as the password (duh) .


~~*now that i think about it... i should also add a flag for using just the username without the @domain.com part of an email....~~


## --user-pass-format
This will read the provided file in format `user:password` (yes you can still have ':' in the password and it will still work) and will spray the corresponding username with its password. This works great for accounts and passwords found in prior breaches. 