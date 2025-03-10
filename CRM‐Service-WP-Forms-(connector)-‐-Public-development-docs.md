Welcome to the CRM-service-wp-forms wiki!

## Development

You should have the most recent WordPress installation with [WP Libre Form](https://wordpress.org/plugins/wp-libre-form/), [Gravity Forms](https://www.gravityforms.com/), [Contact Form 7](https://wordpress.org/plugins/contact-form-7/), and [Flamingo](https://fi.wordpress.org/plugins/flamingo/) installed to test everything properly.

An API key and CRM-Service test set are required to verify that form submissions are correctly sent to the CRM-Service system and to check their visibility. Our test CRM-Service instance is located at [dude-wp-test.crmservice.fi](https://dude-wp-test.crmservice.fi/).

## Troubleshooting

The first and simplest way to troubleshoot is to check **Site Health** in the WordPress dashboard. It performs a self-diagnosis of the plugin, connection, and other underlying issues.

## Development on Github

The branch for development is dev-master. Please fork the repository and submit your pull requests there.
A few users have commit access to the repo — currently, at least [ronilaukkarinen](https://github.com/ronilaukkarinen), [jennitahva](https://github.com/jennitahva), and [EliasKau](https://github.com/EliasKau) have commit access to the [repository](https://github.com/CRM-service/CRM-service-wp-forms).

Once all development for the next version is complete, make sure to: 
- Update the changelog section in readme.txt and CHANGELOG.md
- Update version numbers in readme.txt and crm-service.php

After these updates, open a Pull Request (PR) against the master branch. Staff members can then review and merge the PR into master.

## Releases on WordPress.org

The publicly available version of the plugin is hosted in the [WordPress.org plugin directory](https://wordpress.org/plugins/crm-service-wp-forms), where end users receive their updates.

Currently, users [rolle](https://profiles.wordpress.org/rolle) and [digitoimistodude](https://profiles.wordpress.org/digitoimistodude) have commit access to the WordPress.org plugin repository.

Once a new version is ready on Github, it is time to put it into WordPress.org SVN repository. Make yourself familiar with the [WordPress.org SVN documentation](https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion).

```bash
brew install svn
```

If you have not pushed into this svn repository before, start with the following steps:

1. Create a new directory for the SVN version:

```bash
mkdir crm-service-wp-forms-svn
```

2. Get the stuff from the SVN repository into that directory with (this is like `git clone`):

```bash
svn co https://plugins.svn.wordpress.org/crm-service-wp-forms crm-service-wp-forms-svn
```

3. Move into that directory:

```bash
cd crm-service-wp-forms-svn
```

4. Now that you've done that, move all new and changed files from Github repository directory into the SVNthe  repository `trunk` directory.

```bash
svn cp trunk tags/<your-new-version-number>
```

5. "Commit":

```bash
svn ci -m "tagging version <your-new-version-number>"
```

When a new version is pushed to SVN, check that the WordPress.org plugin page shows that.