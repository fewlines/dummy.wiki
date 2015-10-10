# First steps

To create a new project using fewlines, you are able to do it in **2 ways**:

1. Using the dummy project (recommended)
1. Setting it up manually, without any enironment variables

***

## 1. Setting up your project with the dummy project

First, clone the dummy repository:

> https://github.com/fewlines/dummy.git

To get all necessary submodules use:

```git
git submodule update --init
```

After setting up your virtual host, you can access the page.  
You are going to see something like this:
	
![Default view](http://abload.de/img/default-layoutxrubh.png)

***

If you see this, you are ready to **create your project**.

***

## 2. Setting up your project manually

First, you have to create an empty folder. This will be your project folder.
To tell the framework which directories to use we need to set some environment variables first, which are constant.

**Here is a list of all directory constants:**

```
ROOT_DIR 
 -> The directory of you project (mostly __DIR__)

ETC_PATH 
 -> A folder where all the assets, template, etc.

LIB_PATH
 -> The path to the libraries (php, js, etc.)

CONFIG_PATH
 -> The location of the config files (xml)

CORE_CONFIG_PATH (Optional)
 -> Core config files

SHARE_CONFIG_PATH (Optional)
 -> Share config files

LIB_PHP
 -> All PHP libraries

LIB_PHP_TP
 -> The third party libraries for PHP

TPL_PATH
 -> The location of the templates (views, layouts)

LAYOUT_PATH
 -> Layouts of each project

VIEW_PATH
 -> Views for each layout

LOCALE_PATH
 -> The location of all translation files
```

**Here is a list of all config constants:**

```
LAYOUT_FILETYPE
 -> Should be: phtml

VIEW_FILETYPE
 -> Should be: phtml

DEFAULT_ERROR_VIEW
 -> The name of the error view

DEFAULT_LAYOUT
 -> The name of the default layout

EXCEPTION_LAYOUT
 -> The name of the exception layout

DEFAULT_PROJECT_ID
 -> Should be: fewlines

DEFAULT_PROJECT_NAME
 -> Should be: Fewlines framework

DEFAULT_PROJECT_NS
 -> Should be Fewlines\Core

AUTLOADER_LC
 -> Class and method for the autoloader (Namespace\To\Autoloader::method)

BOOTSTRAP_RL_NS
 -> Should be: \Application\Bootstrap

CONTROLLER_V_RL_NS
 -> Should be: \Controller\View

VIEW_HELPER_RL_NS
 -> Should be: \Helper\View

HTTP_METHODS_PATTERN
 -> Regular expression pattern of the http methods which can be used for the router.
 -> Can be: /get|post|put|delete|any/

URL_LAYOUT_ROUTE
 -> Default layout for the router.
 -> Can be: /view:index/action:index

DEVELOPER_DEBUG
 -> Determines if the debugging should be turned on

ERROR_HANDLER
 -> This will use the error handler of the 
 -> framework to catch errors and exceptions

DEFAULT_LOCALE
 -> Default locale folder to use

DR_SP
 -> Seperator of the dirs. 
 -> Should be: /
```

Next step is to set the new include paths for the autoloader:

```php
set_include_path(
	implode(PATH_SEPARATOR, array(LIB_PHP, LIB_PHP_TP, get_include_path())));
```

The framework needs a global function which returns the config paths 
in a 2 dimensional array:

```php
function getConfig() {
    return array(
    	array(
    	    'dir'  => CORE_CONFIG_PATH,
    	    'type' => 'xml'
    	),
        array(
    		'dir'  => SHARE_CONFIG_PATH,
    		'type' => 'xml'
    	)
    );
}
```

To use the autoloader from the framework:

```php
require_once 'Fewlines/Core/Autoloader/Autoloader.php';
spl_autoload_register(AUTLOADER_LC);
```

Optionally, you can set a debug function. Here is a default debug function,
called “pr”:

```php
function pr($input) {
    echo '<pre>';
    if(is_bool($input)){var_dump($input);}
    else{print_r($input);}
    echo '</pre>';
}
```

**Starting the application**

To start the application you need to create an object of it and call the bootstrap method before running the application. For example: 

```php
(new \Fewlines\Core\Application\Application)->bootstrap()->run();
```

At this point you nearly have a running website, this framework provides a own error handling and you need to define a layout and views for this error handler. To realize this you have to create a default project, which is called “fewlines”. You’ve just set the options for this project by using the constants “DEFAULT_PROJECT_*”. 

To do this you have to create a layout folder named “fewlines” in the folder LAYOUT_PATH. You need a layout called “exception.phtml” and a view in the folder VIEW_PATH called “index.phtml”. Later your structure will look like this:

```
|- layout
   |- fewlines
      |-> exception.phtml
|- view
   |- fewlines
      |- exception
         |- exception
            |-> index.phtml
```

**Note**: Look a the dummy project to know how to get information about the exception thrown in the view.

***

Now you are ready to **create your project**.