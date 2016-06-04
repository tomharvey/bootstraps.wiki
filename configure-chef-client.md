# Using configure-chef-client.sh

### Initial setup
The client configuration file (_client.rb_) and the validation key (_org-validation.pem_) are downloaded from an s3 bucket, along with a version frozen installer of chef-client. This bucket and files need to be created, securely!

#### Creating your files
Create a bucket named `ORGANISATION-NAME-chef-setup` where ORGANISATION-NAME is the name of your organisation on the chef server.

Add your validation key to this bucket as `ORGANISATION-NAME-validation.pem`, you can get it by downloading your starter kit and then looking inside the `.chef` directory of the ZIP package.

Add a `client.rb` file to this bucket. An example client.rb could be:

``` ruby
log_level                :warn
log_location             "/var/log/chef/client.log"
validation_client_name   "pkore-validator"
validation_key           "/etc/chef/ORGANISATION-NAME-validator.pem"
chef_server_url          "https://api.chef.io/organizations/ORGANISATION-NAME"
```

#### Securing your files
The validation key must be kept secure, don't make this publicly accessible!

You can create an IAM Policy using the below, where ORGANISATION-NAME is the name of your organisation on the chef server:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": ["arn:aws:s3:::ORGANISATION-NAME-chef-setup"]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": ["arn:aws:s3:::ORGANISATION-NAME-chef-setup/*"]
    }
  ]
}
```

It's then good practice to assign this role to any instance you're standing up so it can access otherwise private bucket.


#### Freezing the version of chef-client
The script will currently download chef_12.10.24-1_amd64.deb from chef.io - you might want to add this to your bucket as well, in case it is removed from the chef servers.