# 0.9.0 (Nov 28, 2026)
* Added `app/running_tasks`, `app/compute_time`, `app/cpu` and `app/memory` charts from `ECS/ContainerInsights`, matching `aws-fargate-task`. They are omitted when the cluster has Container Insights off (`container_insights_enabled` output of `aws-ecs` 0.5.0+): tasks started with RunTask have no free `AWS/ECS` equivalent. Clusters without the output are treated as enabled.
* Added `invocations` chart (`AWS/Events` Invocations and FailedInvocations per trigger) when capabilities attach events.

# 0.8.0 (Oct 28, 2026)
* `log_reader` and `metrics_reader` outputs are no longer sensitive (upgraded `nullstone-modules/logs/aws` to `~> 0.3.0`), so stack members below Architect can view logs and metrics.

# 0.7.0 (Oct 2, 2026)
* Upgraded `nullstone-io/ns` provider to `~> 0.13.0`.
* Replaced `ns_env_variables` and `ns_secret_keys` with the layered `ns_env_layout`, `ns_env_values`, and `ns_env_platform_data` data sources to aggregate environment variables and secrets.
* Emitted the `env` platform data record, including the source of each variable and the Secrets Manager ARN of each managed secret.
* Upgraded capability scaffolding to emit `capability` on capability outputs and `cap_prefixes`.

# 0.6.1 (Jul 15, 2026)
* Added `image_repo_name` to capability `app_metadata`.

# 0.6.0 (Jun 19, 2026)
* Upgraded `nullstone-io/ns` provider to `~> 0.11.0`.
* Used `aws_tags` from `data.ns_workspace` to tag all resources via provider `default_tags`.
* Upgraded capability scaffolding to reduce conflicts.

# 0.5.3 (Jul 10, 2026)
* Fixed ns tf provider.

# 0.5.2 (Jun 10, 2026)
* Upgraded terraform providers.

# 0.5.1 (May 26, 2026)
* Use "latest" revision to trigger task via events.

# 0.5.0 (Mar 22, 2026)
* Migrated from AWS access keys to IAM roles for automation roles (push, deploy, log reader).

# 0.4.2 (Mar 05, 2026)
* Upgrade to latest ns terraform provider to improve env var interpolation

# 0.4.1 (Sep 29, 2025)
* Configure log retention via cluster configuration.****

# 0.4.0 (Sep 22, 2025)
* Upgraded terraform providers.

# 0.3.25 (Aug 28, 2025)
* Fixed `var.memory` description.

# 0.3.24 (Aug 19, 2025)
* Fixed syntax constructing `linuxParameters`.

# 0.3.23 (Aug 19, 2025)
* Fixed syntax constructing `linuxParameters`.

# 0.3.22 (Aug 19, 2025)
* Fixed kernel capabilities included in `linuxParameters`.

# 0.3.21 (Aug 18, 2025)
* Added support for `linuxParameters` in capabilities.

# 0.3.20 (Jul 21, 2025)
* Upgraded all terraform providers to latest.

# 0.3.19 (Jul 09, 2025)
* Added `nullstone.io/version` tag to task definition.

# 0.3.18 (Mar 31, 2025)
* Fixed `launch_type` injected into capabilities.

# 0.3.17 (Mar 31, 2025)
* Fixed contract for linux kernel capabilities from Nullstone capabilities.

# 0.3.16 (Mar 31, 2025)
* Fixed configuration of linux parameters.

# 0.3.15 (Mar 19, 2025)
* Added support for linux kernel capabilities from Nullstone capabilities.
* Added support for ulimits from Nullstone capabilities.

# 0.3.14 (Mar 10, 2025)
* Emitting `subnet_ids` in `app_metadata` as comma-delimited string.

# 0.3.13 (Mar 10, 2025)
* Added `subnet_ids` to capabilities variables `app_metadata`.

# 0.3.12 (Jan 22, 2025)
* When an app secret is removed, it is immediately deleted from AWS secrets manager.

# 0.3.11 (Apr 29, 2024)
* Fixed launching of tasks using `nullstone exec`.

# 0.3.10 (Feb 14, 2024)
* Added GPU support.

# 0.3.9 (Feb 10, 2024)
* Added permissions to list image tags in image repository.

# 0.3.8 (Nov 09, 2023)
* Update lockfile.

# 0.3.6 (Nov 09, 2023)
* Update lockfile.

# 0.3.5 (Nov 02, 2023)
* Fix typo with encryption key.

# 0.3.4 (Nov 02, 2023)
* Enable `force_delete` on image repository to prevent destroy failure.

# 0.3.3 (Oct 04, 2023)
* Added support for secrets interpolation.

# 0.3.0 (Aug 08, 2023)
* Added compliance scanning.
* Updated `README.md` with application management info.
* Fix compliance issues.

# 0.2.7 (Aug 03, 2023)
* Fixed `event` capabilities attachment.

# 0.2.6 (Jul 25, 2023)
* Switched to using the cluster from the namespace to ensure proper isolation.

# 0.2.5 (Jun 23, 2023)
* Added optional `var.command` to override image `CMD`.

# 0.2.4 (Jun 21, 2023)
* Fixed "known after apply" for event capabilities.

# 0.2.3 (Jun 21, 2023)
* Fix `launch_type` of events to `ECS`.

# 0.2.2 (Jun 21, 2023)
* Added support for events.
* Changed `task_definition_arn` to `task_definition_name` to avoid cyclical dependencies.

# 0.2.1 (Jun 20, 2023)
* Added `task_definition_arn` and `launch_type` to `app_metadata` for capabilities.

# 0.2.0 (Apr 25, 2023)
* Changed `cluster` connection to `cluster-namespace` connection.
* Dropped `service_` prefix from variables.

# 0.1.0 (Feb 28, 2023)
* Fixed generation of capability variables when the variable has no value.
* Added support for environment variable interpolation.
