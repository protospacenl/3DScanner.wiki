The Jozua scanner has 30 autonomous camera modules. Each module runs an SSH server which can be used for debugging, updating firmware, testing etc. To prevent typing passwords 30 times (e.g. with the utility scripts) it is recommended to generate and add an SSH key to the clients.

For windows use git-bash (or similar unix type shell) for the following steps (all util scripts should be run from git-bash as well)

# Generating the SSH key
If you don't have a public/private key pair yet you will need to generate one:

`ssh-keygen`

To output to a different location instead of the standard `.ssh/id_*` use the `-f` flag. E.g:

`ssh-keygen -f ./jozua_keypair`

**Do not commit this pair to the repository!!**

For the scanner using the default options is fine. When prompted for a passphrase press `return`.

# Adding the public key to the clients
Now copy the generated public key to all clients:

```bash
for i in {101..130}; do ssh-copy-id pi@192.168.2.${i}; done
```

If you generated the keys with the `-f` option add `-i identity-file` to the `ssh-copy-id` command. E.g.:

```bash
ssh-key-gen -f identity
for i in {101..130}; do ssh-copy-id -i identity pi@192.168.2.${i}; done
```

While running this script you will be prompted for the client password 30 times. A good reminder why you are doing this :-)

# The utility scripts
All the utility scripts have a `-i` option. This option needs to be used when you generated the keys with the `-f` option. E.g.:

`./update_scanner.sh -i identity_file`



 