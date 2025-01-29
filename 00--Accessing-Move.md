In order to do anything on the Move itself, you'll need to gain access to the system itself via SSH.

# SSH

Add an SSH key at http://move.local/development/ssh

Steps:

1. If you do not already have an SSH key in ~/.ssh, Generate one. Steps can be found https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent, for instance.
2. Add the contents of your public key, (i.e. `id_rsa.pub`) to the submission form at http://move.local/development/ssh
3. you can now log in via your choice of SSH client. On MacOS, in a new Terminal window you can log in with `ssh root@move.local` or `ssh ableton@move.local`

# SFTP (Beta Firmware only)

If your Move is running a beta build, it includes an `sftp-server` binary in `/lib/usrexec/`. To enable SFTP support, edit `/etc/sshd/sshd_config` and uncomment the following line by removing the leading #:

`#Subsystem      sftp    /usr/libexec/sftp-server`

Restarting move, you will now have access to the device via SSH and can download and upload files via SFTP.


***

There are other things accessible in `/development`, including joining the Beta channel, enabling feature flags, viewing logs, manually updating firmware, some options for testing localization, and performance metrics.

Logs are additionally accessible at `/advanced/logs`