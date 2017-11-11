# php-fpm support
As of v0.9.18, php{5.6,7.0,7.1}-fpm are supported.

![php-fpm](https://raw.githubusercontent.com/niiknow/vestacp/master/docs/images/php-fpm.png)

## note
Also, depend on what php-fpm version that you are supporting, you should also added the statement to run it on start-up in your /home/admin/bin/my-startup.sh file similar to this example here: https://github.com/niiknow/vestacp/blob/master/rootfs/sysprepz/admin/bin/my-startup.sh#L23

## upgrade instruction
If you are upgrading from previous version, please ssh into the docker vesta and run the following command:

```sh
sudo bash /bin/vesta-update.sh
```
