# Intel HammerDB TPROC-C Benchmark Configuration and Reproducibility Reference for Oracle Database on AWS RDS

This guide documents the complete, reproducible configuration of the RDS for Oracle benchmark: the AWS RDS instance and engine settings, the Oracle Database configuration, the HammerDB TPROC-C workload, the execution and fairness controls, and every metric and artifact collected for analysis. Every script used is included in this guide. The benchmark compares Intel CPU generations (Skylake, Sapphire Rapids and Granite Rapids) separately within the general-purpose (`m`) and memory-optimized (`r`) RDS instance families. Example used in this guide references:

- Oracle Database 19c Enterprise Edition on AWS RDS db.m5.4xlarge, db.m7i.4xlarge and db.m8i.4xlarge (16 vCPU / 64 GiB).
- Oracle Database 19c Enterprise Edition on AWS RDS db.r5.4xlarge, db.r7i.4xlarge and db.r8i.4xlarge (16 vCPU / 128 GiB).

> **Note:** This is a HammerDB TPROC-C-derived workload, not an official audited TPC-C benchmark. Results must not be represented as official TPC-C results. The primary comparison metric is the median NOPM (New Orders Per Minute); TPM is retained as a secondary capacity metric.

**Revision Record**
| Date | Rev. | Description |
|------|------|-------------|
| 11/30/2026 | 1.0 | Initial Release |

**Table of Contents**

