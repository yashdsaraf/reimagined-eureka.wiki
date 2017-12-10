# Plug n’ Code

Plug n’ Code is a web application which aims to provide a pluggable and dynamic development environment with a clean and easy to use and user interface.

## Why Plug n’ Code?
 
There are many solutions out there which enable the users to run simple or slightly advanced projects online, but all of them run short when it comes to these issues,

No support for user built plugins, thus rendering the project non-extensible

In Plug n’ Code, any user after going through a minimal authentication process, can create and publish a plugin in the marketplace to add support for a specific language. This enables the users to go beyond the pre-defined capabilities of the application.
Also, each plugin goes through a thorough screening process to ensure no harmful or ill-intended code goes into the system. It goes through automated tests to test the structure of the plugin, it is then tested by the admins to test the functionality provided by the plugin.

No support for complex execution environments with multiple languages

In Plug n’ Code the goal is to provide pre-defined environments as well as the option to tailor the execution environment specific to the project’s needs.

No support for secure execution of code

Each build of a project in Plug n’ Code runs on a separate isolated docker instance to make sure no system specific issues interfere with the job. This also ensures safety of the project data and all kinds of output or logs are directly forwarded to the user’s browser window without being persisted in any kind of data storage medium.


## Objectives & Scope:

* To provide project creation in any of the supported execution environments.
* To provide creation of complex execution environments using multiple languages and custom build scripts.
* To provide multiple file creation, editing or deletion functionalities.
* To execute project on the server and show output and logs to the user.
* To save files offline, on cloud or on a VCS repository.
* To facilitate sharing of code snippets via direct URLs.
* To provide searching and installation of plugins from the marketplace.
* To provide developer access key to users to create plugins (only for registered users).
* To provide multiple editor themes.


## Modules:

### Registration and login
**a. Registration**

In this submodule, users enter their details such as their full name, e-mail ID, username (if any), password, etc. Only password hashes are stored in the database, passwords are never stored.

**b. Login**

In this submodule, users enter their username and password. The password is then hashed and the details are checked in the database, on a successful match a user is logged in.
Forgot password functionality is provided where user will receive an authentication e-mail through which they can login and change their password, as well as remember login functionality is included where user’s credentials will be stored in cookies.

### Admin and users
**a. Admin**

In this submodule, granting permissions will be handled, such as granting developer access to a normal user, approving a plugin to be published in the marketplace, etc.
This module will also have access to user, plugin and project stats.

**b.Users**

Types of users:

_Guest user:_
* A guest user will have limited access to the functions of the app.
* A guest user can create a project, execute the project on server, install plugins and share a file or a real code snippet. To save the project registration is required.
* Session won’t be saved for a guest user, i.e they will have to recreate their projects or reinstall their plugins once the app is exited.

_Normal user:_
* A normal user will have complete access to the app except creation of plugins and publishing plugins in the marketplace.
* A normal user can request developer access from the admin to get access to the above functions.

_Developer:_
* A developer is any normal user who has been granted developer access by the admin.
* A developer will have complete access to the functions of the app.

### Execution environment

* By default the users will be provided a set of languages to be set as an execution environment for their current project.
* Complex execution environments with multiple languages and custom build scripts can be created by the user.
* New languages can be published (with appropriate rights) or installed as plugins.

### Plugins
* Plugins will be used to add new languages to a user’s workspace.
* Plugins can be installed from the marketplace by any user, and details of the plugins will be saved in the user’s project directory itself.
* To create plugins a user needs to request developer access from the admin.
* Before publishing a plugin in the marketplace, it needs to be verified by the admin.
* A plugin can be deleted by its developer or by the admin.

### Projects
* A single user can create multiple projects without requiring any special permission.
* Each project needs to be assigned an execution environment at the time of creation.
* Users can also share a file or a code snippet from a project via a shareable link.
* A project can be saved (only by logged in users) offline, on the cloud, or on a VCS repository.

### Marketplace
* Here all the published plugins will be available for installation.
* Each plugin will have its developer’s name and a unique developer signature.
* Plugins can be published only if they are approved by the admin, and can be deleted by the plugin’s developer or admin.

## Hardware / Software to be used: 
### Server:
* Windows _7 or above_
* 2GB RAM
* JDK 1.8
* Node.js & NPM
* Ruby 
* Oracle 11g XE 
* Docker
* Firefox, Chrome, Edge, IE (>v9) or any other modern browser with JS ES6 or cross browser polyfill support

### Client:
* 512MB RAM
* 512Kbps internet connectivity
* Desktop: Firefox, Chrome, Edge, IE (>v9) or any other modern browser with JS ES6 or cross browser polyfill support
* Mobile: Android (>4.1) or IOS (>v7)
## Technologies used:
### Frontend:
* HTML5
* CSS3 (SASS)
* Angular
* Semantic UI
### Backend:
* Java
* Oracle DB
* Maven
* Hibernate 
* Spring MVC

## Testing Technologies used:
**Static**
* Informal
* Walkthrough
* Peer review
* Inspection

**Dynamic**

_Unit testing_
* For angular using karma 
* For java (yet to decide)

_End to end testing_
* For angular using Protractor 
* For java (yet to decide)

_Integration testing_
* For java (yet to decide)

_Acceptance testing_
* For java (yet to decide)

## Conclusion:
### Contribution:
* A portable and platform independent development environment. 
* Overcomes hardware bottlenecks of the client machine by executing code on the server.
* Customizable execution environment according to project’s needs. 

### Limitations
* GUI applications are not supported. 

### Bibliography:
* Idea references: https://www.tutorialspoint.com, http://jsfiddle.net
* Angular: https://angular.io
* Spring: http://websystique.com
* Sass: http://www.sass-lang.com
