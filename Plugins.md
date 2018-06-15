#  How to create a plugin for word press 
(the code is in the folders)
## Initial setup :
### Setting up the folders.
1. Within the folder "wp-content/plugins" create a new folder.
2. This folder must be unique (check the plugin marketplace).
3. Create a PHP file with the same name as the folder name.

### Setting up the plugin
1. In the PHP file you just created we are going to add the following:
```<?php

/**
 * @package ronantestplugin
 */

 /**
  Plugin Name: ronan test plugin
  Plugin URI: https://github.com/RonanTalboom/TestingWordpress/wiki/Plugins 
  Description: This is a test plugin
  Version: 1.0.0
  Author: Ronan Talboom
  Author URI: http://www.ronantalboom.com
  License: GPLV2
  Text Domain: Ronan-test-plugin
  */
/* 
licesnse
*/
```

## The life cycle of a plugin
### 1. Activation
we also need to register the activitaition hook\
```register_activation_hook( __FILE__, array($ronanTestPlugin, 'activate' ) )```
* The '__FILE__' variablemethod is what file we are using (using '__FILE__' variable indicates its in the same file)
* We must pass an array because we want to use OOP. 
* The "ronantestplugin" variable is the class object with the activate method

This method does the following :
1. generated a customposttype (CPT)
2. flush rewrite rules
3. make wordpress be aware in the database and rewrite the flush rules in database
### 2. Deactivation
we also need to register the deactivitaition hook\
```register_deactivation_hook( __FILE__, array($ronanTestPlugin, 'activate' ) )```
* The '__FILE__' variable is what file we are using (using '__FILE__' variable indicates its in the same file)
* We must pass an array because we want to use OOP. 
* The "ronantestplugin" variable is the class object with the deactivate method
This method does the following :
1. flush rewrite rules
### 3. Uninstall
1. delete CPT
2. delete all the plugin data from the DB.

