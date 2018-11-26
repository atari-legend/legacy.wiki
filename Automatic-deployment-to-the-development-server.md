Changes committed/merged to the `development` branch get automatically deployed to the dev server.

This works by leveraging Shippable to run a task whenever a build succeeds (i.e. Grunt was run successfully and didn't find any issues), by adding an `on_success` declaration in `shippable.yml`:

```yaml
    # If the build succeeded and we're on the development branch,
    # sync all the file to the dev server
    on_success:
        - test ${BRANCH} = "development" || exit 0
        - rsync -azv Website/AtariLegend/* $DEV_DEPLOY_USER@$DEV_DEPLOY_HOST:$DEV_DEPLOY_PATH/
```

The first line test if the current branch being built is `development` (The `$BRANCH` environment variable is set automatically by Shippable).

If the branch is `development`, we then call [rsync](https://rsync.samba.org/) to synchronize files via rsync over SSH.

The `$DEV_DEPLOY_...` environment variables have been encrypted in the Shippable so that they are not stored into the `shippable.yml` file (See the [Shippable documentation](http://docs.shippable.com/ci/env-vars/#secure-variables)). They store the user name and host name of the development server, as well as which target folder to synchronize on the server.

Finally Shippable [generates a SSH public key](http://docs.shippable.com/ci/ssh-keys/) for each configuration. This SSH key has been added to the development server under `.ssh/authorized_keys` to allow Shippable to SSH to the server.

The output of the task can be seen in the Shippable logs, under the `build_on_success` section.

