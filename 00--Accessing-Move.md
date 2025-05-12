
> Note:
> These tools are third-party and require SSH access. That means:
> * There’s a real risk (though unlikely) of breaking things, including potentially bricking a device. You are accessing the Move in ways it was not designed to do.
> * Ableton can’t offer individual support if something goes wrong.
> * If issues do arise, the documented restore procedure is the fallback – you use this at their own risk. Information on this procedure can be found in Center Code under [Documentation](https://ableton.centercode.com/project/article/item.html?cap=ecd3942a1fe3405eb27a806608401a0b&arttypeid={e70be312-f44a-418b-bb74-ed1030e3a49a}&artid={C0A2D9E2-D52F-4DEB-8BEE-356B65C8942E}).


In order to do anything on the Move itself, you'll need to gain access to the system itself via SSH.

# SSH

Add an SSH key at http://move.local/development/ssh

Steps:

1. If you do not already have an SSH key on your computer in ~/.ssh, generate one. Steps can be found https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent, for instance.
2. Add the contents of your public key, (i.e. `id_rsa.pub`) to the submission form at http://move.local/development/ssh
3. you can now log in via your choice of SSH client. On MacOS, in a new Terminal window you can log in with `ssh root@move.local` or `ssh ableton@move.local`

# SFTP

Since firmware 1.3.0, SFTP is enabled by default. The `sftp-server` binary is located in `/usr/libexec/`.

Restarting move, you will now have access to the device via SSH and can download and upload files via SFTP.


***

There are other things accessible at `move.local/development`, including joining the Beta channel, enabling feature flags, viewing logs, manually updating firmware, some options for testing localization, and performance metrics.

Logs are additionally accessible at `move.local/advanced/logs`