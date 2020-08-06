Changes committed/merged to the `development` branch get automatically deployed to the dev server.

This works by leveraging Shippable to run a task whenever a build succeeds (i.e. Grunt was run successfully and didn't find any issues), by adding an `on_success` declaration in `shippable.yml`:

```yaml
    # If the build succeeded and we're on the development branch,
    # sync all the file to the dev server
    on_success:
        - ./deploy.sh
```
This calls a `deploy.sh` script that checks which branch is currently built, and trigger the deployment if needed. The deployment is done with [rsync](https://rsync.samba.org/) to synchronize files via rsync over SSH.

The script uses `$DEV_DEPLOY_...` environment variables, which have been encrypted in the Shippable so that they are not stored into the `shippable.yml` file (See the [Shippable documentation](http://docs.shippable.com/ci/env-vars/#secure-variables)). They store the user name and host name of the development server, as well as which target folder to synchronize on the server.

- :warning: Make sure to use the **main account** for the hosting, as it's the only one that allows SSH connections. The other sub-accounts only allow FTP / SFTP.
- With the current hosting, use `atarilegend/` as the development deployment folder, and `.` for the production one.

Finally Shippable [generates a SSH public key](http://docs.shippable.com/ci/ssh-keys/) for each configuration. This SSH key has been added to the development server under `.ssh/authorized_keys` to allow Shippable to SSH to the server.

The script also attempt to run the DB update script by calling it via the PHP command line interface.

The output of the task can be seen in the Shippable logs, under the `build_on_success` section.

