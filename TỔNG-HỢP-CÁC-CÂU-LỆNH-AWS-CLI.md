# RDS
## Public RDS
`aws rds modify-db-instance --db-instance-identifier mapvibe-db-mvp --publicly-accessible --apply-immediately`
## Mở firewall cho tất cả IP
`aws ec2 authorize-security-group-ingress --group-id sg-0c41c87dda98f7809 --protocol tcp --port 5432 --cidr 0.0.0.0/0`
## Lấy password từ secret manager
`aws secretsmanager get-secret-value --secret-id mapvibe/db-credentials-mvp --query SecretString --output text`