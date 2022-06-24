## snowmad
Snowmad is a Python package that provides utilities to transcribe snowflake objects. Currently transcribing objects form Snowflake to Terraform and transcribing objects from Snowflake to another Snowflake account is the primary focus of this package. The goal of this package is to cut down on writing one off scripts or manually wirting ddl for copying snowflake objects.

## Supported Transcriptions
**Terraform**
- Transcribe snowflake users, roles, and role grants to terraform format
- Currently terraform can import state, but cannot generate a config file from the imported state
- To be used with snowflake provider (snowflake-labs/snowflake)

**Snowflake Accounts**
- Copy databse objects ddl from one Snowflake account to another
- Copy account level objects from one account to another including: warehouses, users, roles, and grants

**More to come??**
