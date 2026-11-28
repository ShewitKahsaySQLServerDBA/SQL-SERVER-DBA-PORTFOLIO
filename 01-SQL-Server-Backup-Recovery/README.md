# SQL Server Backup, Recovery & Retention Automation

## Project Overview

This project demonstrates SQL Server backup administration, backup retention management, offsite backup storage, and database recovery testing using Redgate SQL Backup, native SQL Server backup tools, T-SQL, and PowerShell.

## 1. Backup Administration

- Perform database backups using Redgate SQL Backup.
- Use native SQL Server backup tools on servers without Redgate licensing.
- Monitor backup jobs and troubleshoot failures.
- Maintain backup schedules and retention requirements.

## 2. Backup Storage and Retention Strategy

Backups are maintained across multiple storage locations to support recovery, disaster recovery, and data protection.

| Storage Location | Retention / Purpose |
|---|---|
| Local storage | 2 days |
| External storage | 9 days |
| Wasabi cloud storage | Immutable backup storage with an air-gapped protection process |
| Azure Blob Storage | Additional cloud backup storage |

### Backup Protection

- Maintain local and external backup copies.
- Use immutable storage to protect backup files from unauthorized modification or deletion.
- Use an air-gapped backup protection process.
- Leverage cloud storage for additional backup protection.

## 3. PowerShell Automation

- Automate backup file cleanup on servers without Redgate licenses.
- Purge old backup files based on retention policies.
- Reduce manual backup maintenance activities.
- Support consistent backup storage management.

## 4. Monthly Restore Testing

- Restore production database backups to lower environments.
- Verify that backups are successfully restorable.
- Validate database recovery.
- Identify and troubleshoot restore failures.

## 5. Technologies

- Microsoft SQL Server 2012–2022
- SQL Server Management Studio (SSMS)
- Redgate SQL Backup
- T-SQL
- PowerShell
- Wasabi Cloud Storage
- Microsoft Azure Blob Storage

## 6. Project Exercises

- Full, differential, and transaction log backups.
- Database restoration and recovery.
- PowerShell backup retention automation.
- Backup storage and retention management.
- Monthly restore verification.

**Note:** This portfolio contains independent lab demonstrations and technical documentation. It does not contain confidential production scripts or company information.
