This is the recommended setup for project team members who may need to connect to database instances on a test VM but don't need full SSH access.

## Setting up access

- `sudo useradd -U -m -s /bin/false <username>`
- `sudo mkdir -p ~<username>/.ssh`
- add a public key from the user: `sudo tee -a ~<username>/.ssh/authorized_keys`
- `sudo chmod -R go-rwx ~<username>`
- `sudo chown -R <username>:<username> ~<username>`

The user should then be able to create SSH tunnels to the internal db instances; for example:

`ssh -N -L <local port>:localhost:3432 <vm FQDN>`

They can then connect via a PostgreSQL client locally; for example:

`psql -h localhost -p <local port> -U <db user> <database>`

## Revoking access

- `sudo userdel -r -f <username>`