Welcome to the ansible-aws wiki!
This repo is for creating ci/cd with ansible+awscodecommit+aws codedeploy+pipeline.
We need to setup aws credentials for aws cli and ansible with .bashrc file.

[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)
Example)
`
(node_dp) oyj@controller:~/deploy_aws$ cat ~/.bashrc  | tail -3
export AWS_ACCESS_KEY_ID=AKIAXGQZTLE   #This is for aws cli and ansible
export AWS_ACCESS_KEY=musomekeyAYEwnH8eORVFEZHK2hgF #This is for ansible(secret key)
export AWS_SECRET_ACCESS_KEY=musomekeyAYEwnHORVFEZHK2hgF #this is for aws cli(secret key)
 `

1. Create codecommit repo.
 

2. Git commit and push.
3. Create deployment 
4. Create pipeline.