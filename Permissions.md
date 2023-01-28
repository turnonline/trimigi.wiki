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

### trimigi-project

| Permission name                     | Description                     |
| :---                                | :---                            |
| `project.write`                     | Update project                  |
| `project.project.read`              | Read project                    |
| `project.project.delete`            | Delete project                  |
| `project.user.assign`               | Assign users to project         |

### trimigi-batch-management

| Permission name           | Description                     |
| :---                      | :---                            |
| `batch.migration.write`   | Create/update migration batch   |
| `batch.migration.read`    | Read migration batch            |
| `batch.migration.delete`  | Delete migration batch          |
| `batch.migration.run`     | Run migration batch             |
| `batch.import.write`      | Create/update import batch      |
| `batch.import.read`       | Read import batch               |
| `batch.import.delete`     | Delete import batch             |
| `batch.import.run`        | Run import batch                |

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