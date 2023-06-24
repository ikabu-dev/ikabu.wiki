# 概要
移行が必要なテーブルは以下の4つで、テーブル名の変更もある

`friend_code -> friend_code`

`message_count -> message_count`

`reactions -> user_reaction`

`total_reactions -> reaction`

1. dumpファイル作成
1. Insert文のテーブル名をpythonスクリプトで置換する
1. 置換したファイルから移行不要なテーブルのinsertを削除
1. 本番にマージし `npm run compile` するとprisma-generateされる
1. 置換後のdump.sqlファイルを実行する

# dumpファイル作成
```
sqlite3 ikabu.sqlite3
.output ./dump.txt
.dump
.exit
```

# pythonスクリプトで整形
```python
import re

# ファイルを読み込む
with open('dump.txt', mode='r', encoding='utf-8') as f:
    dump = f.read()

# 置換する
dump = re.sub(r'\breactions\b(?!\w)', 'user_reaction', dump)
dump = re.sub(r'\btotal_reactions\b(?!\w)', 'reaction', dump)

# 置換後のreactionテーブルの2つ目のカラムにNULLが設定されていた場合は"none"に置換する
dump = re.sub(r"(INSERT INTO reaction VALUES\(\d+,)NULL(,[^,]*,[^)]*\);)", r"\1'none'\2", dump)

# "INSERT INTO" で始まる行だけを抽出してファイルに出力する
match = re.findall(r"^INSERT INTO.+?;", dump, re.MULTILINE)

# スクリプトを出力する
with open('new_dump.sql', mode='w', encoding='utf-8') as f:
    f.write('\n'.join(match))
```

# new_dump.sqlから不要なテーブル削除
この5テーブルのみにする
* friend_code
* message_count
* user_reaction
* reaction
* sqlite_sequence

本番マージ後にGitHubActionsが終わったのを確認してnew_dump.sqlを実行