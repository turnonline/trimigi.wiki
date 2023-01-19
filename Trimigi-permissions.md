### Global permissions
| Permission name           | Description                       |
| :---                      | :---                              |
| `global.owner`            | Unlimited access to all resources |
| `global.viewer`           | Read only access to all resources |


### trimigi-agent

| Permission name           | Description          |
| :---                      | :---                 |
| `agent.migration.create`  | Create new migration |
| `agent.import.create`     | Create new import    |

### trimigi-job

| Permission name           | Description                     |
| :---                      | :---                            |
| `job.migration.write`     | Create/update job for migration |
| `job.migration.read`      | Read migration jobs             |
| `job.import.write`        | Create/update job for import    |
| `job.import.read`         | Read import jobs                |

### trimigi-project-management

| Permission name                     | Description                     |
| :---                                | :---                            |
| `projectManagement.project.write`   | Create/update project           |
| `projectManagement.project.read`    | Read project                    |
| `projectManagement.project.delete`  | Delete project                  |
| `projectManagement.user.assign`     | Assign users to project         |

### trimigi-batch-management

| Permission name                     | Description                     |
| :---                                | :---                            |
| `batchManagement.migration.write`   | Create/update migration batch   |
| `batchManagement.migration.read`    | Read migration batch            |
| `batchManagement.migration.delete`  | Delete migration batch          |
| `batchManagement.migration.run`     | Run migration batch             |
| `batchManagement.import.write`      | Create/update import batch      |
| `batchManagement.import.read`       | Read import batch               |
| `batchManagement.import.delete`     | Delete import batch             |
| `batchManagement.import.run`        | Run import batch                |

### trimigi-iam

| Permission name                     | Description                        |
| :---                                | :---                               |
| `iam.permissions.write`             | Create/update permissions for user |
| `iam.permissions.read`              | Read user permissions              |
| `iam.permissions.delete`            | Delete user permissions            |

### trimigi-schedule

| Permission name                     | Description                        |
| :---                                | :---                               |
| `schedule.job.write`                | Create/update scheduled job        |
| `schedule.job.read`                 | Read scheduled job                 |
| `schedule.job.delete`               | Delete scheduled job               |
| `schedule.job.run`                  | Manual execution of scheduled job  |

### trimigi-flow

| Permission name                     | Description                  |
| :---                                | :---                         |
| `flow.workload.write`                | Create/update flow workload |
| `flow.workload.read`                 | Read flow workload          |
| `flow.workload.delete`               | Delete flow workload        |
| `flow.workload.run`                  | Run flow workload           |