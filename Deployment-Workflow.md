
1. Set the credentials and information needed in `.env` following `.env.template`
    * RocketChat URL where you want to send the notifications after deployment.
    * GitHub token and repository where you are going to track the deployments' history and where you would lock/unlock future deployments. 
2. Ensure `obs` is configured as one of your hosts, so can access the reference server via SSH.
3. Check that your VPN is working and you can access the reference server.
4. Be aware of the changes you are going to introduce. You will detect if there is any migration and it will be easier to solve any possible failure after deployment.
5. Check if there is Monkey Patch in the server and act accordingly.
6. Deploy! Use the correct playbook depending on the case:
    * `ansible-playbook -i inventory/production.yml deploy_without_migration.yml -vv`
    * `ansible-playbook -i inventory/production.yml deploy_with_migration_without_downtime.yml -vv`
    * `ansible-playbook -i inventory/production.yml deploy_with_migration.yml -vv`

Together with this tool, we can use `obs_deploy` that provides a lot of useful commands that help us to understand the whole scenario:

* `obs_deploy check-diff` displays the changes that are going to apply.
* `obs_deploy pending-migration` will let you know if there is any pending migration.
* `obs_deploy available-package` displays the currently available package version.

Run `bin/obs_deploy --help` to discover more interesting commands.