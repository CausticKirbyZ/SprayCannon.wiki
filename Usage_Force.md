# Force

Using the `--force` will force spraycannon to not perform already sprayed validation. this can be useful for 1 shot validation of account, ie is it still valid. this will not be logged to the database as a valid user if already logged but will be logged to the "sprayed" part of the database as a record. 