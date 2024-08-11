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

## 3. 