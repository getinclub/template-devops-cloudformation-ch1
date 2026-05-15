# CloudFormation IAM role for Lambda

## Task
Write a CloudFormation template that creates an IAM role Lambda can assume (trust policy + basic execution policy or custom policy as appropriate).

## Starter (not finished)
`template.yaml` only contains a placeholder resource. Replace it with a real `AWS::IAM::Role` (and policies) before submitting.

## Your work
- Define `LambdaExecutionRole` (or similar) with `lambda.amazonaws.com` trust.
- Attach managed or inline policies needed for basic Lambda logging.
- Validate:
  ```bash
  pip install cfn-lint
  cfn-lint template.yaml
  ```

## Note
Do not deploy to AWS from CI; lint/validate only unless you run deploy locally with your own credentials.
