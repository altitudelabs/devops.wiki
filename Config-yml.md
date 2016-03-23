
## Yml Config options

| variables       | descriptions              | default value|
|-----------------|---------------------------|--------------|
|`host_file_path` | hosts file path           |./devops-hosts|
|`project_name` | project name, NO-SPACE-ALLOWED|template|
|`keypair` |Key name to access the instance|altitudelabs|
|`nginx_staging_server_name` |Subdomain name for staging|'staging.{{ project_name }}.altitudelabs.com'|
|`nginx_production_server_name` |Subdomain name for production |'{{ project_name }}.altitudelabs.com'|
|`nginx_server_port` |Port number to start the server|7777|
|`git_path` |Github repo, refer to http://github.com/{{ path }}|altitudelabs/nodeJS_template|
|`git_production_branch` |Branch for production|master|
|`git_staging_branch` |Branch for staging|staging|
|`deploy_sh_file` |deploy shell script file name which store in project root folder|deploy.sh|
|`app_js` |file for server start|server.js|
|`bashrc_env_var` |environment variables|PORT={{ nginx_server_port }}|
|                   |             |        NODE_ENV=production|
|`pm2_start_var`     |variables when start pm2|PORT={{ nginx_server_port }} NODE_ENV=production|
|`git_autodeploy_port` |port number for webhook|8001|
|`git_autodeploy_pull_shell` |script to git pull for webhook|sudo ssh-agent bash -c 'ssh-add /home/ubuntu/.ssh/github_rsa; git pull'|
|`git_autodeploy_deploy_shell` |script to deploy for webhook|./{{ deploy_sh_file }} && pm2 restart app|
|`vm_dependencies` |dependencies' name and version|see below|


Default settings: 
```
---
host_file_path:                         ./devops-hosts

project_name:                           template
keypair:                                altitudelabs

nginx_staging_server_name:              'staging.{{ project_name }}.altitudelabs.com'
nginx_production_server_name:           '{{ project_name }}.altitudelabs.com'
nginx_server_port:                      7777

git_path:                               altitudelabs/nodeJS_template
git_production_branch:                  master
git_staging_branch:                     staging

deploy_sh_file:                         deploy.sh

app_js:                                 server.js
bashrc_env_var: |
                                        PORT={{ nginx_server_port }}
                                        NODE_ENV=production
pm2_start_var:                          PORT={{ nginx_server_port }} NODE_ENV=production

git_autodeploy_port:                    8001
git_autodeploy_pull_shell:              sudo ssh-agent bash -c 'ssh-add /home/ubuntu/.ssh/github_rsa; git pull'
git_autodeploy_deploy_shell:            ./{{ deploy_sh_file }} && pm2 restart app
vm_dependencies:
  nodejs:
    version: '5.8.0'
  mongodb:
    db_name: 'database'
    db_group: 'group'
    db_user:  'user'
    db_password: 'password'

  ruby:
    version: '1.9.3'                                # Optional
  mysql:
    # root_password: 'pw1234567'                    # Optional
    db_name:  'database'                            # Required, database name
    db_user:  'user'                                # Required, user name
    db_password: "password"                         # Required, user password
    db_port: 3306                                   #

```