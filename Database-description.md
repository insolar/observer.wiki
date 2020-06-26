# Database description

## Table deposits

| Field             | Data type      | Default value | Mandatory | Description                                                                                                                                              |
|-------------------|----------------|---------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| deposit_ref       | bytea          |               | Yes       | Insolar Reference of the deposit object.                                                                                                                  |
| status            | deposit_status |               | Yes       | Status of ??? ('created', 'confirmed').                                                                                                                   |
| eth_hash          | varchar(256)   |               | Yes       | Hash of the migration transaction on Ethereum.                                                                                                            |
| member_ref        | bytea          |               | No        | Insolar Reference of the member object.                                                                                                                   |
| transfer_date     | bigint         |               | No        | Deposit creation time in Unix format.                                                                                                                     |
| hold_release_date | bigint         | 0             | Yes       | Releasing funds time in Unix format.                                                                                                                      |
| amount            | varchar(256)   |               | Yes       | Total XNS amount. Applied while counting up released and on-hold funds, in combination with 'balance' and the current time.                              |
| balance           | varchar(256)   |               | Yes       | Amount of released funds on the deposit account.Applied while counting up released and on-hold funds, in combination with 'amount' and the current time. |
| deposit_state     | bytea          |               | Yes       | Auxiliary field.                                                                                                                                         |
| deposit_number    | bigint         |               | No        | Sequence number of the deposit.                                                                                                                          |
| vesting           | bigint         | 0             | Yes       | Vesting period.                                                                                                                                          |
| vesting_step      | bigint         | 0             | Yes       | Duration of the vesting step.                                                                                                                            |

## Table gopg_migrations

| Field      | Data type | Default value | Mandatory | Description    |
|------------|-----------|---------------|-----------|----------------|
| id         | serial    |               | Yes       | Key ???        |
| version    | bigint    |               | No        | Version ???    |
| created_at | timestamp |               | No        | Migration date |

