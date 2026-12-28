# Example for deploy control-plane to Amazon ECS

## Architectue

![](assets/control-plane-on-aws.jpg)

## Prepare
1. Make a s3 bucket for terraform backend
Write bucket name to `00-main.tf`
```
terraform {
  backend "s3" {
    bucket  = "<your bucket name for terraform backend>"
    region  = "ap-northeast-1"
    key     = "tfstate"
    profile = "pipecd-control-planeg-terraform" #your profile
  }
  required_providers {
    aws = {
      version = "~> 3.34.0"
    }
  }
}
```

2. Edit `variables.tf` for your project
```
//export
locals {
  alb = {
    certificate_arn = ""
  }
  
  redis = {
    node_type = "cache.t2.micro"
  }

  rds = {
    node_type = "db.t3.micro"
  }

  ecs = {
    memory = "1024"
    cpu = "512"
  }
}
```


3. Create an S3 bucket for the filestore. Set both of these fields to the bucket name:

   - `local.s3.filestore_bucket` in [variables.tf](variables.tf)
   - `spec.filestore.config.bucket` in a local copy of [config/control-plane-config.yaml](config/control-plane-config.yaml)

4. Configure the RDS connection under `spec.datastore.config` in the same copy.
   Keep `pipecd-mysql` as the hostname in `url`. The [server](ecs/ecs.tf) and
   [ops](ecs/ops.tf) tasks replace it with the RDS address at startup.

5. Put encryption key and config file in secretsmanager and write the path to `variables.tf`
```
locals {
  sm = {
    control_plane_config_secret = ""
    envoy_config_secret         = ""
    encryption_key_secret       = ""
  }
}
```

## Deploy
```
terraform apply
```

## login admin console
You can login pipecd-ops via ecs-exec
```
aws ssm start-session --target ecs:${CLUSTER}_${TASK_ID}_${CONTAINER_ID} --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["9090"],"localPortNumber":["18080"]}'
```

