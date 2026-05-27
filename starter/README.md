# CD12352 - Infrastructure as Code Project Solution
# [ASMAE BENYAHYA]


# Diagram project link

https://lucid.app/lucidchart/bc6085bc-c7d1-4159-902b-ff9843f4d070/edit?viewport_loc=264%2C-11%2C2054%2C1595%2C0_0&invitationId=inv_503f8277-b59c-42df-8bdb-703526a9464e

#you can found the image in the directory also
udagram_diagram.png

## Spin up instructions
# create a network stack
./create <network-stack-name> network.yml network.json


# Create the s3 bucket
./create <s3storage-stack-name> s3storage.yml s3storage-parameters.json

# Manually add an index.html file to the bucket 

# create application stack 
./create <network-stack-name> udagram.yml udagram-parameters.json



## Tear down instructions
# delete application stack
./delete <application-stack-name>
# delete network stack
./delete <network-stack-name>


# http link to check the application 
http://udagra-applb-fo26dovaiwas-1088528776.us-east-1.elb.amazonaws.com/

# Aditionnal instructions
# Add the html file to the bucket
before creating the application stack , add the html file to the bucket manually or using the command bellow, so it will be pulled to nginx server

aws s3 cp index.html s3://<bucket-name>/index.html


