# Useful shell scripts

## Before using the scripts
The Odroids should be configured well before using the shell scripts. Because commands are sent over ssh, not all environment variables are available. ros and orocos commands will not be found. Therefore, open `/etc/ssh/sshd_config` on the Odroid and add following option: `PermitUserEnvironment yes`.
Now, ask for the environment variables, by using `env`. Copy the whole list, make a file `~/.ssh/environment`, and paste it there. Reboot the system. Now everything should work well.