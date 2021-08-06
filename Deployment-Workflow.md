### Prerequisites

You should need to do this only once, unless something in the setup changes.

1. Set the correct SSH hostname in [inventory/production.yml](https://github.com/openSUSE/ansible-obs/blob/master/inventory/production.yml).
The SSH hostname needs to match the one that points to the reference instance in your SSH config usually found in `~/.ssh/config`. Ask someone in the team if you don't.
2. Set the correct credentials and information regarding the GitHub Deployments and Rocket Chat webhooks as described 
[here](https://github.com/openSUSE/ansible-obs/wiki/Configuration#set-up-credentials-for-github-and-rocketchat).
3. Ensure `obs` is configured as one of your hosts, so can access the reference server via SSH.
4. If you are not on openSUSE Tumbleweed/Leap, run the following command to install zypper-related commands for Ansible: `ansible-galaxy collection install community.general`

### Deploying

1. Check that your VPN is working and you can access the reference server.
2. Check the diff of the changes you are going to introduce and if there are database/data migrations or anything requiring special care, it will be easier to solve any possible failure after deployment. Two possible ways to do this, it depends on what you prefer:
    - `obs_deploy check-diff` (this is from [obs_deploy](https://github.com/vpereira/obs_deploy) and it's in the `bin` directory of `ansible-obs`). 
    - Directly on GitHub at https://github.com/openSUSE/open-build-service/compare/commit1...commit2. `commit1` is the version currently deployed, you get it from `obs_deploy deployed-version`. `commit2` is the version to be deployed, you get it from `obs_deploy available-package` by taking the commit SHA from the output (as highlighted here: _Available package: obs-api-2.11~alpha.20210623T143055.`cb94d5bb1c`-12578.1.noarch.rpm_)
3. Check if there is a monkey patch in the server and act accordingly.
4. Deploy! Use the correct playbook depending on the changes to be deployed:
    
    - Most of the time we deploy only code changes that don't introduce any changes on the database schema or require to stop the Apache Server for other reasons. Ansible will abort the operation in case the package contains one/multiple database/data migration(s). If that is the case, check the other options below.

        ```
        ansible-playbook -i inventory/production.yml deploy_without_migration.yml -vv
        ```

    - Some database/data migrations are non-disruptive and therefore don't cause downtimes. The corresponding Ansible playbook will skip the step of putting the Apache server into maintenance mode. You need to check upfront if the database/data migration is a non-disruptive one, Ansible is not able to distinguish between those two cases. Once you've confirmed that there won't be downtimes, go ahead. Otherwise, see the other option below.

        ```
        ansible-playbook -i inventory/production.yml deploy_with_migration_without_downtime.yml -vv
        ```
    
    - In many cases, database migrations require to stop all interactions of the application with the database while they are getting executed. Therefore causing downtimes. **Database migrations with downtime should run in the maintenance window Thursday 8AM - 10AM CET/CEST**

        ```
        ansible-playbook -i inventory/production.yml deploy_with_migration.yml -vv
        ```
 
### Using docker-compose

As an alternative you can user docker as explained in the [README](https://github.com/openSUSE/ansible-obs#how-to-run-it-in-production-using-docker)

### Extras

We can use [obs_deploy](https://github.com/vpereira/obs_deploy) which provides useful information to anyone about to deploy:

* `obs_deploy check-diff` displays the changes that are going to apply.
* `obs_deploy pending-migrations` will let you know if there is any pending migration.
* `obs_deploy available-package` Displays the currently available package version. 
* `obs_deploy systemctl --host=<the host to connect to> --user=<username>` Return the status of some vital systemd services we use for the OBS service. The host should be the same one configured in [inventory/production.yml](https://github.com/openSUSE/ansible-obs/blob/master/inventory/production.yml). The user should be the user configured in your `~/.ssh/config` for that host.
* `obs_deploy --help` to discover more interesting commands.
