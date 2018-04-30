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

# Making Layouts
Our layouts are created in Twig as views in the `impact/views` directory. The basic page is created in the template.php files (e.g. page.php) and opens a basic Timber loop, some of the page specific HTML, and then references a file called flex.php.

Flex.php is a giant loop that goes through the Advanced Custom Fields flexible content layouts and pulls out the field names and appends them to an object that is ultimately passed back to the view. It also handles any of the logic needed to create the object for the view (e.g. if you needed to build an array for the view to iterate through it is done in php). It looks like this:
`<?php
$contextOld = $context;
if (have_rows('site_layouts')) {
  while (have_rows('site_layouts')) {
    the_row();

    //Section Title Layouts

    //Plain Section Title Field
    if (get_row_layout() == 'section_title') {
      $context['bg'] = get_sub_field('background_color');
      $context['title'] = get_sub_field('title');

      //Eval if there is a subtitle and handle cases where another section may have one
      if (get_sub_field('subtitle')) {
        $context['subtitle'] = get_sub_field('subtitle');
      }
      else {
        $context['subtitle'] = false;
      }

      //Render the view
      if (get_sub_field('remove_top_padding') == 'no') {
      Timber::render('/views/partials/padding.twig', $context);
      }
      Timber::render('/views/partials/section-title.twig', $context);
      if (get_sub_field('add_bottom_padding') == 'yes') {
      Timber::render('/views/partials/padding.twig', $context);
      }
      $context = $contextOld;
    }

    //Swap Text Layout Field
    if (get_row_layout() == 'swap_text' ) {
        $context['bg'] = get_sub_field('background_color');
        $context['title'] = get_sub_field('lead_sentence');
        $list = get_sub_field('list');

        //Break the list by commas, pair it with an array of length, and then find the longest word
        $listArray = explode(",",$list);
        function listsort($a,$b){
          return strlen($b)-strlen($a);
        }
        usort($listArray,'listsort');

        $context['longestWord'] = $listArray[0];
        $sortList= [];

        foreach ($listArray as $li) {
          $sortList[] = $li;
        }
        $context['list'] = implode(",",$sortList);

        //Get the first item in the list for screen readers and SEO
        $context['first'] =$context['longestWord'];

        //Render the view
        if (get_sub_field('remove_top_padding') == 'no') {
        Timber::render('/views/partials/padding.twig', $context);
        }
        Timber::render('/views/partials/swap-text.twig', $context);
        if (get_sub_field('add_bottom_padding') == 'yes') {
        Timber::render('/views/partials/padding.twig', $context);
        }
        $context = $contextOld;
    }


A view would look like this:


`{% block swapText %}
<div class="{{bg}} ">
  <div class="container--narrow section px-1">
    <div class='relative'>
      <h1 class="m-0 md-h2 fit-absolute">
        {{title}}
        <span data-swap-text="{{list}}" class="color-blue-1 fade-in-quick italic">
          {{first}}
        </span>
      </h1>
    </div>
    <h1 class="m-0 md-h2 invisible">
      {{title}}<span class="italic">{{longestWord}}</span>
    </h1>
  </div>
</div>
{% endblock %}`

This allows for compartimentalized code and for pages to be rapidly developed from wireframe to production while ensuring the style follows suit.

We also take advantage of Twig's macro functionality to recycle componenets of a view quickly. Take this example:
{% import '/views/macros/text-box-over-image.twig' as tboi %}
`<div class="{{bg}} section">
  <div class="flex flex-align-center max-width-3 mx-auto pb-3 md-pb-2">
    {% for icon in icons %}
    {% if icon.iconText != "" %}
      {% set color = loop.first ? 'orange' : 'blue' %}
      <div class="js-carousel__icon transition cursor-pointer px-2 md-px-1 col-3 hover-underline-parent center color-{{color}}-1">
        <i class="xx-large md-x-large sm-large icon-type-lg {{icon.icon}}"></i>
        <p class="bold mb-0 uppercase tiny kern hover-underline-child">{{icon.iconText}}</p>
      </div>
      {% endif %}
    {% endfor %}
  </div>
  <div class="{{bg}}">
    {% for icon in icons %}
    {% if icon.iconText != "" %}
      <div class="js-carousel__slide {{loop.first ? '' : 'hide'}}">      {{tboi.textBoxOverImage(icon.image,icon.iconText,icon.text,icon.link,icon.linkText, 'right')}}
      </div>
      {% endif %}
    {% endfor %}
  </div>
