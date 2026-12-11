# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?

**Your answer:**

```
 Error: Error acquiring the state lock
│ 
│ Error message: operation error S3:
│ PutObject, https response error
│ StatusCode: 412, RequestID:
│ 3R4YGQ3GMRQEDKNP, HostID:
│ i8w3FYPR+FtUfvPVPM38K6gUDs6cQZ4Q1cuSOPz5yGG30eSp7quScKDDNOIKlB+a4W5+tAhrwvK0KS4sqRLvBE4/FW9ucJPa,
│ api error PreconditionFailed: At
│ least one of the pre-conditions you
│ specified did not hold
│ Lock Info:
│   ID:        f5ea6844-f844-f795-8cf1-808d6983ba84
│   Path:      clippy-tfstate-mark-686699774218/clippy/staging/terraform.tfstate
│   Operation: OperationTypeApply
│   Who:       markjeremyessa@ubuntu
│   Version:   1.17.3
│   Created:   2026-12-11 14:15:41.03097633 +0000 UTC
│   Info:      
│ 
│ 
│ Terraform acquires a state lock to
│ protect the state from being written
│ by multiple users at the same time.
│ Please resolve the issue above and
│ try
│ again. For most commands, you can
│ disable locking with the
│ "-lock=false"
│ flag, but this is not recommended.
```
The lock is a .tflock file in S3 that makes the second apply fail, and I would only run terraform force-unlock with the lock ID after checking that the first process is really dead, because otherwise two applies could write the state at the same time and corrupt it.

### Q2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?

**Your answer:**

```
aws s3api list-object-versions --bucket $B --prefix $KEY \
  --query 'Versions[].[LastModified,VersionId,IsLatest]' --output table
----------------------------------------------------------------------------
|                            ListObjectVersions                            |
+----------------------------+------------------------------------+--------+\
|  2026-12-11T13:50:21+00:00 |  wkH4K9.j4SdaDHgAunnVEa5juVAFGwtI  |  True  |
|  2026-12-11T13:41:15+00:00 |  Et2SjNdD8fbU.nkwmtU_auDTWtkbyWOL  |  False |
|  2026-12-11T13:31:36+00:00 |  u4KHKoemwozL_SS7YiTZ4QVhkGwejXt6  |  False |
|  2026-12-11T14:15:42+00:00 |  ufo0Ku9o6POATFCiLvWYPesNxR1eo10M  |  False |
|  2026-12-11T14:14:25+00:00 |  SiMTmwcnhanQi83BmwD1WJ_HuPWCCQSa  |  False |
|  2026-12-11T14:14:01+00:00 |  Tvdcs9RU1gpqq.T9PF3wo6Fcd8J5aKq_  |  False |
|  2026-12-11T14:13:46+00:00 |  p4q4on6SofY541wP3kegIyqoc.tBSWCc  |  False |
|  2026-12-11T14:13:13+00:00 |  i5vLwAAYlwRyM1yGDchDjc7SbgWyggYG  |  False |
|  2026-12-11T14:10:24+00:00 |  kmYGXjlpfS2sX8Qx4XxTyCVomziidXOA  |  False |
|  2026-12-11T13:50:14+00:00 |  mPTsuImhlQ3peE5GWhub5P.mGxfl5s26  |  False |
|  2026-12-11T13:44:55+00:00 |  wc.Pzm1975yr4gTU_EGh2oJ.ua0hm1NM  |  False |
|  2026-12-11T13:41:23+00:00 |  qVOxxXZ2jC0kRhlsM3Ua1qePYgJ.m47S  |  False |
|  2026-12-11T13:41:10+00:00 |  fwWfZTAPdnwaUY2YAuICY_50B60Ytc.M  |  False |
|  2026-12-11T13:31:21+00:00 |  F_qyHd8b_cGdJn37DcxZtMPQ3UcPQsFJ  |  False |
+----------------------------+------------------------------------+--------+
```
I restored the version right below the latest one, which was the state from before the bad apply, by downloading it with aws s3api get-object --version-id ... old.tfstate and uploading it again with aws s3api put-object --body old.tfstate, which created a new version instead of rewriting history. Afterwards terraform plan was not empty: it showed cache_ttl changing in place from 3 to 300, because the restored state said 300 but the real parameter was still 3, so Terraform proposed the change to make everything agree. After the final terraform apply, a new terraform plan should say "No changes."

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```
Your handle (from your IAM user name): mark
== Your code ==
PASS  terraform fmt -check is clean
PASS  a backend "s3" block exists
PASS  the backend uses the bucket clippy-tfstate-mark-686699774218
PASS  the backend uses native locking (use_lockfile = true), not DynamoDB
PASS  the backend has encrypt = true and a key
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The state bucket ==
PASS  the bucket clippy-tfstate-mark-686699774218 exists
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

```
Checking account 686699774218
Your handle: mark
PASS  no parameters under /clippy/mark/staging
PASS  the state bucket clippy-tfstate-mark-686699774218 is gone
PASS  no .terraform/ directory or state file left in terraform/

TEARDOWN VERIFIED (3/3) in account 686699774218
```
