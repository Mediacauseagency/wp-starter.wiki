# The Media Cause Approach
This guide is an ever-evolving work in progress that details our approach to building compelling, database-driven websites for our clients. Our goal is to create technology that:
* Is easy to use
* Provides value
* Helps create the impact our clients want to make in the world.

## Website Development, Done Right
We believe that our technology should be built not only to be visually pleasing and user-friendly, but also with care and consideration for the current and future goals for the site. We know that no website is ever truly done and that good codebases are readable codebases. Our approach to building websites attempts to follow industry-standard best practices by implementing the model, view, and controller design pattern (MVC). We also believe in the value of version control and managed deployments so that what we build can be replicated.

### The Impact Starter Kit WordPress Theme
Our barebones stack consists of WordPress and the following plugins:
* Advanced Custom Fields (ACF)
* Timber
* CPT-UI
* WP-CFM

We also use the following technologies for our frontend toolkit:
* Twig
* Node
* PostCSS

All of this rests inside our Impact Starter Kit repository, as well as a vagrant machine run on VirtualBox. 

WordPress and its underlying database are the model. The model is controlled by the natural fields in the stock database as well as the creation of custom fields in ACF and custom post types and taxonomies using CPT-UI. 

The model's presentation is viewed by the theme's core files which are split into two areas: backend and frontend code. The backend code is the php files for the templates and is where all of the logic for that template is written. Queries against the model are made there. The frontend code is run by using the Timber plugin which implements the Twig templating engine. Templates are created by passing off queried objects from the model to Twig for markup. Between Twig and the site's compiled CSS and javascript, the code should be written as DRY as possible.

## Get Started
To get a version of the stack running locally, you'll need the following technologies installed on your local machine:
* Vagrant
* VirtualBox
* Node

### Starting from scratch:
If you're starting a new project, there are several steps to get a working version of the starter kit for your project.
1. Create a new repository under the **mediacauseagency** account
2. Download (not clone) the **impact-starter** files
3. Create a directory on your local machine for **yourproject**
4. Switch to the **yourproject** directory and run `git init`
5. Extract all of the **impact-starter** files to the **yourproject** directory (ensure that `.gitignore` is included)
6. In **yourproject/puphpet** there open `config.yaml`
7. Modify the **machine name** and **hostname** fields in `config.yaml` to match the name of your project
8. Add the git remote **origin** to your project and point it to your empty github repository.
9. Add, commit, and push your  **yourproject** files up to github
10. Run `vagrant up`
11. Once the VM is finished deploying, visit localhost:8080 and install WordPress (dbname=website dbuser=dbuser dbpass=root dbhost=localhost)
12. Inside your **yourproject/html** create a new file `env.txt`
13. In `env.txt` add the following line: `username = "YOUR-SSH-USERNAME"`

### Inside the Box
 The vagrant box is running the following:
* Ubuntu 16.04LTS
* Apache 3
* PHP 7.1
* MariaDB
* WP-cli

The box is setup by default to create a link between the VM and the local machine (the local **html/** is matched to the virtual **/var/www**).

On the first vagrant up, WP-cli is configured to run `cd /var/www && wp core download && wp-core-config --dbname=website --dbuser=dbuser --dbpass=root dbhost=localhost` which will download and create the wp-config.php file. You will need to install the WordPress database from there (either starting from scratch or using the `syncdb` script)

## The Git-based Workflow
We version control everything that is not directly related to a new row in the `wp_posts` table. This includes:
* Plugins
* Theme Files
* Configuration Settings
* Environment sync scripts

The core theme and plugin files are all put under version control with Git. Additionally, WP-CFM is used to push and pull configuration file changes between environments and is version controlled. ACF exports and inputs its configurations as a JSON file and is also put under version control.

Also in version control are the vagrant machine and assorted configuration files to sync your database.

### Branch Model
Any new feature should be based off the most recent version for the environment you're developing in. If you are working on a new build, this is usually going to be `origin/dev`. Pull the latest version of the branch before checking out a new branch (and name it **PROJECT-FEATURE-TICKET NAME**). When you are ready for your branch to be reviewed and/or pulled into the dev site, create a pull request with your base branch and it will be assesed before being accepted or rejected (with notes). 

### Controlling the Database
The database and WordPress uploads are kept in-sync using a customized bash script in the root web directory called `syncdb`. Syncdb will perform an SSH connection between you and the target environment and either push or pull the database and create backups. It will also rsync the WordPress uploads file.
Full documentation for syncdb can be found here: [https://github.com/ericstroo/SyncDB](https://github.com/ericstroo/SyncDB)

To use `syncdb`, make sure you are ssh'd into your vagrant box and are in **/var/www.** 
To push your database use ./syncdb push
To pull the remote database use ./syncdb pull

If needed, we can create copies of syncdb and modify the syncdb config file for mulitple environments. 

In general, the remote database should be blessed and used to deploy changes. The local database should be used for testing.
