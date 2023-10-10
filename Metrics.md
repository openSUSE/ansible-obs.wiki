For the record, we paste here the times we get in the output of some ansible-obs deployments:


* **Date:** 2023/10/10
* **Changes:** https://github.com/openSUSE/open-build-service/compare/9161e18f949d4ce448677f0254ff6194852ca8a8...791b07c00d1ab5b8fe6d7c417141b3816f9c9bbf
* **Playbook:** deploy_with_migration_without_downtime.yml

```
PLAY [Deploy obs-api package] ********************************************************************************************

TASK [Gathering Facts] ***************************************************************************************************
Tuesday 10 October 2023  08:34:16 +0000 (0:00:00.221)       0:00:00.221 *******
ok: [obs]

TASK [include_tasks] *****************************************************************************************************
Tuesday 10 October 2023  08:34:23 +0000 (0:00:06.962)       0:00:07.184 *******
included: /home/saraycp/ansible-obs/includes/pending-migration.yml for obs

TASK [check for pending migrations] **************************************************************************************
Tuesday 10 October 2023  08:34:23 +0000 (0:00:00.069)       0:00:07.254 *******
fatal: [obs -> localhost]: FAILED! => {"changed": true, "cmd": "bin/obs_deploy pm", "delta": "0:00:12.703925", "end": "2023-10-10 08:34:36.833189", "msg": "non-zero return code", "rc": 1, "start": "2023-10-10 08:34:24.129264", "stderr": "", "stderr_lines": [], "stdout": "src/api/db/data/20200421121610_backfill_notified_projects.rb\nsrc/api/db/data/20211027143134_backfill_name_from_tokens.rb", "stdout_lines": ["src/api/db/data/20200421121610_backfill_notified_projects.rb", "src/api/db/data/20211027143134_backfill_name_from_tokens.rb"]}
...ignoring

TASK [include_tasks] *****************************************************************************************************
Tuesday 10 October 2023  08:34:36 +0000 (0:00:13.470)       0:00:20.725 *******
included: /home/saraycp/ansible-obs/includes/deployment-block.yml for obs

TASK [check if deployment is being blocked] ******************************************************************************
Tuesday 10 October 2023  08:34:37 +0000 (0:00:00.165)       0:00:20.891 *******
changed: [obs -> localhost]

TASK [include_tasks] *****************************************************************************************************
Tuesday 10 October 2023  08:34:42 +0000 (0:00:05.403)       0:00:26.294 *******
included: /home/saraycp/ansible-obs/includes/zypper-unlock.yml for obs

TASK [unlock obs-api] ****************************************************************************************************
Tuesday 10 October 2023  08:34:42 +0000 (0:00:00.120)       0:00:26.415 *******
changed: [obs]

TASK [include_role : refresh_repositories] *******************************************************************************
Tuesday 10 October 2023  08:34:46 +0000 (0:00:03.392)       0:00:29.808 *******

TASK [refresh_repositories : Debug ssh_host] *****************************************************************************
Tuesday 10 October 2023  08:34:46 +0000 (0:00:00.291)       0:00:30.100 *******
ok: [obs] => {
    "msg": "We are running on obs"
}

TASK [refresh_repositories : Refresh zypper repos] ***********************************************************************
Tuesday 10 October 2023  08:34:46 +0000 (0:00:00.103)       0:00:30.204 *******
ok: [obs]

TASK [include_role : deploy] *********************************************************************************************
Tuesday 10 October 2023  08:34:56 +0000 (0:00:09.585)       0:00:39.789 *******

TASK [deploy : There is new update available] ****************************************************************************
Tuesday 10 October 2023  08:34:56 +0000 (0:00:00.185)       0:00:39.975 *******
ok: [obs -> localhost]

TASK [deploy : zypper up 'obs-api'] **************************************************************************************
Tuesday 10 October 2023  08:34:58 +0000 (0:00:02.640)       0:00:42.616 *******
changed: [obs]

TASK [include_role : run_migrations] *************************************************************************************
Tuesday 10 October 2023  08:35:44 +0000 (0:00:45.728)       0:01:28.345 *******

TASK [run_migrations : run data migration] *******************************************************************************
Tuesday 10 October 2023  08:35:44 +0000 (0:00:00.272)       0:01:28.618 *******
changed: [obs]

TASK [include_role : enable_flipper_features_for_group] ******************************************************************
Tuesday 10 October 2023  08:35:54 +0000 (0:00:09.389)       0:01:38.008 *******

TASK [enable_flipper_features_for_group : enable flipper features for group] *********************************************
Tuesday 10 October 2023  08:35:54 +0000 (0:00:00.306)       0:01:38.314 *******
changed: [obs]

RUNNING HANDLER [deploy : debug task] ************************************************************************************
Tuesday 10 October 2023  08:36:04 +0000 (0:00:10.080)       0:01:48.394 *******
ok: [obs] => {
    "msg": "Called for obs"
}

RUNNING HANDLER [deploy : obs-delayed-consistency-check] *****************************************************************
Tuesday 10 October 2023  08:36:04 +0000 (0:00:00.269)       0:01:48.664 *******
ok: [obs] => (item=obs-clockwork)
ok: [obs] => (item=obs-delayedjob-queue-consistency_check)
ok: [obs] => (item=obs-delayedjob-queue-default)
ok: [obs] => (item=obs-delayedjob-queue-issuetracking)
ok: [obs] => (item=obs-delayedjob-queue-mailers)
ok: [obs] => (item=obs-delayedjob-queue-project_log_rotate)
ok: [obs] => (item=obs-delayedjob-queue-quick@0)
ok: [obs] => (item=obs-delayedjob-queue-quick@1)
ok: [obs] => (item=obs-delayedjob-queue-quick@2)
ok: [obs] => (item=obs-delayedjob-queue-releasetracking)
ok: [obs] => (item=obs-delayedjob-queue-staging)

RUNNING HANDLER [deploy : run curl] **************************************************************************************
Tuesday 10 October 2023  08:36:43 +0000 (0:00:38.345)       0:02:27.009 *******
changed: [obs -> localhost]

TASK [include_tasks] *****************************************************************************************************
Tuesday 10 October 2023  08:36:44 +0000 (0:00:01.493)       0:02:28.503 *******
included: /home/saraycp/ansible-obs/includes/zypper-lock.yml for obs

TASK [lock obs-api] ******************************************************************************************************
Tuesday 10 October 2023  08:36:44 +0000 (0:00:00.175)       0:02:28.679 *******
changed: [obs]

TASK [include_tasks] *****************************************************************************************************
Tuesday 10 October 2023  08:36:48 +0000 (0:00:03.452)       0:02:32.132 *******
included: /home/saraycp/ansible-obs/includes/github-deployment.yml for obs

TASK [get obs deployed version] ******************************************************************************************
Tuesday 10 October 2023  08:36:48 +0000 (0:00:00.203)       0:02:32.335 *******
changed: [obs -> localhost]

TASK [update github deployment] ******************************************************************************************
Tuesday 10 October 2023  08:36:50 +0000 (0:00:01.916)       0:02:34.252 *******
changed: [obs -> localhost]

PLAY RECAP ***************************************************************************************************************
obs                        : ok=21   changed=10   unreachable=0    failed=0    skipped=0    rescued=0    ignored=1

Tuesday 10 October 2023  08:36:54 +0000 (0:00:04.398)       0:02:38.650 *******
===============================================================================

deploy : zypper up 'obs-api' --------------------------------------------------------------------------------------45.73s
deploy : obs-delayed-consistency-check ----------------------------------------------------------------------------38.35s
check for pending migrations --------------------------------------------------------------------------------------13.47s
enable_flipper_features_for_group : enable flipper features for group ---------------------------------------------10.08s
refresh_repositories : Refresh zypper repos ----------------------------------------------------------------------- 9.59s
run_migrations : run data migration ------------------------------------------------------------------------------- 9.39s
Gathering Facts --------------------------------------------------------------------------------------------------- 6.96s
check if deployment is being blocked ------------------------------------------------------------------------------ 5.40s
update github deployment ------------------------------------------------------------------------------------------ 4.40s
lock obs-api ------------------------------------------------------------------------------------------------------ 3.45s
unlock obs-api ---------------------------------------------------------------------------------------------------- 3.39s
deploy : There is new update available ---------------------------------------------------------------------------- 2.64s
get obs deployed version ------------------------------------------------------------------------------------------ 1.92s
deploy : run curl ------------------------------------------------------------------------------------------------- 1.49s
include_role : enable_flipper_features_for_group ------------------------------------------------------------------ 0.31s
include_role : refresh_repositories ------------------------------------------------------------------------------- 0.29s
include_role : run_migrations ------------------------------------------------------------------------------------- 0.27s
deploy : debug task ----------------------------------------------------------------------------------------------- 0.27s
include_tasks ----------------------------------------------------------------------------------------------------- 0.20s
include_role : deploy --------------------------------------------------------------------------------------------- 0.19s
saraycp@ef4441c9da1b:~/ansible-obs>

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  


```

---

* **Date:** 2023/10/09
* **Changes:** https://github.com/openSUSE/open-build-service/compare/c66dc31a883d2e5d4ca8fffd34a44c17b568e857...9161e18f949d4ce448677f0254ff6194852ca8a8
* **Playbook:** deploy_with_migration_without_downtime.yml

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