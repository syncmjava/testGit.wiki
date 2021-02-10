* find . -type f -name 'verify_backup_table_20210209*.dump' | xargs ls -r | xargs basename
* aws s3 cp s3://bucket/table-backup/20210209/ . --recursive  --include "verify_backup_table_20210209*.dump" 