</div>`

The macro here, `tboi`, takes a few arguments (image, icon text, text, link, link text, and position. We built an array of icons in php that were passed into the view. The view loops over the array and then calls the macro to handle the code. This allows us to use tboi (text box over image) in many places. That macro looks like this:

`{% macro textBoxOverImage(image,title,text,link,linkText,side) %}
  <div data-in-view="false" class="container clearfix px-1 sm-px-0 relative textBoxOverImage textBoxOverImage--{{side}}">
    <div class=" textBoxOverImage__image">
      <div class="aspect aspect-2x1">
        <div style="background-image: url('{{TimberImage(image).src}}')" class="bg-cover bg-scrim">
        </div>
      </div>
    </div>
    <div class="textBoxOverImage__textBoxWrapper">
      <div class="inline-block bg-white sh-1 md-p-1 p-2 textBoxOverImage__textBox">

          <h2 class="mt-0 color-blue-1">{{title}}</h2>

        <p class="pb-05">{{text|striptags}}</p>
        <a href="{{link}}" title="Empowering Community Health Workers Like Janat" class="btn btn--orange"> {{linkText}}</a>
      </div>
    </div>
  </div>
{% endmacro %}`

For our purposes, we define the fields for each layout as a new flexible field option. The flexible fields are avaibale globally so that site content is always easy to build. 

# AWS Documentation
We operate two servers: mcprod and mcdev for production and development, respectively. They are largely the same though they are managed slightly differently to reflect that dev servers are a little more open and production needs to be locked-down.

## Connecting to a Server
In your local `~/.ssh` directory create a file called `config`
Config should look like this:
`Host mcdev
    User ubuntu
    HostName 35.163.72.78
    IdentityFile ~/Keys/rs.pem
    ForwardAgent yes

Host mcprod
    User ubuntu
    HostName 52.40.35.22
    IdentityFile ~/Keys/rs.pem
    ForwardAgent yes
`
In your local machine you should have the file ~/Keys/rs.pem file (ask a developer for it). The file permissions may need to be set to 400.

Connecting to the server is as simple as ssh mcdev or ssh mcprod

## Downloading WordPress
WordPress is managed by WP-CLI. To install WordPress on mcdev, you:
1. cd /var/www/html
2. Either mkdir new-project or cd-exsisting-project
3. Ensure you are in the right project directory if you created a new directory.
4. wp core download

For mcprod you'd make the directory in /var/www/production or /var/www/staging

## Creating the WP User
To make a new WP site, you need to create the new SQL user. The passwords keys for dev and prod are in the masterkey file (ask a developer for a copy)

1. mysql -u root -p
2. Enter your password
3. CREATE USER 'username'@localhost IDENTIFIED BY 'apasswordyoumakeup';
4. CREATE DATABASE projectname;
5. GRANT ALL PRIVLIGES on projectname.* TO 'username'@localhost;

## Configuring WordPress
In the scope of the directroy you downloaded WordPress in:
1. wp core config --dbname=projectname --dbuser=username --dbpass=apasswordyoumakeup --dbhost=localhost
2. Push your database up using syncdb to the right server

## Vhosts
On dev, all of the sites vhost files are in /etc/apache2/sites-enabled/000.default.conf. Just add a new entry copying the pattern for an existing entry for each new site.

On prod, all of the sites are controlled by modensite. You'll create a new vhost file in /etc/apache2/sites-available and you sudo a2ensite to turn it on and sudo service apache2 restart to reboot the server.



# Managing Git
To manage our codebase, we use a modified version of the classic gitflow workflow. Github is the single source of truth for the status of any repository. The master branch should always reflect the currently deployed production code while dev should reflect the currently deployed development code.

## Pushing Commits
Each commit should be along a non-required branch named after the Jira ticket. Once the code passes AC locally, a pull request should be sent against the correct base branch. The repository manager should check the work locally to confirm AC is met. If so, the code should be merged in to the base branch and other developers should work on merging the new base branch into the current work. Merge conflicts should be resolved locally before any new commit comes up as much as possible.

## Deploying Code
Each server has a /Repos directory. Inside of each is a subfolder for our projects. These repos use a post-recieve hook (located in /hooks) to montior commits and deploy code. You'll need to add the server as a git repository on your project (git remote add dev username@server-ip/Repos/project, for example).

Then you'll just need to git push dev once you're ready to commit. 

After creating the hook, you'll need to push your code to the new repo and do a checkout on the correct branch to get the repo to have the right HEAD location.
