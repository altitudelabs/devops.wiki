
## Yml Config options
```
---
#######################################################################################
###### Common Setting #################################################################

project_name:                           template                  # You repo will be install in this folder, NO-SPACE-ALLOWED
instance_name:                          template-staging          # Ec2 instance_name
keypair:                                altitudelabs              # Key name to access the instance (from ~/.ssh/)
nginx_server_name:                      template.altitudelabs.com # Godaddy will create this subdomain
nginx_server_port:                      7777                      # Port number to start the server

#######################################################################################
###### Install.yml Setting ############################################################

git_path:                               altitudelabs/nodeJS_template  # Github repo
git_branch:                             master                        # Github repo branch

deploy_sh_file:                         deploy.sh

app_js:                                 server.js                     # File to start the server
bashrc_env_var: |                                                     # ENV variables for server
                                        PORT={{ nginx_server_port }}
                                        NODE_ENV=production
pm2_start_var:                          PORT={{ nginx_server_port }} NODE_ENV=production # Variables for pm2

#######################################################################################
###### webhook.yml Setting ############################################################
git_autodeploy_port:                    8001                          # Autodeploy port
git_autodeploy_pull_shell:              sudo ssh-agent bash -c 'ssh-add /home/ubuntu/.ssh/github_rsa; git pull' # Autodeploy do these thing along with git pull
git_autodeploy_deploy_shell:            ./{{ deploy_sh_file }} && pm2 restart app
```
