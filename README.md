# terraform-s3-backend-lab

### Questions
#### When is the state file created?
- The state file is created after running 'terraform apply' for the first time, when Terraform actually creates or updates infrastructure

#### When is the lock file present?
- The lock file is present only while Terraform is performing an operation during 'terraform apply'

#### Is the lock file always in the bucket after it is created?
- No. The lock file is temporary. It appears only during the operation and is removed automatically once the operation finishes

### Screenshots

#### State File Only
![State File](screenshot-state.png)

#### State + Lock File
![Lock File](screenshot-lockfile.png)
