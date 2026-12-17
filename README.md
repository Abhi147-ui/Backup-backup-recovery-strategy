# Backup-backup-recovery-strategy
Backup Strategy to ensure mission- critical data is being backed up regularly 
# AWS Backup and Recovery Strategy

## Goal
Back up an EC2 server daily, keep a copy in a second region, and prove it can be restored.

## Diagram
```mermaid
flowchart LR
    A[EC2 tagged Backup=Daily] --> B[AWS Backup plan]
    B --> C[Vault: Mumbai]
    C -->|cross-region copy| D[Vault: Singapore]
    D --> E[Restore and verify file]
```

## Steps
1. Created vaults in ap-south-1 and ap-southeast-1
2. Created a daily backup plan with 7-day retention and a copy rule
3. Assigned resources by tag
4. Restored from the copy and verified the test file

## Results
- On-demand backup of Amazon EFS completed successfully.
- Daily backup plan created and EFS file system assigned.

## Next steps
- Confirm the first scheduled backup runs.
- Restore from a recovery point, verify the files and record the time taken.
- Automate restore checks with AWS Backup restore testing.
