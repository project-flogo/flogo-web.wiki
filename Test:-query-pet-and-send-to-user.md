## Description 

Query a pet by ID, and send the pet name to specify phone number

**Don't forget to change the url to which one you are testing. This is AWS test instance**

// Query a not exist pet, you will receive "Error - Pet not find" 

http://ec2-52-53-190-146.us-west-1.compute.amazonaws.com:8888/pet/111111111111111111?phone=+16509655386

// Query an exist pet(suggest to create one before you test )

http://ec2-52-53-190-146.us-west-1.compute.amazonaws.com:8888/pet/2309?phone=+16509655386

// Query an exist pet, but name isn't defined (This case for now doesn't work, branch con doesn't support judge )

http://ec2-52-53-190-146.us-west-1.compute.amazonaws.com:8888/pet/111?phone=+16509655386
## Design 

![image](https://cloud.githubusercontent.com/assets/7562719/15271582/b3d2280e-1a05-11e6-87a5-723e7bcc338d.png)

## Configure JSON

[pet-query-with-twillio.json.zip](https://github.com/TIBCOSoftware/flogo-web/files/264793/pet-query-with-twillio.json.zip)