- [Intel HammerDB TPROC-C Benchmark Configuration and Reproducibility Reference for Oracle Database on AWS RDS](#intel-hammerdb-tproc-c-benchmark-configuration-and-reproducibility-reference-for-oracle-database-on-aws-rds)
  - [1. Amazon RDS Instance \& Engine Configuration](#1-amazon-rds-instance--engine-configuration)
    - [1.1 Systems under test](#11-systems-under-test)
    - [1.2 Network topology](#12-network-topology)
    - [1.3 Provisioning commands](#13-provisioning-commands)
  - [2. Oracle Database Configuration](#2-oracle-database-configuration)
    - [2.1 Parameter groups](#21-parameter-groups)
    - [2.2 Storage and redo log layout](#22-storage-and-redo-log-layout)
    - [2.3 Tablespaces and benchmark user](#23-tablespaces-and-benchmark-user)
    - [2.4 Shared-pool hot objects](#24-shared-pool-hot-objects)
    - [2.5 Automated maintenance windows](#25-automated-maintenance-windows)
  - [3. HammerDB TPROC-C Workload Configuration](#3-hammerdb-tproc-c-workload-configuration)
    - [3.1 Schema build](#31-schema-build)
    - [3.2 Connection settings](#32-connection-settings)
    - [3.3 Timed-run settings (per sample)](#33-timed-run-settings-per-sample)
    - [3.4 VU ladder, screening and confirmation](#34-vu-ladder-screening-and-confirmation)
    - [3.5 Same-VU peer comparison](#35-same-vu-peer-comparison)
    - [3.6 AWS EC2 Load Generator VM](#36-aws-ec2-load-generator-vm)
  - [4. Execution and Fairness Controls](#4-execution-and-fairness-controls)
  - [5. Metrics and Artifacts](#5-metrics-and-artifacts)
    - [5.1 Benchmark output](#51-benchmark-output)
    - [5.2 Amazon CloudWatch and Performance Insights](#52-amazon-cloudwatch-and-performance-insights)
    - [5.3 Oracle AWR (optional)](#53-oracle-awr-optional)
  - [6. Pre-Run Review Checklist](#6-pre-run-review-checklist)
  - [7. Troubleshooting](#7-troubleshooting)


## 1. Amazon RDS Instance & Engine Configuration

Common to all instances to be benchmarked. Storage, engine and network settings are identical on every target, so only the CPU generation (within a series) differs.

| RDS / engine setting | Value |
| --- | --- |
| Engine | `oracle-ee` (Oracle Database 19c Enterprise Edition) |
| Engine version | Latest available Oracle 19c RDS engine version, resolved at provisioning time unless `ORACLE_ENGINE_VERSION` is supplied |
| Engine version fallback | `19.0.0.0.ru-2024-10.rur-2024-10.r1` |
| Validated engine version | 19.32.0.0.0, non-CDB (as reported by AWR) |
| Database architecture | Non-CDB |
| License model | `bring-your-own-license` (Enterprise Edition with the Partitioning option; Diagnostics Pack required only for AWR) |
| Region / Availability Zone | `us-east-1`, single AZ for all RDS targets and the load generator |
| Storage type | `io2` |
| Allocated storage | 2,560 GiB |
| Provisioned IOPS | 40,000 |
| Multi-AZ | false (single-AZ) |
| Backup retention | 0 (automated backups disabled) |
| Auto minor version upgrade | Disabled |
| Performance Insights | Enabled, 7-day retention |
| Port | 1521 |
| DB name / service name | `ORCL` |
| Master username | `admin` |
| Parameter groups | `bench-oracle-m-series` (64 GiB) and `bench-oracle-r-series` (128 GiB); see [2.1](#21-parameter-groups) |

### 1.1 Systems under test

| Series | RDS instance class | Intel CPU generation | vCPUs | Memory | DB instance identifier | Parameter group |
| --- | --- | --- | ---: | ---: | --- | --- |
| General purpose | db.m5.4xlarge | Skylake | 16 | 64 GiB | `rds-bench-m5` | `bench-oracle-m-series` |
| General purpose | db.m7i.4xlarge | Sapphire Rapids | 16 | 64 GiB | `rds-bench-m7i` | `bench-oracle-m-series` |
| General purpose | db.m8i.4xlarge | Granite Rapids | 16 | 64 GiB | `rds-bench-m8i` | `bench-oracle-m-series` |
| Memory optimized | db.r5.4xlarge | Skylake | 16 | 128 GiB | `rds-bench-r5` | `bench-oracle-r-series` |
| Memory optimized | db.r7i.4xlarge | Sapphire Rapids | 16 | 128 GiB | `rds-bench-r7i` | `bench-oracle-r-series` |
| Memory optimized | db.r8i.4xlarge | Granite Rapids | 16 | 128 GiB | `rds-bench-r8i` | `bench-oracle-r-series` |

Compare CPU generations within each series. Do not attribute m-series versus r-series differences solely to the CPU, because their memory capacities differ.

### 1.2 Network topology

| Setting | Value |
| --- | --- |
| VPC | Dedicated VPC, `10.100.0.0/16`, DNS hostnames and DNS support enabled |
| Primary subnet | `10.100.1.0/24` in the target AZ; hosts the RDS targets and the EC2 load generator |
| Secondary subnet | `10.100.2.0/24` in a second AZ; required only by the RDS DB subnet group |
| Internet gateway | Attached to the VPC, default route `0.0.0.0/0` (EC2 SSH access) |
| DB subnet group | Primary and secondary subnets |
| Security group ingress | TCP/1521 and all traffic from the same security group (EC2 client to RDS) |
| SSH ingress | TCP/22, restricted to the approved operator address range |

Provisioning initially opens TCP/22 to `0.0.0.0/0`. Restrict it to the approved operator range before an approved run:

```bash
aws ec2 revoke-security-group-ingress --group-id <insert here: security group ID> \
    --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id <insert here: security group ID> \
    --protocol tcp --port 22 --cidr <insert here: approved operator CIDR>
```

### 1.3 Provisioning commands

Resolve the Oracle 19c engine version and its parameter-group family, then create the two parameter groups:

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION="${AWS_REGION}"

ORACLE_ENGINE_VERSION=$(aws rds describe-db-engine-versions \
    --engine oracle-ee \
    --query "DBEngineVersions[?starts_with(EngineVersion,'19.')].EngineVersion | sort(@) | [-1]" \
    --output text)

PG_FAMILY=$(aws rds describe-db-engine-versions \
    --engine oracle-ee \
    --engine-version "${ORACLE_ENGINE_VERSION}" \
    --query 'DBEngineVersions[0].DBParameterGroupFamily' \
    --output text)

aws rds create-db-parameter-group \
    --db-parameter-group-name bench-oracle-m-series \
    --db-parameter-group-family "${PG_FAMILY}" \
    --description "HammerDB tuned params for 16-vCPU m-series 64 GiB instances"

aws rds create-db-parameter-group \
    --db-parameter-group-name bench-oracle-r-series \
    --db-parameter-group-family "${PG_FAMILY}" \
    --description "HammerDB tuned params for 16-vCPU r-series 128 GiB instances"
```

Apply the parameters in [2.1](#21-parameter-groups), then create each RDS instance. Repeat for every row in [1.1](#11-systems-under-test), changing the identifier, instance class and parameter group. The master password must be 30 characters or fewer and must not contain `/`, `@`, `"` or spaces.

```bash
read -rsp 'RDS admin password: ' RDS_PASSWORD; echo; export RDS_PASSWORD

aws rds create-db-instance \
    --db-instance-identifier rds-bench-m5 \
    --db-instance-class db.m5.4xlarge \
    --engine oracle-ee \
    --engine-version "${ORACLE_ENGINE_VERSION}" \
    --master-username admin \
    --master-user-password "${RDS_PASSWORD}" \
    --allocated-storage 2560 \
    --storage-type io2 \
    --iops 40000 \
    --db-name ORCL \
    --license-model bring-your-own-license \
    --availability-zone us-east-1a \
    --db-subnet-group-name <insert here: DB subnet group> \
    --vpc-security-group-ids <insert here: security group ID> \
    --db-parameter-group-name bench-oracle-m-series \
    --enable-performance-insights \
    --performance-insights-retention-period 7 \
    --no-multi-az \
    --no-auto-minor-version-upgrade \
    --backup-retention-period 0 \
    --tags "Key=BenchmarkRun,Value=true" "Key=InstanceFamily,Value=db.m5.4xlarge"
```

## 2. Oracle Database Configuration

### 2.1 Parameter groups

Two custom parameter groups are used because the m-series and r-series have different memory sizes. All other parameters remain at RDS defaults, including `db_block_checking=MEDIUM` and `archive_lag_target=300` (a log switch at least every 5 minutes).

| Parameter | m-series (64 GiB) | r-series (128 GiB) | Apply method | Notes |
| --- | ---: | ---: | --- | --- |
| `sga_target` | 48 GiB (51539607552) | 96 GiB (103079215104) | pending-reboot | 75% of instance memory |
| `pga_aggregate_target` | 2 GiB (2147483648) | 2 GiB (2147483648) | pending-reboot | Fixed benchmark setting |
| `db_cache_size` | 32 GiB (34359738368) | 64 GiB (68719476736) | pending-reboot | Sized to cache the hot working set |
| `shared_pool_size` | 8 GiB (8589934592) | 16 GiB (17179869184) | pending-reboot | Minimum shared pool within the SGA |
| `log_buffer` | 128 MiB (134217728) | 128 MiB (134217728) | pending-reboot | Reduces log buffer waits |
| `db_writer_processes` | 4 | 4 | pending-reboot | 16 vCPUs / 4 |
| `undo_retention` | 2 | 2 | immediate | 2 seconds |
| `open_cursors` | 1000 | 1000 | immediate | Supports the benchmark connections |
| `processes` | 500 | 500 | pending-reboot | Up to 96 test VUs plus system processes |
| `sessions` | 750 | 750 | pending-reboot | 1.5 x `processes` |
| `commit_logging` | `BATCH` | `BATCH` | immediate | Batches redo writes for throughput testing |
| `commit_wait` | `NOWAIT` | `NOWAIT` | immediate | Commits do not wait for redo to reach disk |
| `resource_manager_plan` | `FORCE:` | `FORCE:` | immediate | Prevents maintenance windows from activating a Resource Manager plan; see [2.5](#25-automated-maintenance-windows) |

> **Durability disclosure:** `commit_logging=BATCH` with `commit_wait=NOWAIT` means commits do not wait for redo to reach disk. This favours throughput over durability and must be disclosed with any published result.

m-series parameter group:

```bash
aws rds modify-db-parameter-group \
    --db-parameter-group-name bench-oracle-m-series \
    --parameters \
        "ParameterName=sga_target,ParameterValue=51539607552,ApplyMethod=pending-reboot" \
        "ParameterName=pga_aggregate_target,ParameterValue=2147483648,ApplyMethod=pending-reboot" \
        "ParameterName=db_cache_size,ParameterValue=34359738368,ApplyMethod=pending-reboot" \
        "ParameterName=shared_pool_size,ParameterValue=8589934592,ApplyMethod=pending-reboot" \
        "ParameterName=log_buffer,ParameterValue=134217728,ApplyMethod=pending-reboot" \
        "ParameterName=db_writer_processes,ParameterValue=4,ApplyMethod=pending-reboot" \
        "ParameterName=undo_retention,ParameterValue=2,ApplyMethod=immediate" \
        "ParameterName=open_cursors,ParameterValue=1000,ApplyMethod=immediate" \
        "ParameterName=commit_logging,ParameterValue=BATCH,ApplyMethod=immediate" \
        "ParameterName=commit_wait,ParameterValue=NOWAIT,ApplyMethod=immediate" \
        "ParameterName=resource_manager_plan,ParameterValue=FORCE:,ApplyMethod=immediate" \
        "ParameterName=processes,ParameterValue=500,ApplyMethod=pending-reboot" \
        "ParameterName=sessions,ParameterValue=750,ApplyMethod=pending-reboot"
```

r-series parameter group:

```bash
aws rds modify-db-parameter-group \
    --db-parameter-group-name bench-oracle-r-series \
    --parameters \
        "ParameterName=sga_target,ParameterValue=103079215104,ApplyMethod=pending-reboot" \
        "ParameterName=pga_aggregate_target,ParameterValue=2147483648,ApplyMethod=pending-reboot" \
        "ParameterName=db_cache_size,ParameterValue=68719476736,ApplyMethod=pending-reboot" \
        "ParameterName=shared_pool_size,ParameterValue=17179869184,ApplyMethod=pending-reboot" \
        "ParameterName=log_buffer,ParameterValue=134217728,ApplyMethod=pending-reboot" \
        "ParameterName=db_writer_processes,ParameterValue=4,ApplyMethod=pending-reboot" \
        "ParameterName=undo_retention,ParameterValue=2,ApplyMethod=immediate" \
        "ParameterName=open_cursors,ParameterValue=1000,ApplyMethod=immediate" \
        "ParameterName=commit_logging,ParameterValue=BATCH,ApplyMethod=immediate" \
        "ParameterName=commit_wait,ParameterValue=NOWAIT,ApplyMethod=immediate" \
        "ParameterName=resource_manager_plan,ParameterValue=FORCE:,ApplyMethod=immediate" \
        "ParameterName=processes,ParameterValue=500,ApplyMethod=pending-reboot" \
        "ParameterName=sessions,ParameterValue=750,ApplyMethod=pending-reboot"
```

Parameter groups created without `FORCE:` must be modified once:

```bash
for pg in bench-oracle-m-series bench-oracle-r-series; do
  aws rds modify-db-parameter-group --db-parameter-group-name "$pg" \
    --parameters "ParameterName=resource_manager_plan,ParameterValue=FORCE:,ApplyMethod=immediate"
done
```

Reboot each target after its parameter group is created or modified, and verify that every `pending-reboot` setting is applied (the parameter apply status must be `in-sync`) before its run:

```bash
aws rds reboot-db-instance --db-instance-identifier rds-bench-m5
aws rds wait db-instance-available --db-instance-identifier rds-bench-m5
aws rds describe-db-instances --db-instance-identifier rds-bench-m5 \
    --query 'DBInstances[0].DBParameterGroups'
```

### 2.2 Storage and redo log layout

| Setting | Value |
| --- | --- |
| Allocated storage | 2,560 GiB `io2`, 40,000 IOPS, on every target |
| Online redo log groups | Exactly 3 |
| Size per redo group | 500 GiB |
| Managed with | `rdsadmin.rdsadmin_util.add_logfile`, `switch_logfile`, `checkpoint` and `drop_logfile` |
| Free storage required to resize | (missing groups x 500 GiB) + 100 GiB reserve, from a fresh CloudWatch `FreeStorageSpace` datapoint |
| Comparability | Not comparable with earlier runs that used four 4-GiB redo groups |

Perform the following steps once on every target before a campaign, one instance at a time. The examples use `rds-bench-m5`; substitute each DB instance identifier and endpoint in turn. The steps assume `RDS_PASSWORD` and `RDS_ENDPOINT` are set as in [1.3](#13-provisioning-commands) and [2.3](#23-tablespaces-and-benchmark-user).

**Step 1: Grow storage.** The redo resize does not increase allocated storage, so grow storage first where needed (RDS storage cannot be reduced later):

```bash
aws rds modify-db-instance --db-instance-identifier rds-bench-m5 \
  --allocated-storage 2560 --storage-type io2 --iops 40000 --apply-immediately
```

Wait until the instance reports `available` (not `modifying` or `storage-optimization`) and shows 2,560 GiB allocated:

```bash
aws rds describe-db-instances --db-instance-identifier rds-bench-m5 \
    --query 'DBInstances[0].[DBInstanceStatus,AllocatedStorage]' --output text
```

**Step 2: Inspect the current redo layout.** Connect as the RDS master user and run:

```sql
SELECT COUNT(CASE WHEN bytes = 536870912000 THEN 1 END)                  AS groups_500g,
       COUNT(CASE WHEN bytes = 4294967296 THEN 1 END)                    AS groups_4g,
       COUNT(CASE WHEN bytes NOT IN (536870912000, 4294967296) THEN 1 END) AS groups_other
FROM   v$log;
```

Continue only if all of the following hold; otherwise review `v$log` manually and make no changes:

| Check | Required result |
| --- | --- |
| `groups_500g` | 3 or fewer |
| `groups_other` | 0 (only 4-GiB and 500-GiB groups exist) |
| `groups_4g` when `groups_500g` is less than 3 | Exactly 4 (the RDS default layout) |
| `groups_4g` when `groups_500g` is 3 | 4 or fewer (leftover groups from an interrupted resize) |

If `groups_500g` is 3 and `groups_4g` is 0, the layout is already correct; skip to Step 6.

**Step 3: Confirm free storage.** The free space required is (missing 500-GiB groups x 500 GiB) + 100 GiB reserve, where missing groups = 3 - `groups_500g`. From the RDS default layout this is 1,600 GiB. Read the latest `FreeStorageSpace` minimum from the last 15 minutes; the datapoint must be no more than 10 minutes old:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/RDS \
    --metric-name FreeStorageSpace \
    --dimensions "Name=DBInstanceIdentifier,Value=rds-bench-m5" \
    --start-time "$(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 60 \
    --statistics Minimum \
    --query 'sort_by(Datapoints,&Timestamp)[-1].[Timestamp,Minimum]' \
    --output text
```

Divide the value (bytes) by 1,073,741,824 to get GiB. If there is no fresh datapoint or free space is below the requirement, increase storage and repeat from Step 1. Steps 1 to 3 change nothing on the database; stop here to preview only.

**Step 4: Confirm the target.** Before changing redo logs, confirm the instance identifier, AWS region and account are the intended ones:

```bash
aws sts get-caller-identity --query Account --output text
aws configure get region
```

**Step 5: Add the 500-GiB groups and retire the old groups.** The following block, run as the RDS master user, adds and verifies all three target groups before dropping old inactive groups; if adding a target group fails, old groups are left intact. It is safe to rerun: it adds only missing 500-GiB groups and drops only inactive old groups.

Save the following code block as `resize_redo_500g.sql`:

```sql
WHENEVER OSERROR EXIT FAILURE
WHENEVER SQLERROR EXIT SQL.SQLCODE
SET ECHO OFF FEEDBACK OFF VERIFY OFF SERVEROUTPUT ON SIZE UNLIMITED

DECLARE
    c_target_bytes CONSTANT NUMBER := 536870912000;  -- 500 GiB
    c_target_groups CONSTANT PLS_INTEGER := 3;
    v_target_groups PLS_INTEGER;
    v_total_groups PLS_INTEGER;
BEGIN
    SELECT COUNT(*) INTO v_target_groups FROM v$log WHERE bytes = c_target_bytes;
    IF v_target_groups > c_target_groups THEN
        RAISE_APPLICATION_ERROR(-20001, 'More than three 500-GiB groups already exist.');
    END IF;

    WHILE v_target_groups < c_target_groups LOOP
        rdsadmin.rdsadmin_util.add_logfile(p_size => '500G');
        SELECT COUNT(*) INTO v_total_groups FROM v$log WHERE bytes = c_target_bytes;
        IF v_total_groups <= v_target_groups THEN
            RAISE_APPLICATION_ERROR(-20002, 'RDS did not create a 500-GiB redo group. Existing groups were not dropped.');
        END IF;
        v_target_groups := v_total_groups;
        DBMS_OUTPUT.PUT_LINE('Verified 500-GiB groups: ' || v_target_groups);
    END LOOP;

    FOR i IN 1..12 LOOP
        BEGIN
            rdsadmin.rdsadmin_util.switch_logfile;
            rdsadmin.rdsadmin_util.checkpoint;
        EXCEPTION
            WHEN OTHERS THEN
                DBMS_OUTPUT.PUT_LINE('Switch/checkpoint attempt ' || i || ': ' || SQLERRM);
        END;
    END LOOP;

    FOR g IN (SELECT group# FROM v$log
              WHERE bytes <> c_target_bytes
              AND status IN ('INACTIVE', 'UNUSED')) LOOP
        rdsadmin.rdsadmin_util.drop_logfile(grp => g.group#);
        DBMS_OUTPUT.PUT_LINE('Dropped old redo group ' || g.group#);
    END LOOP;

    SELECT COUNT(*) INTO v_target_groups FROM v$log WHERE bytes = c_target_bytes;
    SELECT COUNT(*) INTO v_total_groups FROM v$log;
    IF v_target_groups <> c_target_groups OR v_total_groups <> c_target_groups THEN
        RAISE_APPLICATION_ERROR(-20003,
            'Final layout is not exactly three 500-GiB groups. Review V$LOG and rerun after resolving active groups.');
    END IF;
END;
/

SELECT group#, thread#, ROUND(bytes / POWER(1024, 3), 2) AS size_gib, members, status
FROM v$log
ORDER BY group#;
EXIT SUCCESS
```

Run it against the target:

```bash
sqlplus -S -L /nolog <<EOF
CONNECT admin/"${RDS_PASSWORD}"@${RDS_ENDPOINT}:1521/ORCL
@resize_redo_500g.sql
EOF
```

If it fails with ORA-20003, an old group was still active when the drop ran. Wait for it to become `INACTIVE` in `v$log` and rerun Step 5.

**Step 6: Verify.** Each target must show exactly three 500-GiB groups and no other groups:

```sql
SELECT group#, ROUND(bytes/1024/1024/1024) gib FROM v$log;
```

### 2.3 Tablespaces and benchmark user

`rds_prereqs.sql` prepares each target for the schema build. It is destructive: it drops and recreates the `tpcc` user and its tablespaces. It stops before any destructive step if the Oracle Partitioning option is not enabled or the redo layout is not exactly three 500-GiB groups. Before dropping the user, it kills `tpcc` sessions and re-enables table locks on existing hash-cluster tables (otherwise `DROP USER` fails with ORA-00069). `v$option` only shows that the option is installed; the operator must confirm the Partitioning licence.

| Setting | Value |
| --- | --- |
| Data tablespace | `TPCCTAB`, bigfile, 20 GiB initial, autoextend 10 GiB, unlimited max size, local extent management (autoallocate), automatic segment space management |
| Temporary tablespace | `TPCC_TEMP`, bigfile temporary, 20 GiB initial, autoextend 5 GiB, unlimited max size |
| Benchmark user | `tpcc`, default tablespace `TPCCTAB`, temporary tablespace `TPCC_TEMP`, unlimited quota on `TPCCTAB` |
| Required options | Enterprise Edition with a licensed Partitioning option |
| Expected architecture | Non-CDB |

Save the following code block as `rds_prereqs.sql`. The `tpcc` password is supplied with `DEFINE tpcc_password=...` before the script is called.

```sql
-- Destructive: drops and recreates the tpcc user, TPCCTAB and TPCC_TEMP.
SET SERVEROUTPUT ON SIZE UNLIMITED
SET ECHO ON
SET FEEDBACK ON
SET TIMING ON

-- Step 0: stop before any destructive step if Partitioning or the redo layout is wrong
PROMPT === Checking Partitioning option and redo layout ===
WHENEVER SQLERROR EXIT FAILURE
DECLARE
    v_value  VARCHAR2(64);
    v_groups NUMBER;
    v_large  NUMBER;
BEGIN
    SELECT value INTO v_value FROM v$option WHERE parameter = 'Partitioning';
    IF v_value <> 'TRUE' THEN
        RAISE_APPLICATION_ERROR(-20001, 'Partitioning option is not enabled; the hash-cluster schema build requires it.');
    END IF;
    DBMS_OUTPUT.PUT_LINE('Partitioning option is enabled.');

    SELECT COUNT(*), COUNT(CASE WHEN bytes >= 500 * POWER(1024, 3) THEN 1 END)
    INTO   v_groups, v_large
    FROM   v$log;
    IF v_groups <> 3 OR v_large <> 3 THEN
        RAISE_APPLICATION_ERROR(-20002, 'Redo layout is ' || v_groups || ' groups (' || v_large
            || ' >= 500 GiB); resize the redo logs for this instance first (section 2.2).');
    END IF;
    DBMS_OUTPUT.PUT_LINE('Redo layout is 3 x 500 GiB.');
END;
/

WHENEVER SQLERROR CONTINUE

-- Step 1: kill tpcc sessions and drop the user
PROMPT === Killing active TPCC sessions and dropping user ===
DECLARE
    v_attempts NUMBER := 0;
    v_max      NUMBER := 6;
BEGIN
    FOR s IN (SELECT sid, serial# FROM v$session WHERE username = 'TPCC') LOOP
        BEGIN
            rdsadmin.rdsadmin_util.kill(sid => s.sid, serial => s.serial#);
            DBMS_OUTPUT.PUT_LINE('Killed session ' || s.sid || ',' || s.serial#);
        EXCEPTION
            WHEN OTHERS THEN
                DBMS_OUTPUT.PUT_LINE('Could not kill session ' || s.sid || ': ' || SQLERRM);
        END;
    END LOOP;

    -- Hash-cluster builds disable table locks, which makes DROP USER fail with ORA-00069.
    FOR t IN (SELECT table_name FROM dba_tables WHERE owner = 'TPCC' AND table_lock = 'DISABLED') LOOP
        EXECUTE IMMEDIATE 'ALTER TABLE tpcc."' || t.table_name || '" ENABLE TABLE LOCK';
        DBMS_OUTPUT.PUT_LINE('Enabled table lock on TPCC.' || t.table_name);
    END LOOP;

    LOOP
        v_attempts := v_attempts + 1;
        BEGIN
            EXECUTE IMMEDIATE 'DROP USER tpcc CASCADE';
            DBMS_OUTPUT.PUT_LINE('User TPCC dropped successfully.');
            RETURN;
        EXCEPTION
            WHEN OTHERS THEN
                IF SQLCODE = -1918 THEN
                    DBMS_OUTPUT.PUT_LINE('User TPCC does not exist; nothing to drop.');
                    RETURN;
                ELSIF SQLCODE = -1940 AND v_attempts < v_max THEN
                    DBMS_OUTPUT.PUT_LINE('Attempt ' || v_attempts || ': sessions still dying, waiting 5s...');
                    DBMS_SESSION.SLEEP(5);
                ELSE
                    RAISE;
                END IF;
        END;
    END LOOP;
END;
/

-- Step 2: recreate the data tablespace
PROMPT === Dropping existing TPCCTAB tablespace (if exists) ===
BEGIN
    EXECUTE IMMEDIATE 'DROP TABLESPACE tpcctab INCLUDING CONTENTS AND DATAFILES';
    DBMS_OUTPUT.PUT_LINE('Tablespace TPCCTAB dropped successfully.');
EXCEPTION
    WHEN OTHERS THEN
        IF SQLCODE = -959 THEN
            DBMS_OUTPUT.PUT_LINE('Tablespace TPCCTAB does not exist; skipping drop.');
        ELSE
            RAISE;
        END IF;
END;
/

PROMPT === Creating TPCCTAB bigfile tablespace (20 GiB) ===
CREATE BIGFILE TABLESPACE tpcctab
    DATAFILE SIZE 20G
    AUTOEXTEND ON NEXT 10G MAXSIZE UNLIMITED
    EXTENT MANAGEMENT LOCAL AUTOALLOCATE
    SEGMENT SPACE MANAGEMENT AUTO;

-- Step 3: recreate the temporary tablespace
PROMPT === Dropping existing TPCC_TEMP tablespace (if exists) ===
BEGIN
    EXECUTE IMMEDIATE 'DROP TABLESPACE tpcc_temp INCLUDING CONTENTS AND DATAFILES';
    DBMS_OUTPUT.PUT_LINE('Tablespace TPCC_TEMP dropped successfully.');
EXCEPTION
    WHEN OTHERS THEN
        IF SQLCODE = -959 THEN
            DBMS_OUTPUT.PUT_LINE('Tablespace TPCC_TEMP does not exist; skipping drop.');
        ELSE
            RAISE;
        END IF;
END;
/

PROMPT === Creating TPCC_TEMP bigfile temporary tablespace (20 GiB) ===
CREATE BIGFILE TEMPORARY TABLESPACE tpcc_temp
    TEMPFILE SIZE 20G
    AUTOEXTEND ON NEXT 5G MAXSIZE UNLIMITED;

-- Step 4: create the benchmark user (RDS does not allow SYSDBA or direct SYS grants)
PROMPT === Creating TPCC benchmark user ===
CREATE USER tpcc
    IDENTIFIED BY "&tpcc_password"
    DEFAULT TABLESPACE tpcctab
    TEMPORARY TABLESPACE tpcc_temp
    QUOTA UNLIMITED ON tpcctab;

GRANT CREATE SESSION       TO tpcc;
GRANT CREATE TABLE         TO tpcc;
GRANT CREATE SEQUENCE      TO tpcc;
GRANT CREATE PROCEDURE     TO tpcc;
GRANT CREATE TRIGGER       TO tpcc;
GRANT CREATE VIEW          TO tpcc;
GRANT CREATE TYPE          TO tpcc;
GRANT CREATE CLUSTER       TO tpcc;
GRANT UNLIMITED TABLESPACE TO tpcc;
GRANT SELECT ANY TABLE     TO tpcc;
GRANT INSERT ANY TABLE     TO tpcc;
GRANT UPDATE ANY TABLE     TO tpcc;
GRANT DELETE ANY TABLE     TO tpcc;

BEGIN
    EXECUTE IMMEDIATE 'GRANT ANALYZE ANY TO tpcc';
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('GRANT ANALYZE ANY not available; skipping (non-critical).');
END;
/

BEGIN
    EXECUTE IMMEDIATE 'GRANT EXECUTE ON SYS.DBMS_LOCK TO tpcc';
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('GRANT EXECUTE ON DBMS_LOCK failed (non-critical): ' || SQLERRM);
END;
/

BEGIN
    EXECUTE IMMEDIATE 'GRANT EXECUTE ON SYS.DBMS_RANDOM TO tpcc';
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('GRANT EXECUTE ON DBMS_RANDOM failed: ' || SQLERRM);
END;
/

-- Step 5: show the redo layout (managed in section 2.2, never changed here)
PROMPT === Redo log configuration ===
SELECT group#, thread#, bytes/1024/1024 AS size_mb, members, status
FROM   v$log
ORDER BY group#;

-- Step 6: verify
PROMPT === Verification ===
SELECT tablespace_name, bigfile, status, contents
FROM   dba_tablespaces
WHERE  tablespace_name IN ('TPCCTAB', 'TPCC_TEMP')
ORDER BY tablespace_name;

SELECT username, default_tablespace, temporary_tablespace, account_status
FROM   dba_users
WHERE  username = 'TPCC';

PROMPT === RDS Prerequisites Complete ===
SET ECHO OFF
EXIT;
```

Run it as the RDS master user. Credentials are passed on standard input so they do not appear in the process list:

```bash
export RDS_ENDPOINT=<insert here: RDS endpoint>
read -rsp 'tpcc password: ' TPCC_PASSWORD; echo; export TPCC_PASSWORD

sqlplus -S -L /nolog <<EOF
CONNECT admin/"${RDS_PASSWORD}"@${RDS_ENDPOINT}:1521/ORCL
DEFINE tpcc_password=${TPCC_PASSWORD}
@rds_prereqs.sql
EOF
```

### 2.4 Shared-pool hot objects

Before each benchmark, mark the TPCC procedures (`NEWORD`, `PAYMENT`, `DELIVERY`, `OSTAT`, `SLEV`) and `DBMS_RANDOM`, `DBMS_OUTPUT` and `DBMS_WRR_STATE` hot in the shared pool. The setting does not persist, so re-apply it after every instance start.

Save the following code block as `markhot.sql`:

```sql
exec sys.dbms_shared_pool.markhot(schema=>'SYS',objname=>'DBMS_RANDOM',NAMESPACE=>1);
exec sys.dbms_shared_pool.markhot(schema=>'SYS',objname=>'DBMS_RANDOM',NAMESPACE=>2);
exec sys.dbms_shared_pool.markhot(schema=>'SYS',objname=>'DBMS_OUTPUT',NAMESPACE=>1);
exec sys.dbms_shared_pool.markhot(schema=>'SYS',objname=>'DBMS_OUTPUT',NAMESPACE=>2);
exec sys.dbms_shared_pool.markhot(schema=>'SYS',objname=>'DBMS_WRR_STATE',NAMESPACE=>1, global=>true);
exec sys.dbms_shared_pool.markhot(schema=>'SYS',objname=>'DBMS_WRR_STATE',NAMESPACE=>2, global=>true);
exec sys.dbms_shared_pool.markhot(schema=>'TPCC',objname=>'NEWORD',NAMESPACE=>1);
exec sys.dbms_shared_pool.markhot(schema=>'TPCC',objname=>'PAYMENT',NAMESPACE=>1);
exec sys.dbms_shared_pool.markhot(schema=>'TPCC',objname=>'DELIVERY',NAMESPACE=>1);
exec sys.dbms_shared_pool.markhot(schema=>'TPCC',objname=>'OSTAT',NAMESPACE=>1);
exec sys.dbms_shared_pool.markhot(schema=>'TPCC',objname=>'SLEV',NAMESPACE=>1);
exit;
```

It is applied as the RDS master user before every benchmark in [Section 4](#4-execution-and-fairness-controls), Step 4.

### 2.5 Automated maintenance windows

Oracle's default automated maintenance windows run on weekdays from 22:00 to 02:00 and on weekends from 06:00 to 02:00 the next day, in database time (UTC on RDS by default). While a window is open, the scheduler normally activates `DEFAULT_MAINTENANCE_PLAN`, Resource Manager throttles foreground CPU (`resmgr:cpu quantum` waits), and maintenance tasks compete for CPU. Two controls prevent this:

| Control | Setting |
| --- | --- |
| Parameter group | `resource_manager_plan=FORCE:` (applied immediately) prevents any Resource Manager plan from activating on Enterprise Edition |
| Before every benchmark | `disable_maintenance_windows.sql` closes any open window, removes the resource plan from every window, and disables the enabled automated maintenance tasks (statistics, space advisor, SQL tuning advisor) |
| Failure behavior | Closing windows and disabling tasks are best-effort and log a `WARNING` if RDS does not permit them. The script fails with ORA-20010, and the target is not benchmarked, if a Resource Manager plan is still active |

These changes persist in each database. They are benchmark settings, not production recommendations. Review each maintenance log for warnings, and still check every reported AWR for `resmgr:cpu quantum` waits.

Save the following code block as `disable_maintenance_windows.sql`:

```sql
-- Idempotent; run as the RDS master user before every benchmark.
SET SERVEROUTPUT ON SIZE UNLIMITED
SET FEEDBACK OFF

BEGIN
    FOR w IN (SELECT window_name, enabled, active, resource_plan
                FROM dba_scheduler_windows) LOOP
        IF w.active = 'TRUE' THEN
            BEGIN
                DBMS_SCHEDULER.CLOSE_WINDOW('"SYS"."' || w.window_name || '"');
                DBMS_OUTPUT.PUT_LINE('Closed open window ' || w.window_name);
            EXCEPTION WHEN OTHERS THEN
                DBMS_OUTPUT.PUT_LINE('WARNING: could not close window ' || w.window_name || ': ' || SQLERRM);
            END;
        END IF;
        IF w.resource_plan IS NOT NULL THEN
            DBMS_SCHEDULER.DISABLE(name => '"SYS"."' || w.window_name || '"', force => TRUE);
            DBMS_SCHEDULER.SET_ATTRIBUTE(name => '"SYS"."' || w.window_name || '"',
                                         attribute => 'RESOURCE_PLAN', value => '');
            IF w.enabled = 'TRUE' THEN
                DBMS_SCHEDULER.ENABLE(name => '"SYS"."' || w.window_name || '"');
            END IF;
            DBMS_OUTPUT.PUT_LINE('Removed resource plan ' || w.resource_plan || ' from ' || w.window_name);
        END IF;
    END LOOP;
END;
/

DECLARE
    TYPE t_names IS TABLE OF VARCHAR2(128);
    l_clients t_names;
BEGIN
    EXECUTE IMMEDIATE q'[SELECT client_name FROM dba_autotask_client WHERE status = 'ENABLED']'
        BULK COLLECT INTO l_clients;
    FOR i IN 1 .. l_clients.COUNT LOOP
        BEGIN
            EXECUTE IMMEDIATE
                'BEGIN DBMS_AUTO_TASK_ADMIN.DISABLE(client_name => :c, operation => NULL, window_name => NULL); END;'
                USING l_clients(i);
            DBMS_OUTPUT.PUT_LINE('Disabled autotask client: ' || l_clients(i));
        EXCEPTION WHEN OTHERS THEN
            DBMS_OUTPUT.PUT_LINE('WARNING: could not disable autotask client ' || l_clients(i) || ': ' || SQLERRM);
        END;
    END LOOP;
EXCEPTION WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('WARNING: could not review autotask clients: ' || SQLERRM);
END;
/

DECLARE
    l_plan VARCHAR2(4000);
BEGIN
    FOR attempt IN 1 .. 7 LOOP
        SELECT REGEXP_REPLACE(value, '^(FORCE:|SCHEDULER\[[^]]*\]:)')
          INTO l_plan
          FROM v$parameter
         WHERE name = 'resource_manager_plan';
        EXIT WHEN l_plan IS NULL;
        IF attempt < 7 THEN
            DBMS_SESSION.SLEEP(5);
        END IF;
    END LOOP;
    IF l_plan IS NOT NULL THEN
        RAISE_APPLICATION_ERROR(-20010, 'Resource Manager plan ' || l_plan
            || ' is active. Set resource_manager_plan=FORCE: in the DB parameter group'
            || ' or wait for the maintenance window to close.');
    END IF;
    DBMS_OUTPUT.PUT_LINE('No Resource Manager plan is active.');
END;
/

SELECT window_name, enabled, active, NVL(resource_plan, '(none)') AS resource_plan
  FROM dba_scheduler_windows
 ORDER BY window_name;
```

It is applied as the RDS master user before every benchmark in [Section 4](#4-execution-and-fairness-controls), Step 3.

## 3. HammerDB TPROC-C Workload Configuration

### 3.1 Schema build

| Setting | Value |
| --- | --- |
| HammerDB version | 4.12 |
| Benchmark | TPROC-C (TPC-C derived) |
| Database backend | `ora` (Oracle) |
| Warehouses | 400 on every target |
| Build virtual users | 16 |
| Schema owner | `tpcc` |
| Default / order-line tablespace | `tpcctab` |
| Temporary tablespace | `tpcc_temp` |
| Hash clusters | `true` (WAREHOUSE, DISTRICT, ITEM, CUSTOMER and STOCK) |
| Partitioning | `true` (HISTORY, ORDERS and ORDER_LINE hash-partitioned into 4) |
| Prerequisite | Oracle EE with a licensed Partitioning option |

Results are not comparable to campaigns built with the earlier heap-table schema. The same 400-warehouse schema is used for all six targets.

Save the following code block as `build.tcl` in the benchmark working directory ([3.6](#36-aws-ec2-load-generator-vm)). It is run in [Section 4](#4-execution-and-fairness-controls), Step 2.

```tcl
dbset db ora
dbset bm TPC-C
source [file join [file dirname [file normalize [info script]]] connection.tcl]

diset tpcc tpcc_user        {tpcc}
diset tpcc tpcc_pass        $::env(TPCC_PASSWORD)
diset tpcc count_ware       400
diset tpcc num_vu           16
diset tpcc tpcc_def_tab     {tpcctab}
diset tpcc tpcc_def_temp    {tpcc_temp}
diset tpcc tpcc_ol_tab      {tpcctab}
diset tpcc partition        true
diset tpcc hash_clusters    true

buildschema
waittocomplete
exit
```

Verify the build as the `tpcc` user:

```sql
SELECT COUNT(*) FROM warehouse;  -- expect 400
```

### 3.2 Connection settings

| Setting | Value |
| --- | --- |
| System user | `admin` (RDS master user) |
| Connect string | Easy Connect, `<RDS endpoint>:1521/ORCL` |
| Benchmark user | `tpcc` |
| Passwords | Read from the `RDS_PASSWORD` and `TPCC_PASSWORD` environment variables |

Save this code block as `connection.tcl` in the benchmark working directory. Both `build.tcl` and `run_benchmark.tcl` source it.

```tcl
diset connection system_user      {admin}
diset connection system_password  $::env(RDS_PASSWORD)
diset connection instance         "$::env(RDS_ENDPOINT):1521/ORCL"
```

### 3.3 Timed-run settings (per sample)

| Setting | Value |
| --- | --- |
| Driver | `timed` (`ora_driver`) |
| Ramp-up | 8 minutes, excluded from throughput measurement |
| Measured duration | 5 minutes |
| Keying and think time | Effectively zero; the timed driver runs transactions back-to-back |
| All-warehouse | `false`; VUs retain home warehouses |
| Checkpoint | `false` |
| Time profile | `true` (`ora_timeprofile`) |
| Virtual-user options | `logtotemp 1`, `unique 1`, `showoutput 1` |
| Result line | `System achieved <NOPM> NOPM from <TPM> Oracle TPM` |

With `allwarehouse=false`, VUs retain home warehouses rather than intentionally cycling over the entire data area. This avoids artificial home-warehouse contention and reduces storage-I/O emphasis, supporting the CPU-generation comparison objective.

These settings are applied by `run_benchmark.tcl` in [3.4](#34-vu-ladder-screening-and-confirmation).

### 3.4 VU ladder, screening and confirmation

| Setting | Value |
| --- | --- |
| Test VU levels | 1, 2, 4, 8, 16, 24, 32, 40, 48, 64, 80, 96 |
| Screening runs | 1 per VU level; 12 total |
| Confirmation runs | 3 at the VU level with the highest screening NOPM |
| Cooldown | 3 minutes between consecutive samples, including before the first confirmation sample |
| Reported result | Median NOPM and median TPM of the confirmation samples |
| Failed samples | 0 NOPM samples are excluded from the median and flagged in the log |
| Even number of valid samples | Median is the rounded mean of the middle two |

The 3-minute cooldown before the first confirmation sample is required: without it, HammerDB virtual users from the last screening sample can still exist when the winning VU is the last ladder step (96), and confirmation sample 1 fails with 0 NOPM.

Save the following code block as `run_benchmark.tcl` in the benchmark working directory. It applies the settings in [3.3](#33-timed-run-settings-per-sample), runs the screening ladder and the three confirmation samples, and writes the raw and reported results. With `FIXED_VU` set, it skips screening and runs `SAMPLE_COUNT` (default 3) confirmation samples at that VU ([3.5](#35-same-vu-peer-comparison)). With `COLLECT_AWR=true`, it generates one AWR report per sample ([5.3](#53-oracle-awr-optional)). It is run in [Section 4](#4-execution-and-fairness-controls), Step 5.

```tcl
foreach var {RDS_ENDPOINT RDS_PASSWORD TPCC_PASSWORD INSTANCE_FAMILY} {
    if {![info exists ::env($var)]} {
        puts "ERROR: environment variable $var is not set."
        exit 1
    }
}

set instance_family $::env(INSTANCE_FAMILY)
set script_dir      [file dirname [file normalize [info script]]]
set results_dir     [file join $script_dir results]
set logs_dir        [file join $script_dir logs]
set collect_awr     [expr {[info exists ::env(COLLECT_AWR)] && $::env(COLLECT_AWR) eq "true"}]
set fixed_vu        [expr {[info exists ::env(FIXED_VU)] ? $::env(FIXED_VU) : ""}]
set samples_per_vu  [expr {[info exists ::env(SAMPLE_COUNT)] ? $::env(SAMPLE_COUNT) : 3}]
set vu_counts       {1 2 4 8 16 24 32 40 48 64 80 96}
set cooldown_ms     180000

file mkdir $results_dir $logs_dir
set session_ts       [clock format [clock seconds] -format {%Y%m%d_%H%M%S}]
set results_file     [file join $results_dir results_${instance_family}_${session_ts}.csv]
set raw_results_file [file join $results_dir raw_results_${instance_family}_${session_ts}.csv]

proc now {} {
    return [clock format [clock seconds] -format {%Y-%m-%d %H:%M:%S}]
}

proc write_line {file line mode} {
    set fd [open $file $mode]
    puts $fd $line
    close $fd
}

write_line $results_file "instance_family,vu_count,nopm,tpm,run_timestamp" w
write_line $raw_results_file "instance_family,vu_count,phase,sample_number,nopm,tpm,run_timestamp" w

dbset db ora
dbset bm TPC-C
source [file join $script_dir connection.tcl]

diset tpcc tpcc_user        {tpcc}
diset tpcc tpcc_pass        $::env(TPCC_PASSWORD)
diset tpcc ora_driver       {timed}
diset tpcc rampup           8
diset tpcc duration         5
diset tpcc ora_timeprofile  true
diset tpcc allwarehouse     false
diset tpcc checkpoint       false

proc read_temp_logs {} {
    set content ""
    foreach f [glob -nocomplain /tmp/hammerdb*] {
        catch {
            set fd [open $f r]
            append content [read $fd]
            close $fd
        }
    }
    return $content
}

# A sample without a "System achieved" line counts as failed (0 NOPM).
proc get_results {} {
    set nopm 0
    set tpm 0
    foreach line [split [read_temp_logs] "\n"] {
        if {[regexp {System achieved ([\d,]+) NOPM from ([\d,]+)} $line -> n t]} {
            set n [string map {, ""} $n]
            set t [string map {, ""} $t]
            if {$n > $nopm} {
                set nopm $n
                set tpm $t
            }
        }
    }
    return [list $nopm $tpm]
}

# Failed samples report 0 and are excluded.
proc median {values} {
    set valid_values {}
    foreach value $values {
        if {$value > 0} {
            lappend valid_values $value
        }
    }
    set count [llength $valid_values]
    if {$count == 0} {
        return 0
    }
    set sorted_values [lsort -integer $valid_values]
    set middle [expr {$count / 2}]
    if {$count % 2} {
        return [lindex $sorted_values $middle]
    }
    return [expr {round(([lindex $sorted_values [expr {$middle - 1}]] + [lindex $sorted_values $middle]) / 2.0)}]
}

# The timed driver snapshots the measured interval and logs "view report from SNAPID <b> to <e>".
proc collect_sample_awr {vu phase sample_number} {
    global instance_family results_dir logs_dir script_dir session_ts
    if {![regexp {view report from SNAPID\s+(\d+)\s+to\s+(\d+)} [read_temp_logs] -> begin_snap end_snap]} {
        puts "WARNING: no AWR snapshot IDs for $phase sample $sample_number at $vu VUs; no AWR report."
        return
    }
    set report_ts   "${session_ts}_vu${vu}_[string tolower $phase]_${sample_number}"
    set report_name "awr_${instance_family}_${report_ts}.html"
    set report_log  [file join $logs_dir "awr_${instance_family}_${report_ts}.log"]
    # Credentials go through stdin so they do not appear in the process list.
    set sqlplus_input "CONNECT admin/\"$::env(RDS_PASSWORD)\"@$::env(RDS_ENDPOINT):1521/ORCL\n@[file join $script_dir collect_awr.sql] $instance_family $report_ts $begin_snap $end_snap\n"
    if {[catch {exec timeout 180 sqlplus -S -L /nolog << $sqlplus_input > $report_log 2>@1} err]} {
        puts "WARNING: AWR collection failed for $phase sample $sample_number at $vu VUs: $err"
        return
    }
    if {[file exists $report_name] && [file size $report_name] > 0} {
        file rename -force $report_name [file join $results_dir $report_name]
    } else {
        puts "WARNING: AWR report was not created for $phase sample $sample_number at $vu VUs; see $report_log"
    }
}

proc run_sample {vu phase sample_number} {
    global instance_family raw_results_file collect_awr
    foreach f [glob -nocomplain /tmp/hammerdb*] {
        catch {file delete $f}
    }
    puts "[now] $phase sample $sample_number: $vu VUs (8-minute ramp-up, 5-minute measurement)"

    loadscript
    vuset vu $vu
    vuset logtotemp 1
    vuset unique 1
    vuset showoutput 1
    vucreate
    vurun
    waittocomplete

    if {$collect_awr} {
        collect_sample_awr $vu $phase $sample_number
    }
    lassign [get_results] nopm tpm
    write_line $raw_results_file "$instance_family,$vu,$phase,$sample_number,$nopm,$tpm,[now]" a
    puts "[now] $phase sample $sample_number at $vu VUs: NOPM $nopm | TPM $tpm"
    vudestroy
    return [list $nopm $tpm]
}

if {$fixed_vu eq ""} {
    # Phase 1: one screening sample per VU level
    set selected_vu [lindex $vu_counts 0]
    set best_nopm -1
    foreach vu $vu_counts {
        set nopm [lindex [run_sample $vu SCREENING 1] 0]
        if {$nopm > $best_nopm} {
            set best_nopm $nopm
            set selected_vu $vu
        }
        if {$vu != [lindex $vu_counts end]} {
            after $cooldown_ms
        }
    }
    puts "[now] Screening complete: best VU is $selected_vu with $best_nopm NOPM"
    # Without this pause, screening VUs can still exist and confirmation sample 1 fails.
    after $cooldown_ms
} else {
    set selected_vu $fixed_vu
}

# Phase 2: confirmation samples at the selected (or fixed) VU
set nopm_samples {}
set tpm_samples {}
for {set n 1} {$n <= $samples_per_vu} {incr n} {
    lassign [run_sample $selected_vu CONFIRMATION $n] nopm tpm
    lappend nopm_samples $nopm
    lappend tpm_samples $tpm
    if {$n < $samples_per_vu} {
        after $cooldown_ms
    }
}

set median_nopm [median $nopm_samples]
set median_tpm  [median $tpm_samples]
write_line $results_file "$instance_family,$selected_vu,$median_nopm,$median_tpm,[now]" a
set failed_samples [llength [lsearch -all -exact $nopm_samples 0]]
if {$failed_samples > 0} {
    puts "WARNING: $failed_samples confirmation sample(s) returned 0 NOPM and were excluded from the median."
}
puts "[now] Confirmation at $selected_vu VUs: NOPM samples $nopm_samples, median $median_nopm | TPM median $median_tpm"
puts "Results: $results_file"
exit
```

### 3.5 Same-VU peer comparison

Screening can select different VU counts for targets in the same series. To compare a series at one VU count, rerun the other targets in the series at the VU selected by one target (for example, the newest generation), one instance at a time, using confirmation samples only.

| Behavior | Value |
| --- | --- |
| Target state | Must be `available` |
| Schema rebuild | No |
| Pre-benchmark controls | `disable_maintenance_windows.sql` and `markhot.sql` |
| Workload | Same timed-run settings as [3.3](#33-timed-run-settings-per-sample); screening ladder skipped |
| Samples | `SAMPLE_COUNT` confirmation samples (default 3) at `FIXED_VU`, 3-minute cooldown between samples |
| Metrics | CloudWatch metrics for the rerun's own benchmark window |
| AWR | With `COLLECT_AWR=true`, one report per sample |
| Summary update | Back up `results/benchmark_summary.csv`, then replace that family's row |

For each target to rerun, follow [Section 4](#4-execution-and-fairness-controls) Steps 1, 3 and 4 (no rebuild), then run the fixed-VU samples instead of Step 5:

```bash
export FIXED_VU=64          # VU count to align the series on
export SAMPLE_COUNT=3
export BENCH_START=$(date -u +%Y-%m-%dT%H:%M:%SZ)
(cd "$HAMMERDB_HOME" && ./hammerdbcli auto "$BENCH_DIR/run_benchmark.tcl") \
    > "logs/benchmark_${INSTANCE_FAMILY}_fixedvu${FIXED_VU}_${TS}.log" 2>&1
export BENCH_END=$(date -u +%Y-%m-%dT%H:%M:%SZ)
unset FIXED_VU SAMPLE_COUNT
```

Then follow Steps 6 and 7, and replace that family's row in the summary with the new result:

```bash
NEW_RESULT=$(ls -t results/results_${INSTANCE_FAMILY}_*.csv | head -1)
cp results/benchmark_summary.csv "results/benchmark_summary.csv.bak_${TS}"
awk -F, -v fam="$INSTANCE_FAMILY" 'NR==1 || $1 != fam' \
    "results/benchmark_summary.csv.bak_${TS}" > results/benchmark_summary.csv
tail -n +2 "$NEW_RESULT" >> results/benchmark_summary.csv
```

Do not repeat the campaign merge step after a rerun; it would include both the full-ladder and the rerun result for that family. Any publication must state which rows come from same-VU reruns, their dates, and whether the schema was rebuilt.

### 3.6 AWS EC2 Load Generator VM

| Setting | Value |
| --- | --- |
| Instance type | `c7i.4xlarge` |
| Operating system | Amazon Linux 2023 (latest `al2023-ami-2023*-x86_64` AMI) |
| Root volume | 100 GiB `gp3` |
| Placement | Same VPC and primary subnet as the RDS target under test |
| HammerDB | 4.12, installed under `/opt/hammerdb/HammerDB-4.12` |
| Oracle Instant Client | 21.15 (Basic, SQL*Plus, Tools), `ORACLE_HOME=/usr/lib/oracle/21/client64` |
| Other software | AWS CLI v2, Python 3, matplotlib, pandas, boto3 |
| Oracle Net | Easy Connect strings, `SQLNET.EXPIRE_TIME=10`, OOB breaks disabled, 1 MiB send/receive buffers |
| Role | Runs HammerDB CLI, SQL*Plus and CloudWatch collection |

Install Oracle Instant Client 21.15 (run as root):

```bash
cat > /etc/yum.repos.d/oracle-instantclient.repo <<'REPO'
[oracle-instantclient]
name=Oracle Instant Client
baseurl=https://yum.oracle.com/repo/OracleLinux/OL8/oracle/instantclient21/x86_64/
gpgcheck=1
gpgkey=https://yum.oracle.com/RPM-GPG-KEY-oracle-ol8
enabled=1
REPO

dnf install -y \
    oracle-instantclient-basic-21.15.0.0.0-1.el8.x86_64 \
    oracle-instantclient-sqlplus-21.15.0.0.0-1.el8.x86_64 \
    oracle-instantclient-tools-21.15.0.0.0-1.el8.x86_64
```

Save the following code block as `/usr/lib/oracle/21/client64/network/admin/sqlnet.ora`:

```text
# RDS Oracle does not support out-of-band breaks
DISABLE_OOB=ON
SQLNET.EXPIRE_TIME=10
SQLNET.SEND_BUF_SIZE=1048576
SQLNET.RECV_BUF_SIZE=1048576
```

Save the following code block as `/etc/profile.d/oracle_hammerdb.sh`, then `source` it:

```bash
export ORACLE_HOME=/usr/lib/oracle/21/client64
export LD_LIBRARY_PATH=${ORACLE_HOME}/lib:${LD_LIBRARY_PATH:-}
export TNS_ADMIN=${ORACLE_HOME}/network/admin
export PATH=${ORACLE_HOME}/bin:${PATH}

export HAMMERDB_HOME=/opt/hammerdb/HammerDB-4.12
export PATH=${HAMMERDB_HOME}:${PATH}
```

Install HammerDB 4.12, AWS CLI v2 and the Python packages:

```bash
mkdir -p /opt/hammerdb && cd /opt/hammerdb
curl -fsSL -o HammerDB-4.12-Linux.tar.gz \
    https://github.com/TPC-Council/HammerDB/releases/download/v4.12/HammerDB-4.12-Linux.tar.gz
tar xzf HammerDB-4.12-Linux.tar.gz

cd /tmp
curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip -qo awscliv2.zip
./aws/install --update

dnf install -y python3 python3-pip
pip3 install matplotlib pandas boto3
```

Create the benchmark working directory as the user that runs the benchmark, and save the files from this guide in it:

```bash
mkdir -p ~/oracle-bench/{results,logs,metrics}
```

| File | Section |
| --- | --- |
| `resize_redo_500g.sql` | [2.2](#22-storage-and-redo-log-layout) |
| `rds_prereqs.sql` | [2.3](#23-tablespaces-and-benchmark-user) |
| `markhot.sql` | [2.4](#24-shared-pool-hot-objects) |
| `disable_maintenance_windows.sql` | [2.5](#25-automated-maintenance-windows) |
| `build.tcl` | [3.1](#31-schema-build) |
| `connection.tcl` | [3.2](#32-connection-settings) |
| `run_benchmark.tcl` | [3.4](#34-vu-ladder-screening-and-confirmation) |
| `collect_awr.sql` | [5.3](#53-oracle-awr-optional) |

## 4. Execution and Fairness Controls

Targets are processed sequentially; never run benchmark targets in parallel. Keep only the target under test running, and run the steps below on the load generator in the foreground (for example inside `tmux`), because each benchmark takes about 4 hours.

Once per campaign:

```bash
tmux new -s bench
source /etc/profile.d/oracle_hammerdb.sh
export BENCH_DIR=~/oracle-bench
cd "$BENCH_DIR"
export AWS_DEFAULT_REGION=us-east-1

# Set passwords without echoing them or saving them in shell history
read -rsp 'RDS admin password: ' RDS_PASSWORD; echo; export RDS_PASSWORD
read -rsp 'tpcc password: ' TPCC_PASSWORD; echo; export TPCC_PASSWORD

# true only with Oracle EE Diagnostics Pack entitlement
export COLLECT_AWR=false

# Move results from any earlier campaign out of results/ (the merge step includes every results_*.csv)
mkdir -p results/archive && mv results/results_*.csv results/raw_results_*.csv results/archive/ 2>/dev/null
```

Then, for each target in [1.1](#11-systems-under-test), in order:

**Step 1: Start and verify the target.** Set the target variables, start the instance, and wait until it is `available`:

```bash
export INSTANCE_FAMILY=db.m5.4xlarge
export DB_ID=rds-bench-m5
export TS=$(date +%Y%m%d_%H%M%S)

aws rds start-db-instance --db-instance-identifier "$DB_ID"   # skip if it is already running
aws rds wait db-instance-available --db-instance-identifier "$DB_ID"
export RDS_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier "$DB_ID" \
    --query 'DBInstances[0].Endpoint.Address' --output text)
aws rds describe-db-instances --db-instance-identifier "$DB_ID" \
    --query 'DBInstances[0].[DBInstanceStatus,StorageType,PendingModifiedValues]'
```

Continue only when the status is `available`, the storage type is `io2`, and there are no pending modifications.

**Step 2 (optional, destructive): Rebuild the schema.** Recreate the prerequisites ([2.3](#23-tablespaces-and-benchmark-user)) and the 400-warehouse schema ([3.1](#31-schema-build)) immediately before benchmarking. This destroys existing `tpcc` data:

```bash
sqlplus -S -L /nolog > "logs/prereqs_${INSTANCE_FAMILY}_${TS}.log" 2>&1 <<EOF || echo "ERROR: rds_prereqs.sql failed; do not continue"
CONNECT admin/"${RDS_PASSWORD}"@${RDS_ENDPOINT}:1521/ORCL
DEFINE tpcc_password=${TPCC_PASSWORD}
@${BENCH_DIR}/rds_prereqs.sql
EOF

(cd "$HAMMERDB_HOME" && ./hammerdbcli auto "$BENCH_DIR/build.tcl") \
    > "logs/build_${INSTANCE_FAMILY}_${TS}.log" 2>&1
```

**Step 3: Apply the maintenance-window controls** ([2.5](#25-automated-maintenance-windows)):

```bash
MAINT_LOG="logs/maintenance_${INSTANCE_FAMILY}_${TS}.log"
if sqlplus -S -L /nolog > "$MAINT_LOG" 2>&1 <<EOF && ! grep -q 'SP2-' "$MAINT_LOG"; then echo "Maintenance controls applied"; else echo "ERROR: Resource Manager plan active or controls failed; do not benchmark this target"; fi
WHENEVER SQLERROR EXIT FAILURE
CONNECT admin/"${RDS_PASSWORD}"@${RDS_ENDPOINT}:1521/ORCL
@${BENCH_DIR}/disable_maintenance_windows.sql
EOF
grep 'WARNING' "$MAINT_LOG"
```

`WARNING` lines mean RDS did not permit one of the optional controls; the run can proceed because no Resource Manager plan is active.

**Step 4: Mark hot objects** ([2.4](#24-shared-pool-hot-objects)):

```bash
MARKHOT_LOG="logs/markhot_${INSTANCE_FAMILY}_${TS}.log"
if sqlplus -S -L /nolog > "$MARKHOT_LOG" 2>&1 <<EOF && ! grep -qE 'ORA-|SP2-' "$MARKHOT_LOG"; then echo "markhot.sql applied"; else echo "ERROR: markhot.sql failed; do not benchmark this target"; fi
WHENEVER SQLERROR EXIT FAILURE
CONNECT admin/"${RDS_PASSWORD}"@${RDS_ENDPOINT}:1521/ORCL
@${BENCH_DIR}/markhot.sql
EOF
```

**Step 5: Run the benchmark** ([3.4](#34-vu-ladder-screening-and-confirmation)):

```bash
export BENCH_START=$(date -u +%Y-%m-%dT%H:%M:%SZ)
(cd "$HAMMERDB_HOME" && ./hammerdbcli auto "$BENCH_DIR/run_benchmark.tcl") \
    > "logs/benchmark_${INSTANCE_FAMILY}_${TS}.log" 2>&1
export BENCH_END=$(date -u +%Y-%m-%dT%H:%M:%SZ)
```

**Step 6: Collect CloudWatch metrics** for the benchmark window ([5.2](#52-amazon-cloudwatch-and-performance-insights)):

```bash
CW_CSV="metrics/cloudwatch_${INSTANCE_FAMILY}_${TS}.csv"
echo "metric_name,timestamp,average,maximum,unit" > "$CW_CSV"
for metric in CPUUtilization DatabaseConnections ReadIOPS WriteIOPS ReadThroughput \
              WriteThroughput ReadLatency WriteLatency FreeableMemory DBLoad; do
    aws cloudwatch get-metric-statistics \
        --namespace AWS/RDS \
        --metric-name "$metric" \
        --dimensions "Name=DBInstanceIdentifier,Value=${DB_ID}" \
        --start-time "$BENCH_START" \
        --end-time "$BENCH_END" \
        --period 60 \
        --statistics Average Maximum \
        --output json |
    python3 -c '
import json, sys
metric = sys.argv[1]
for dp in sorted(json.load(sys.stdin).get("Datapoints", []), key=lambda d: d["Timestamp"]):
    ts, avg, mx, unit = dp["Timestamp"], dp.get("Average", 0), dp.get("Maximum", 0), dp.get("Unit", "None")
    print(f"{metric},{ts},{avg},{mx},{unit}")
' "$metric" >> "$CW_CSV" || echo "WARNING: failed to collect $metric"
done
[ "$(wc -l < "$CW_CSV")" -gt 1 ] || echo "WARNING: no CloudWatch datapoints returned"
```

**Step 7: Stop the target.** Stop the completed instance, wait 2 minutes, then repeat from Step 1 for the next target:

```bash
aws rds stop-db-instance --db-instance-identifier "$DB_ID"
```

After all targets, merge the per-target median files into `results/benchmark_summary.csv`:

```bash
{
    echo "instance_family,vu_count,nopm,tpm,run_timestamp"
    for f in results/results_*.csv; do tail -n +2 "$f"; done
} > results/benchmark_summary.csv
column -s, -t results/benchmark_summary.csv
```

The measured workload time is $15 \times 5 = 75$ minutes per instance. Adding 15 eight-minute ramp-ups and 14 three-minute cooldowns gives about 3 hours 57 minutes per instance, excluding provisioning, schema-build and AWR-report time.

## 5. Metrics and Artifacts

### 5.1 Benchmark output

| Artifact | Location |
| --- | --- |
| Raw samples (all 15 per target): instance family, VU count, phase, sample number, NOPM, TPM, timestamp | `results/raw_results_<family>_<timestamp>.csv` |
| Reported result: instance family, selected VU count, confirmation median NOPM, confirmation median TPM, timestamp | `results/results_<family>_<timestamp>.csv` |
| Merged reported results | `results/benchmark_summary.csv` |
| HammerDB output per instance | `logs/benchmark_<family>_<timestamp>.log` |
| Same-VU rerun HammerDB output | `logs/benchmark_<family>_fixedvu<VU>_<timestamp>.log` |
| `markhot.sql` output | `logs/markhot_<family>_<timestamp>.log` |
| Maintenance-window controls output | `logs/maintenance_<family>_<timestamp>.log` |
| CloudWatch metrics | `metrics/cloudwatch_<family>_<timestamp>.csv` |
| AWR reports (with `COLLECT_AWR=true`) | `results/awr_<family>_<timestamp>_vu<VU>_<screening\|confirmation>_<N>.html`, logs under `logs/` |

> **Security:** HammerDB benchmark logs print the connection dictionary, including the admin and `tpcc` passwords. Redact them before sharing, archiving outside the operator account, or committing.

Archive each campaign's results, AWR reports, logs and `metrics/cloudwatch_*.csv` together in a dated folder under `results/`.

### 5.2 Amazon CloudWatch and Performance Insights

After each instance run, 60-second datapoints (average, maximum and unit) for the complete benchmark window are stored in `metrics/cloudwatch_<family>_<timestamp>.csv` with the columns `metric_name,timestamp,average,maximum,unit`.

| Metric | Namespace |
| --- | --- |
| `CPUUtilization` | `AWS/RDS` |
| `DatabaseConnections` | `AWS/RDS` |
| `FreeableMemory` | `AWS/RDS` |
| `ReadIOPS` / `WriteIOPS` | `AWS/RDS` |
| `ReadThroughput` / `WriteThroughput` | `AWS/RDS` |
| `ReadLatency` / `WriteLatency` | `AWS/RDS` |
| `DBLoad` | `AWS/RDS` |

The metrics are collected in [Section 4](#4-execution-and-fairness-controls), Step 6. An empty CloudWatch query produces a warning; check the CSV for datapoints before using it in analysis. Performance Insights is enabled (7-day retention) but not exported; review it in the AWS console.

### 5.3 Oracle AWR (optional)

With `COLLECT_AWR=true`, `run_benchmark.tcl` generates a separate HTML report for every screening and confirmation sample, including same-VU reruns. Each report covers only the 5-minute measured interval, bounded by the AWR snapshots that HammerDB's timed driver takes after ramp-up and at test end (logged as `view report from SNAPID <begin> to <end>`).

> **Licensing:** AWR requires Oracle Enterprise Edition plus Diagnostics Pack entitlement. Do not set `COLLECT_AWR=true` without that entitlement.

Save the following code block as `collect_awr.sql` in the benchmark working directory. `run_benchmark.tcl` calls it with the instance family, a report timestamp, and the begin and end snapshot IDs:

```sql
-- Requires Oracle EE and Diagnostics Pack. Arguments: family, timestamp, begin snap ID, end snap ID.
SET SERVEROUTPUT ON SIZE UNLIMITED
SET LINESIZE 32767
SET PAGESIZE 0
SET TRIMSPOOL ON
SET TRIMOUT ON
SET FEEDBACK OFF
SET VERIFY OFF
SET HEADING OFF
SET ECHO OFF

DEFINE instance_family = &1
DEFINE run_timestamp   = &2
DEFINE v_begin_snap    = &3
DEFINE v_end_snap      = &4

EXEC DBMS_LOCK.SLEEP(2);

COLUMN dbid_val   NEW_VALUE v_dbid   NOPRINT
COLUMN instid_val NEW_VALUE v_instid NOPRINT

SELECT dbid AS dbid_val, instance_number AS instid_val
FROM   v$database d, v$instance i
WHERE  ROWNUM = 1;

SPOOL awr_&instance_family._&run_timestamp..html

SELECT output
FROM   TABLE(
    DBMS_WORKLOAD_REPOSITORY.AWR_REPORT_HTML(
        l_dbid      => &v_dbid,
        l_inst_num  => &v_instid,
        l_bid       => &v_begin_snap,
        l_eid       => &v_end_snap,
        l_options   => 0
    )
);

SPOOL OFF

SET FEEDBACK ON
SET HEADING ON
SET VERIFY ON
EXIT;
```

Reports are saved as `results/awr_<family>_<timestamp>_vu<VU>_<screening|confirmation>_<N>.html`, with collection logs under `logs/`.

Check every reported sample's AWR for `DEFAULT_MAINTENANCE_PLAN` in the init parameters and for material `resmgr:cpu quantum` waits.

## 6. Pre-Run Review Checklist

1. Record the resolved Oracle engine version, AWS region/AZ, AMI ID, HammerDB version, and Oracle Instant Client package versions in the final run record.
2. Confirm the six target classes are available for the Oracle engine, license model, storage configuration, and selected AZ.
3. Confirm Diagnostics Pack entitlement before setting `COLLECT_AWR=true`.
4. Restrict SSH ingress from `0.0.0.0/0` to the approved operator address range.
5. Reboot each target after parameter-group creation or modification and verify all `pending-reboot` settings are applied before its run.
6. Archive or empty old `results/results_*.csv` files before a campaign; the merge step includes every matching file.
7. Compare CPU generations within each series as the primary claim. Do not attribute m-series/r-series differences solely to CPU because their memory capacities differ.
8. Confirm the Oracle BYOL licence includes the Partitioning option, which the hash-cluster schema requires.
9. Confirm every target has 2,560 GiB allocated storage, has finished any `storage-optimization`, and shows exactly three 500-GiB groups in `v$log` after completing the redo resize in [2.2](#22-storage-and-redo-log-layout).
10. Run the benchmark steps in [Section 4](#4-execution-and-fairness-controls) in the foreground (for example inside `tmux`), one target at a time.
11. Confirm both parameter groups have `resource_manager_plan=FORCE:`, review every `logs/maintenance_<family>_<timestamp>.log` for warnings, and confirm that no reported sample's AWR shows `DEFAULT_MAINTENANCE_PLAN` or material `resmgr:cpu quantum` waits.
12. Review `raw_results_*.csv` for failed (0 NOPM) or outlying samples before publishing, and rerun the target if fewer than three valid confirmation samples remain.
13. When aligning a series with same-VU reruns ([3.5](#35-same-vu-peer-comparison)), record which rows are reruns, their dates, and whether the schema was rebuilt.
14. Archive each campaign's results, AWR reports, logs, and `metrics/cloudwatch_*.csv` together in a dated folder under `results/`, and redact credentials from HammerDB logs.

## 7. Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `rds_prereqs.sql` stops with ORA-20001 | The Oracle Partitioning option is not enabled | Use Enterprise Edition with a licensed Partitioning option; the hash-cluster schema cannot be built without it |
| `rds_prereqs.sql` stops with ORA-20002 ("Redo layout is N groups") | The instance does not have exactly three 500-GiB redo groups | Follow the redo resize steps in [2.2](#22-storage-and-redo-log-layout); Step 5 drops leftover 4-GiB groups once the three 500-GiB groups exist |
| Maintenance step fails with ORA-20010 ("Resource Manager plan ... is active") | A maintenance window is open and the parameter group does not have `resource_manager_plan=FORCE:` | Add `FORCE:` to the parameter group (applies immediately), or wait for the window to close, then repeat Step 3 in [Section 4](#4-execution-and-fairness-controls) |
| `resmgr:cpu quantum` waits in AWR | A maintenance window activated `DEFAULT_MAINTENANCE_PLAN` (shown as `resource_manager_plan=SCHEDULER[...]:DEFAULT_MAINTENANCE_PLAN` in the AWR init parameters) | Apply both controls in [2.5](#25-automated-maintenance-windows) and rerun affected samples as same-VU reruns ([3.5](#35-same-vu-peer-comparison)) |
| First confirmation sample returns 0 NOPM | Screening virtual users still existed when confirmation started | Keep the 3-minute cooldown before the first confirmation sample ([3.4](#34-vu-ladder-screening-and-confirmation)); rerun the target as a same-VU rerun with `SAMPLE_COUNT=3` ([3.5](#35-same-vu-peer-comparison)) to obtain three valid samples |
| NOPM reports as 0 | Database is not non-CDB | Verify with `SELECT CDB FROM V$DATABASE;` (expect `NO`) |
| `RDS_PASSWORD environment variable is not set` | The `read` prompt took a pasted line or was answered with Enter | Run the `read -rsp` line on its own, then run HammerDB from the same shell (not with `sudo`) |
