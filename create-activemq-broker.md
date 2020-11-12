`resource "aws_mq_broker" "crypto-broker" {`
   `security_groups = ["********"]`
    `engine_version = "5.15.13"`
       `engine_type = "ActiveMQ"`
       `broker_name = "crypto-broker"`
`host_instance_type = "mq.t3.micro"`
`user {`
    `username = "******"`
    `password = "*****"`
  `}`
`}`