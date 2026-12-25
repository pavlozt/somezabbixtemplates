# Restic monitoring helper scripts

Ansible role (`pavlozt.restic_monitoring_call_z`) that generates helper scripts for monitoring [restic](https://restic.net/) backups.

> Companion role for [`roles-ansible/ansible_role_restic`](https://github.com/roles-ansible/ansible_role_restic).

The role can be called multiple times to create separate scripts for individual backup jobs. Each script parses the JSON output produced by restic (`--json`) and sends the required metric/item to the monitoring system.

## Role Variables

| Variable | Description |
| --- | --- |
| `restic_monitoring_call_script` | Destination path for the generated monitoring script (e.g., `/opt/restic/monitoring-call.sh`). |
| `restic_monitoring_call_item` | Monitoring item key to report the backup timestamp (e.g., `resticbackup.timestamp`). |
| `restic_monitoring_call_summary_item` | Monitoring item key to report the backup summary in JSON format (e.g., `resticbackup.summary_json`). |
| `restic_monitoring_call_log_file` | Path to the log file containing the combined backup output (e.g., `/opt/restic/log/all-backup-output.log`). |

## Example Playbook

### 1. Configure the backup role

Reference the generated script in your `do1jlr.restic` backup job configuration and enable JSON output:

```yaml
roles:
  - role: do1jlr.restic
    tags: restic
    vars:
      restic_backups:
        all:
          name: all
          repo: aws
          src:
             ...
          backup_extra_args: --json
          # This Script parses JSON output for the "all" job
          monitoring_call: /opt/restic/monitoring-call.sh
```

### 2. Deploy the monitoring helper script

Call this role to generate the script(s) for each backup job before running the main backup role:

```yaml
tasks:
    - name: Setup monitoring call
      ansible.builtin.include_role:
        name: pavlozt.restic_monitoring_call_z
        vars:
            restic_monitoring_call_script: "/opt/restic/monitoring-call.sh"
        tags: monitor
```


### 3. Configure Zabbix

Import the [template](https://github.com/pavlozt/somezabbixtemplates/blob/master/backup/restic_job/pavlozt.restic_monitoring_call_z/zabbix-template/restic_backup_job_template.yaml) and link it to the target Zabbix hosts. Adjust trigger thresholds in the host macros.
