# Upgrading your turnkey from v4 to v5

There is only a single step to upgrading an iReceptor Turnkey repository from v3 to v4. It is necessary to upgrade the software itself, and this is done through the normal iReceptor Turnkey upgrade process. There is no requirement to update the data in the repository, as v5 still supports AIRR Community v1.4.

## Upgrading the iReceptor Turnkey software

This is relatively straight forward, and follows the normal iReceptor Turnkey upgrade process.

### Stop the turnkey
```
scripts/stop_turnkey.sh
```

### Switch to the Git branch production-v4
```
git checkout production-v4
```

### Run the update script 
```
scripts/update_turnkey.sh
```

:warning: This update script will also check if your repository requires any data update to match the AIRR v1.4 specificiation. If it does, it will refer you to  [Upgrading the data in your iReceptor Turnkey repository](updating_the_database_1.4.md).
