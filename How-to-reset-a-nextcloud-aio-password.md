How to reset a nextcloud aio password

Reset password nextcloud

The right container would be nextcloud-aio-nextcloud.

```
sudo docker exec -it nextcloud-aio-nextcloud bash
```

```
$ sudo -u www-data php /var/www/nextcloud/occ user:resetpassword admin
```
https://help.nextcloud.com/t/reset-or-create-new-admin-user-from-cli-in-docker-environment/170964/2
