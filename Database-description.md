## Table deposits

| Field             | Data type      | Default value | Mandatory | Description                                                                                                                                              |
|-------------------|----------------|---------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| deposit_ref       | bytea          |               | Yes       | Insolar reference to the deposit object.                                                                                                                  |
| status            | deposit_status |               | Yes       | Status of ??? (`created`, `confirmed`).                                                                                                                   |
| eth_hash          | varchar(256)   |               | Yes       | Hash of the migration transaction on Ethereum.                                                                                                            |
| member_ref        | bytea          |               | No        | Insolar reference to the member object.                                                                                                                   |
| transfer_date     | bigint         |               | No        | Deposit creation time in Unix format.                                                                                                                     |
| hold_release_date | bigint         | 0             | Yes       | Releasing funds time in Unix format.                                                                                                                      |
| amount            | varchar(256)   |               | Yes       | Total XNS amount. Applied while counting up released and on-hold funds, in combination with 'balance' and the current time.                              |
| balance           | varchar(256)   |               | Yes       | Amount of released funds on the deposit account. Applied while counting up released and on-hold funds, in combination with 'amount' and the current time. |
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

## Table members

| Field             | Data type     | Default value | Mandatory | Description                                                                                                                                                                                                                                                                                       |
|-------------------|---------------|---------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| member_ref        | bytea         |               | Yes       | Insolar reference to the member object                                                                                                                                                                                                                                                            |
| balance           | varchar(256)  |               | No        | Balance of the XNS account                                                                                                                                                                                                                                                                        |
| migration_address | varchar(256)  |               | No        | Migration address on Ethereum in the form of an Ethereum public key hash. Used for migrating INS onto Insolar and exchanging INS to XNS (1:10). When sending to the address an N number of INS, Insolar Platform creates a new deposit account in the user's wallet and transfers N*10 XNS to it. |
| status            | varchar(256)  |               | No        | Auxiliary field.                                                                                                                                                                                                                                                                                  |
| wallet_ref        | bytea         |               | No        | Insolar reference to the member's Insolar Wallet object.                                                                                                                                                                                                                                          |
| account_state     | bytea         |               | Yes       | Insolar ID—a unified record ID. UNIFIED???                                                                                                                                                                                                                                                        |
| account_ref       | bytea         |               | No        | Insolar Reference to the member's account object                                                                                                                                                                                                                                                  |
| public_key        | varchar(1024) |               | No          | Member's public key (WHICH NETWORK?)                                                                                                                                                                                                                                                              |

## Table migration_addresses

Table contains migration addresses. When creating a member, an unused address (`addr`) from this table is assigned to the member (`migration_address`) and the `wasted` field changes its value to `1`.

| Field     | Data type    | Default value | Mandatory | Description                                               |
|-----------|--------------|---------------|-----------|-----------------------------------------------------------|
| addr      | varchar(256) |               | No        | Migration address.                                        |
| timestamp | bigint       |               | No        | Time the address was assigned to the member.              |
| wasted    | boolean      |               | No        | Address assignment marker.                                |
| id        | bigint       |               | No        | generated by default as identity -- Unique ID  OF WHAT??? |

## Table pulses

| Field      | Data type    | Default value | Mandatory | Description                     |
|------------|--------------|---------------|-----------|---------------------------------|
| pulse      | bigint       |               | Yes       | Pulse number.                   |
| pulse_date | bigint       |               | No        | Pulse date.                     |
| entropy    | varchar(256) |               | No        | Pulse entropy.                  |
| nodes      | bigint       |               | No        | Number of nodes on the network. |

## Table pulse (WHERE IS IT???)


## Table raw_requests

Table contains raw request data stored on the HME.

| Field        | Data type    | Default value | Mandatory | Description                                         |
|--------------|--------------|---------------|-----------|-----------------------------------------------------|
| request_id   | varchar(256) |               | Yes       | Reference to the request                            |
| reason_id    | varchar(256) |               | Yes       | Reference to the object that initiated the request. |
| request_body | bytea        |               | Yes       | Encrypted value sent in the request. VALUE OF WHAT? |

## Table raw_results

Table contains raw result data (for the requests) stored on the HME.

| Field       | Data type    | Default value | Mandatory | Description                                           |
|-------------|--------------|---------------|-----------|-------------------------------------------------------|
| request_id  | varchar(256) |               | Yes       | Reference to the request.                             |
| result_body | bytea        |               | Yes       | Encrypted value sent in the result (VALUE OF WHAT???) |


## Table raw_side_effects

Table contains cached time-related data (record activate, amends and deactivates) that hasn't been organized into request-result pairs in the current pulse. This data is cached in case the missing data comes in the subsequent pulses.

| Field            | Data type    | Default value | Mandatory | Description                                                          |
|------------------|--------------|---------------|-----------|----------------------------------------------------------------------|
| id               | varchar(256) |               | Yes       | Reference to the object state.                                       |
| request_id       | varchar(256) |               | Yes       | Reference to the request that caused the object state creation.      |
| side_effect_body | bytea        |               |           | Record body (what record???). Contains encrypted object state value. |

## Table simple_transactions

| Field               | Data type        | Default value | Mandatory | Description                                                                                                                                                   |
|---------------------|------------------|---------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id                  | bigserial        |               | Yes       | Generated ID (WHAT OF???).                                                                                                                                    |
| tx_id               | bytea            |               | Yes       | Insolar reference to the transaction.                                                                                                                         |
| status_registered   | boolean          |               | No        | Transaction status (`registered`, `sent`, `received`, `failed`).                                                                                              |
| type                | transaction_type |               | No        | Transaction type (`unknown`, `transfer`, `migration`, `release`).                                                                                             |
| pulse_record        | bigint[]         |               | No        | Array of data for transaction index that is built using two elements from the array. This transaction index is built if Saga result hasn't been received yet. |
| member_from_ref     | bytea            |               | No        | Insolar reference to the sender.                                                                                                                              |
| member_to_ref       | bytea            |               | No        | Insolar reference to the receiver.                                                                                                                            |
| deposit_to_ref      | bytea            |               | No        | Insolar reference to the deposit funds are sent to.                                                                                                           |
| deposit_from_ref    | bytea            |               | No        | Insolar reference to the deposit funds are sent from.                                                                                                         |
| amount              | text             |               | No        | Amount of transferred XNS.                                                                                                                                    |
| status_sent         | boolean          |               | No        | Status for Saga request (`true`—sent) upon receiving Saga result.   получен result, enum: "registered"  "sent" "received" "failed" WHAT??? IT IS A BOOL       |
| status_finished     | boolean          |               | No        | Completion status for Saga request (`true`—completed) upon receiving Saga result.                                                                             |
| finish_success      | boolean          |               | No        | Success status for Saga request (`true`—finished successfully) supon receiving Saga result.                                                                   |
| finish_pulse_record | bigint[]         |               |           | Array of data for transaction index that is built using two elements from the array. This transaction index is built if Saga result has been received.        |
| fee                 | varchar(256)     |               |           | Transaction fee.                                                                                                                                              |