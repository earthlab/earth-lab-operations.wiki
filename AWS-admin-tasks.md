## Account admin tasks

- Forward monthly budget e-mails from AWS to Earth Lab program manager
- Manage IAM keys
  - Add new users
      * Naming conventions for users is e.g., `fflinstone` for Fred Flinstone
      * Add users to the S3 and EC2 group
      * Download CSV credential file, share with new user, and warn about keeping them private
  - Remove old users (~1 year inactivity)

## Managing resources

- Maintaining the [earthlab/aws-ops](https://github.com/earthlab/aws-ops) GitHub repository (creates new AMIs)
- Maintaining the aws-ops-bot (shuts down inactive instances): https://github.com/earthlab/aws-ops/blob/master/python/deploy-cpu-alarms.py
  * The ops bot will run this with a CRON job to run once per minute
- Creating AMIs using GitHub actions + Packer (currently set to run monthly automatically)
  * The GitHub actions file is here: https://github.com/earthlab/aws-ops/blob/master/.github/workflows/action.yml
  * Results of previous actions are here: https://github.com/earthlab/aws-ops/actions
  * The JSON template for the AMI is here: https://github.com/earthlab/aws-ops/blob/master/packer/docker-ami.json


