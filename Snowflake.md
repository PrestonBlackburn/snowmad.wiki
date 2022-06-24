The Snowflake module allow you to replicate objects between snowflake accounts. This can be useful for setting up a dev environment for infrastructure management tools like Terraform. 
The primary usage of this model is to copy objects from a **source** account to a **target** account. It is recommended to use a brand new account for the target account since objects in the target account may be replaced during the replication processes.

## Usage

### Before Running The Module
1. Create a temporary rsa user with accountadmin role in the source account
2. Create a new account in the same organization
3. Create a temporary rsa user with accountadmin role in the target account
4. Create/Update the .config file with the credentials for the source and target account
Note: (you can also use a regular user + password for authentication, but it is not recommended)

### Running The Script
1. Define objects that should be copied over
2. Run the module
3. Review any objects that couldn't be created (exception handling is basic currently)
4. *Delete the rsa users created for the account replication process

### Inputs
- Required
    - Config file (string: path for config file with source and target account info)
- Optional
    - source_config_name (string: default is "snowflake_source_account", see example_cred.config)
    - target_config_name (string: default is "snowflake_target_account", see example_cred.config)
    - conn_type_source (string: connection type for source account, default is private_key (rsa auth))
    - conn_type_target (string: connection type for target account, default is private_key (rsa auth))
    - db_ignore_list (list of strings: Pass a list of databases to ignore, default is none)
    - return_sql (bool: true returns the sql statments that are being executed, default is True)

### Only some objects are currently supported:
- Supported Objects:
  - Database Objects (get ddl)
    - SCHEMA
    - TABLE  

  - Account Objects
    - Warehouse
    - Users
    - Roles
    - Grants

- Unsupported Objects:
    - VIEWS
    - MATERIALIZED VIEWS
    - SECURE VIEWS
    - STREAM
    - STAGE
    - SEQUENCE
    - PIPE
    - FILE_FORMAT
    - FUNCTION – User Defined Functions
    - TASK
    - PROCEDURE – stored procedures  
    - Future Grants
    - Objects with masking policies
    - Objects with references


## Examples
credentials.config file:
```sh
[snowflake_source_account]
user = Your_snowflake_username (*this may be different than your login name)
private_key = my_private_key_path (ex: key_example_files/rsa_key.p8)
account = account_id.region.cloud_provider (ex: ab12345.us-east-2.aws, format may differ depending on region)
warehouse = warehouse_name (ex: COMPUTE_WH)


[snowflake_target_account]
user = Your_snowflake_username (*this may be different than your login name)
private_key = my_private_key_path (ex: target_key_example_files/rsa_key.p8)
account = account_id.region.cloud_provider (ex: ab12345.us-east-2.aws, format may differ depending on region)
warehouse = warehouse_name (ex: COMPUTE_WH)

```

Example package usage:

```sh

from snowmad import snowflake

"""
    Attributes:
        config_file : str
            the path of the config file that contains snowflake credentials for two accounts
            currently only password authentication is supported
        source_config_name : str
            the name of the header in the config file for the snowflake source account credentials
        target_config_name : str
            the name of the header in the config file for the snowflake source account credentials
        conn_type_source: str
            source account authentication type. can be 'password' or 'private_key'
        conn_type_target: str
            source account authentication type. can be 'password' or 'private_key
        db_ingore_list: list
            list of database names that should not be replicated
        return_sql: bool
            if true all of the sql statements that are executed will be printed
"""

# initialize connections
sf_transcribe = snowflake.transcribe('snowflake.config',
                                       source_config_name='snowflake_source_account', 
                                       target_config_name='snowflake_target_account', 
                                       conn_type_source = 'private_key', 
                                       conn_type_target = 'private_key',
                                       db_ignore_list = [""],
                                       return_sql = True)


# to copy all available objects use the copy_account() function
# (note this takes a while, for a small account it took >5 minutes)
sf_transcribe.copy_account()

# drop created objects
sf_transcribe.drop_objects(objects = 'all')

# you can also copy over object categories like database objects
sf_transcribe.database_objects()

# Other objects categories are available:
# sf_transcribe.roles()
# sf_transcribe.warehouses()
# sf_transcribe.user_role_grants()
# sf_transcribe.role_role_grants()
# sf_transcribe.role_object_grants()

# to drop only the database objects:
#sf_transcribe.drop_objects(objects = 'databases')

```



### Considerations
- The intended usage is to update a brand new Snowflake account with the account and database objects of another account. It is not intended to update an existing account. 
- Created user accounts will be created with a default password ("pass123") unless manually specified (SSO is not preserved)
- The "grantee" of roles/users will not be preserved as the temporary user will create all the objects and grants
- The accountadmin will be the owner of all new objects (to be updated in future versions)
- Exception handling is in progress