## FAQ

#### When running aws.yml
##### boto required for this module
###### Solutions
* Install boto using `sudo pip install boto` or `sudo /usr/bin/python -m easy_install boto`
* If boto was installed, and you installed more than 1 python in your computer, try `which python`, copy the path to `./devops-host` like
```
[local]
localhost ansible_python_interpreter=/Library/Frameworks/Python.framework/Versions/2.7/bin/python

[launched]
```
#####  No handler was ready to authenticate
* `source ~/.bash_profile` before running `aws.yml`

##### Your quota allows for 0 more running instance
* Go to AWS, delete useless ec2 instance first.

#### The authenticity of host can't be established. Are you sure you want to continue connecting (yes/no)?
`yes`