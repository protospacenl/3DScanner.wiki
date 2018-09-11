The client application is started at boot by the systemd service [3dscanner.service](https://github.com/protospacenl/3DScanner/blob/master/firmware/fs/3dscanner.service) in `/etc/systemd/system/3dscanner.service`.

# Starting the client service
`sudo systemctl start 3dscanner`

# Stopping the client service
`sudo systemctl stop 3dscanner`

# Logging
The service logs its output to syslog (`/var/log/syslog`)

