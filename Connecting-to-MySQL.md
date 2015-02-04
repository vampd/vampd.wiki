## Open your VM's mysql server to outside connections

By default mysql on the VM will only communicate with requests that originate from inside the VM itself.  But, if you want to connect to the VM's mysql server from your host machine, you'd typically need to tunnel your mysql connection through SSH, which some mysql clients can do.

If you want to just go ahead and open it up for direct access from your host machine (no ssh tunnel), add the following configuration to your chef/environments/development.json file, under the mysql section (override_attributes->mysql):

    "bind_address": "0.0.0.0",

Provision the machine, then vagrant ssh into it and restart the mysql server.

    vagrant provision
    vagrant ssh
    sudo service mysql restart

From here on out you can directly connect to your VM's mysql server via the client of your choice.  So, if you had mysql-client installed locally on your host machine, you could connect via:

    mysql -uroot -p -hdrupal.local

Your mysql credentials are stored in chef/data_bags/users/mysql.json


Note:  This will allow any machine that can contact/ping your VM (typically that's just your host machine) a route to connect to your VM's mysql instance.  If your box is exposed to the WWW via a publicly-accessible hostname or something you may not want to do this and you may instead be better off tunnelling your mysql connection through ssh.