# 手順

## 1. (リモート側）rootでリモートにアクセスする

```sh
soedatetsurou@soedatetsurounoMacBook-Pro ~ % ssh xserver
Activate the web console with: systemctl enable --now cockpit.socket

Last login: Wed Mar 29 11:00:17 2023 from 126.216.10.93
[root@x162-43-7-42 ~]#
```

## 2. (リモート側）作業用ユーザを作成する

```sh
[root@x162-43-7-42 ~]# useradd worker-rocky
[root@x162-43-7-42 ~]# passwd worker-rocky
Changing password for user worker-rocky.
New password:
BAD PASSWORD: The password is shorter than 8 characters
Retype new password:
passwd: all authentication tokens updated successfully.

# 登録されているか確認
[root@x162-43-7-42 ~]# cat /etc/passwd | grep worker-rocky
worker-rocky:x:1002:1002::/home/worker-rocky:/bin/bash
[root@x162-43-7-42 ~]# cat /etc/group | grep worker-rocky
worker-rocky:x:1002:

# 作業用ユーザをwheelグループに追加する。
# wheelグループとは、sudoが利用できるデフォルトのグループである。
[root@x162-43-7-42 ~]# cat /etc/group | grep wheel
wheel:x:10:
[root@x162-43-7-42 ~]# usermod -aG wheel worker-rocky
[root@x162-43-7-42 ~]# cat /etc/group | grep wheel
wheel:x:10:worker-rocky
```

## 3. (ローカルPC）鍵ペアを作る

```sh
# 推奨が、最近では、rsa ではなく、　ed25519 らしい。
soedatetsurou@soedatetsurounoMacBook-Pro ~ % ssh-keygen -t ed25519 -C ""
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/soedatetsurou/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /Users/soedatetsurou/.ssh/id_ed25519
Your public key has been saved in /Users/soedatetsurou/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:XXH5uA+3tLfL33MsjB5cyWXQvUoY77zVBR8BfYKtL94
The key's randomart image is:
+--[ED25519 256]--+
|            .+=+o|
|           ..o=++|
|            =. **|
|         . o.+.=+|
|        S . +.=.o|
|           ..=+oo|
|           .o=+=o|
|            ooE+*|
|           ..  =X|
+----[SHA256]-----+

# 作られたことを確認する。
soedatetsurou@soedatetsurounoMacBook-Pro ~ % ll /Users/soedatetsurou/.ssh/id_ed25519*
-rw-------  1 soedatetsurou  staff  387  8 11 17:43 /Users/soedatetsurou/.ssh/id_ed25519
-rw-r--r--  1 soedatetsurou  staff   82  8 11 17:43 /Users/soedatetsurou/.ssh/id_ed25519.pub

# わかりづらいので鍵の名前をかえる
soedatetsurou@soedatetsurounoMacBook-Pro ~ % mv /Users/soedatetsurou/.ssh/id_ed25519 /Users/soedatetsurou/.ssh/id_worker-rocky
soedatetsurou@soedatetsurounoMacBook-Pro ~ % mv /Users/soedatetsurou/.ssh/id_ed25519.pub /Users/soedatetsurou/.ssh/id_worker-rocky.pub

# 変わったことを確認する
soedatetsurou@soedatetsurounoMacBook-Pro ~ % ll /Users/soedatetsurou/.ssh/id_worker*
-rw-------  1 soedatetsurou  staff  387  8 11 17:43 /Users/soedatetsurou/.ssh/id_worker-rocky
-rw-r--r--  1 soedatetsurou  staff   82  8 11 17:43 /Users/soedatetsurou/.ssh/id_worker-rocky.pub
```


### 参考サイト
https://zenn.dev/pino0701/articles/vps_initial_setting