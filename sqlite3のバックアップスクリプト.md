```sh
#!/bin/bash
# SQLite3 backup script

# Database filename
DB="/home/bukichi/main/ikabu/ikabu.sqlite3"

# Backup directory
DIR="/home/bukichi/main/backup"

# Create backup directory if it doesn't exist
if [ ! -d ${DIR} ]; then
  mkdir -p ${DIR}
fi

# Backup filename with datestamp
BACKUP="${DIR}"/backup-$(date +%Y-%m-%d).sql

# Dump database to backup file
/usr/bin/sqlite3 ${DB} ".dump" > ${BACKUP}

# Remove backups older than 1 month
find ${DIR} -name "backup-*" -type f -mtime +30 -delete
```


これをcrontabに追加するには、以下の手順を実行します：

`crontab -e` コマンドを入力して、cronジョブを編集します。

ファイルの最後に、以下の行を追加して、スクリプトを毎週日曜日の午前1時に実行するように設定します。
```
0 1 * * 0 sh /home/bukichi/main/backup/backup.sh
```
