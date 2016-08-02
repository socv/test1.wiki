# logrotateのマイブームのメモ

## cronからの呼び出し

anacronのdailyやcron.dailyなどの1日1度の実行ではなく、10分に1度や数分に1度くらいはlogrotateを実行する。
maxsizeを越えるサイズになっていれば頻繁にrotateして圧縮。

## conf

### 圧縮

```
compressext .xz
uncompresscmd /usr/bin/unxz
compresscmd /usr/bin/xz
compress
delaycompress
```

### 権限

syslog などはだいたいこんな感じ

```
create 640 root {ログ読み込み許可用のグループ名}
createolddir 750 root {ログ読み込み許可用のグループ名}
```

### 古いログ

dateformat に `%s` を含めることで、一日に複数回rotate可能

```
olddir {古いログの移動先ディレクトリ名}
dateext
dateformat -%Y%m%d-%s
notifempty
```

### 保存期間

保存したい日数は `rotate` ではなく `maxage` で設定

```
maxage {保存したい日数}
rotate {maxageの10倍から20倍くらい}
```

### maxsize

`maxsize` を指定し、大きくなりすぎている場合、一日に何度もrotate

```
maxsize {何らかの大きさ}
```

指定する値は、例えば `100M` など。環境や要望に応じて調整

