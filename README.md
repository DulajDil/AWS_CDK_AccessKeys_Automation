# IAM Access Key Rotation

[![CI](https://github.com/DulajDil/AWS_CDK_AccessKeys_Automation/actions/workflows/ci.yml/badge.svg)](https://github.com/DulajDil/AWS_CDK_AccessKeys_Automation/actions/workflows/ci.yml)

Rotates IAM access keys in an AWS account automatically, and emails each user when something changes. Built with AWS CDK and TypeScript.

Based on the idea in [aws-samples/aws-iam-access-key-auto-rotation](https://github.com/aws-samples/aws-iam-access-key-auto-rotation).

---

## How it works

A Lambda function runs every day at 10:00 UTC and checks every IAM user's keys:

| Key age | What happens |
| - | - |
| 90 days | A new key is created and saved in Secrets Manager. The user gets an email. The old key still works. |
| 100 days | The old key is deactivated. The user gets a warning email. |
| 110 days | The old key is deleted. |
| 30 days, never used | The unused key is deleted and the admin is told. |

![Architecture](architecture_diagram/AccessKeys_Automation.png)

**Built with:** AWS CDK · Lambda (Node.js 20) · EventBridge · Secrets Manager · SES

---

## Deploy

You need Node.js 20+, the AWS CLI with a profile, and an email address verified in SES.

```bash
# 1. Install
npm install
cd lambda/access_key_rotation && npm install && cd ../..

# 2. Set SENDER_EMAIL in lib/iam-access-key-rotation-stack.ts
#    (tip: set DRY_RUN to 'true' for your first deploy)

# 3. Deploy
npx cdk bootstrap --profile your-profile   # first time only
npx cdk deploy --profile your-profile
```

With `DRY_RUN` set to `'true'`, the function only logs what it *would* do. Check the CloudWatch logs, then set it to `'false'` and deploy again.

To email each user directly, tag them with their address. Users without a tag fall back to `SENDER_EMAIL`.

```bash
aws iam tag-user --user-name jane --tags Key=Email,Value=jane@example.com
```

---

## Configuration

Set in `lib/iam-access-key-rotation-stack.ts`:

| Variable | Default | Meaning |
| - | - | - |
| `ROTATION_DAYS` | `90` | Age at which a new key is created |
| `DEACTIVATION_DAYS` | `100` | Age at which the old key is turned off |
| `DELETION_DAYS` | `110` | Age at which the old key is deleted |
| `UNUSED_KEY_THRESHOLD_DAYS` | `30` | Age at which a never-used key is deleted |
| `SENDER_EMAIL` | — | Verified SES address that sends the emails |
| `DRY_RUN` | `false` | `true` = log only, change nothing |

---

## Test

```bash
npm test    # 60 tests: decision logic, handler, CDK stack, date helpers
```

## Remove

```bash
npx cdk destroy --profile your-profile
```

---

MIT licensed. See [LICENSE](LICENSE).
