# Approach
Our approach is based off the model, view, controller methodology. Our implementation is based on the following core technologies:
* WordPress and the following plugins
* * Advanced Custom Fields (ACF)
* * Timber
* * CPT-UI
* * WP-CFM
*  Twig 
* Node
* PostCSS

## WordPress
WordPress and its underlying database are the model. The model is controlled by the natural fields in the database the user interacts with as well as the creation of custom fields in ACF and custom post types and taxonomies using CPT-UI.

The model's presentation is viewed by the theme's core files which are split into two realms: backend and frontend code. The backend code is the php files for the templates and is where all of the logic for that template is written. Queries against the model and made there. The frontend code is run by using the Timber plugin which implements the Twig templating engine. Templates are created by passing off queried objects in the backend code to Twig for markup. Between Twig and the site's compiled CSS and javascript, the code should be written as DRY as possible. 

The core theme and plugin files are all put under version control with Git. Additionally, WP-CFM is used to push and pull configuration file changes between environments and is version controlled. ACF exports and inputs its configurations as a JSON file and is also put under version control.

## FED Build
Our frontend build is run by a node watch script in the src directory of the theme file. Where possible, the code should be broken into logical reusable components. The CSS is implemented using PostCSS' compiling of the CSS Next syntax. The methodology should follow BEM standards. All of the CSS is built by Node and is under version control.


