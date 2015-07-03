**1** - On file _/etc/ssh/sshd_config_ make the following changes (using an editor like nano or vim. Do not forget to edit as super user - using sudo):
 * Uncomment line regarding the use of public keys (_AuthorizedKeysFile     %h/.ssh/authorized_keys_)
 * Uncomment line regarding GSSAPI Authentication (_GSSAPIAuthentication no_) and Kerberos Authentication (_KerberosAuthentication no_)
 * Add _UseDNS no_ on the end of the file

**2** - Create the _authorized_keys file_ (using _mkdir ~/.ssh/ && touch ~/.ssh/authorized_keys_) and put your SSH public key in the file.

### Reference
* [What is the point of SSHD UsedDNS](http://unix.stackexchange.com/questions/56941/what-is-the-point-of-sshd-usedns-option)