# Submission

Fork URL: https://github.com/gabriel-zeta/devops-lab-terraform-remote-state-gabo

## Files to commit

- [x] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?

**Your answer:**

While terminal A held the lock (waiting at the apply prompt), the second `terraform apply` in terminal B failed at once:

```text
│ Error: Error acquiring the state lock
│
│ Error message: operation error S3: PutObject, https response error StatusCode: 412, RequestID: BA7TPVJT6Y2JVVHZ, HostID:
│ 0eB+o1oEk3DlTR29nk7JUrmlaUTrnkHYP9LV3nJd5IlZxzcUzSpMuf7j3yFscT1sKpj5se0PT0k5mSR7sN3YsFiis1vRgZOV, api error PreconditionFailed:
│ At least one of the pre-conditions you specified did not hold
│ Lock Info:
│   ID:        67fda576-8aa9-93ec-2daa-bcf2844b8191
│   Path:      clippy-tfstate-gabriel-686699774218/clippy/staging/terraform.tfstate
│   Operation: OperationTypeApply
│   Who:       gabo@gz
│   Version:   1.17.3
│   Created:   2026-12-11 11:33:43.073033961 +0000 UTC
│   Info:
```

Terraform A had written a small object next to the state, `clippy/staging/terraform.tfstate.tflock` (244 bytes, the lock info). B tried to create the same object "only if it does not exist", so S3 answered 412 PreconditionFailed. When I answered `no` in A, the `.tflock` disappeared.

If the process holding the lock crashes, the `.tflock` stays behind and nobody can plan or apply. I killed terminal A, `terraform plan` showed the lock ID, and I released it with `terraform -chdir=terraform force-unlock 7f221413-2111-04c3-8a04-b8f1866cac1e`. The danger: force-unlock only removes the marker, it does not check if someone is still working. If that person is really still applying, two writes can happen at once and the state gets corrupted or changes are lost. Before using it, check Who and Created in the lock info and confirm with that person that their process is dead.

### Q2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?

**Your answer:**

State versions after the bad apply (`cache_ttl` changed from 300 to 3):

```text
aws s3api list-object-versions --bucket clippy-tfstate-gabriel-686699774218 \
  --query "Versions[?Key=='clippy/staging/terraform.tfstate'].[Key,VersionId,LastModified,IsLatest]" --output table
+----------------------------------+------------------------------------+-----------------------------+--------+
|  clippy/staging/terraform.tfstate|  6DW5GDVJ.6yEst9AT9bktiQEh5uBXmVh  |  2026-12-11T11:37:40+00:00  |  True  |
|  clippy/staging/terraform.tfstate|  lHf_RaOLQxYiQGoIjIN2gUerhqYf.E_N  |  2026-12-11T11:32:59+00:00  |  False |
|  clippy/staging/terraform.tfstate|  J4JAjL8C7kiYyi5Qz9EP_L_PLV1c_s7n  |  2026-12-11T11:31:36+00:00  |  False |
+----------------------------------+------------------------------------+-----------------------------+--------+
```

The latest one (11:37:40) is the bad apply. I restored `lHf_RaOLQxYiQGoIjIN2gUerhqYf.E_N` (11:32:59), the last state before the bad apply, with `cache_ttl` = 300:

```bash
aws s3api get-object --bucket clippy-tfstate-gabriel-686699774218 --key clippy/staging/terraform.tfstate \
  --version-id lHf_RaOLQxYiQGoIjIN2gUerhqYf.E_N old.tfstate
aws s3api put-object --bucket clippy-tfstate-gabriel-686699774218 --key clippy/staging/terraform.tfstate --body old.tfstate
```

`put-object` created a new version (`JBvJzmA_Gh8ilxkTLYdIQs_L7NU3yQXk`) with the same ETag as the good one, so history was not rewritten.

After putting `"300"` back in `main.tf`, `terraform plan` did NOT say "No changes". During the refresh it saw that the real parameter was still 3 (SSM version 2), so it proposed `aws_ssm_parameter.clippy["cache_ttl"] will be updated in-place` (`version = 2 -> (known after apply)`), `Plan: 0 to add, 1 to change, 0 to destroy.` Restoring the state does not change the real world. After `terraform apply` the parameter was 300 again and the next `terraform plan` said "No changes. Your infrastructure matches the configuration."

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```text
Your handle (from your IAM user name): gabriel
== Your code ==
PASS  terraform fmt -check is clean
PASS  a backend "s3" block exists
PASS  the backend uses the bucket clippy-tfstate-gabriel-686699774218
PASS  the backend uses native locking (use_lockfile = true), not DynamoDB
PASS  the backend has encrypt = true and a key
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The state bucket ==
PASS  the bucket clippy-tfstate-gabriel-686699774218 exists
PASS  versioning is Enabled
PASS  default encryption is on
PASS  all four public access block options are on
PASS  the state object clippy/staging/terraform.tfstate exists in the bucket
PASS  the state has at least 3 versions (initial migration, the bad apply, your rollback)
PASS  no stale lock is left (clippy/staging/terraform.tfstate.tflock)
== Terraform and the real world ==
PASS  no local state file: terraform/terraform.tfstate is absent or empty
PASS  the remote state tracks the three parameters
PASS  the three real parameters hold the values in the code (the bad apply is undone)
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (18/18)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```text
Checking account 686699774218
Your handle: gabriel
PASS  no parameters under /clippy/gabriel/staging
PASS  the state bucket clippy-tfstate-gabriel-686699774218 is gone
PASS  no .terraform/ directory or state file left in terraform/

TEARDOWN VERIFIED (3/3) in account 686699774218
```