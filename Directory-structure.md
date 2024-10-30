# dirs structure:

- config: holds configurations
- src: contains php code
- bin/console
- public: Document root, public accessible
  - index.php, first file executed for each req.
    main purpose of the public/index.php  main PHP file that your web server executes at the start of every request, acting as the front controller.
- var
  - cache
  - log


# Src folder  
namespace for src folder: App\ -> defined inside composer.json  

What does contains: 
 - Controller folder

# config
## packages
Contains all yaml files for the configuration of packages
## routes
