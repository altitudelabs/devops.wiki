## Commands

##### Run all of them
  ```
  devops
  ```

##### Create EC2 instance and add to host file
  ```
  devops aws
  ```
  or
  ```
  ansible-playbook -i devops-hosts --extra-vars="@devops-vars.yml" devops-core/aws.yml
  ```

##### Provision EC2 instance and Deploy
  ```
  devops install
  ```
  or
  ```
  ansible-playbook -i devops-hosts --extra-vars="@devops-vars.yml" devops-core/install.yml
  ```

##### Add subdomain to GoDaddy ac
  ```
  devops godaddy
  ```
  or
  ```
  ansible-playbook -i devops-hosts --extra-vars="@devops-vars.yml" devops-core/godaddy.yml
  ```

##### Run python script to webhook Github
  ```
  devops webhook
  ```
  or
  ```
  ansible-playbook -i devops-hosts --extra-vars="@devops-vars.yml" devops-core/webhook.yml
  ```

##### Terminate EC2 instance and remove from host file
  ```
  devops aws-terminate
  ```
  or
  ```
  ansible-playbook -i devops-hosts --extra-vars="@devops-vars.yml" devops-core/aws-terminate.yml
  ```
