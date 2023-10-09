For the record, we paste here the times we get in the output of some ansible-obs deployments:

* **Date:** 2023/10/09
* **Changes:** https://github.com/openSUSE/open-build-service/compare/c66dc31a883d2e5d4ca8fffd34a44c17b568e857...9161e18f949d4ce448677f0254ff6194852ca8a8
* **Playbook:** ansible-playbook -i inventory/production.yml deploy_with_migration_without_downtime.yml

```
Monday 09 October 2023  09:19:14 +0000 (0:00:03.237)       0:02:22.854 ******** 
=============================================================================== 
deploy : zypper up 'obs-api' -------------------------------------------- 44.66s
deploy : obs-delayed-consistency-check ---------------------------------- 34.76s
check for pending migrations -------------------------------------------- 11.63s
enable_flipper_features_for_group : enable flipper features for group ---- 9.93s
run_migrations : run data migration -------------------------------------- 9.74s
refresh_repositories : Refresh zypper repos ------------------------------ 7.74s
Gathering Facts ---------------------------------------------------------- 4.87s
check if deployment is being blocked ------------------------------------- 4.18s
update github deployment ------------------------------------------------- 3.24s
lock obs-api ------------------------------------------------------------- 2.92s
unlock obs-api ----------------------------------------------------------- 2.91s
deploy : There is new update available ----------------------------------- 2.19s
deploy : run curl -------------------------------------------------------- 1.70s
get obs deployed version ------------------------------------------------- 1.32s
include_role : refresh_repositories -------------------------------------- 0.14s
include_role : deploy ---------------------------------------------------- 0.11s
include_role : enable_flipper_features_for_group ------------------------- 0.09s
include_role : run_migrations -------------------------------------------- 0.09s
include_tasks ------------------------------------------------------------ 0.09s
include_tasks ------------------------------------------------------------ 0.08s
```