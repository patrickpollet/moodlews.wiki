## Background :

Historically, OKTech WS was created as a contributed plugin and was not meant at all to be called from Moodle core API. Back in 2007, there was no official Web Services in Moodle core and the concept of 'local plugin' was not well documented.

It is now possible to use OKTech in two ways, eventually simultaneously :

**The historical way**, based on a standard WSDL, recognized by most programming languages (java, python, php...). In the way, SOAP clients consult the current WSDL (available at http://yourmoodle/wspp/wsdl_pp2.php) to build a stub to access to available operations and several helper classes to marshall input and output datatypes. And in REST mode, operations are directly available by a call to http://yourmoodle/wspp/service_pp2.php with the appropriate HTTP parameters (at least wsfunctionname, wsformatout are required). In both cases the normal workflow is to call :


* first : the login operation, with a login/password pair , that will return a couple id/sessionkey.
* then one or more operation, sending back to couple id/sessionkey plus the parameters required by that operation
* finally a call to operation logout , the 'close the session'.

* alternatively in REST mode, the target operation can be directly called (in 'singleshot mode') by supplying a valid wsusername/wspassword pair.


It is now possible to include most(*) of the OK Tech operations to the list of functions available under the new Moodle 2.0 Web Services infrastructure. In that case the historical login/logout mechanism of OKTech is bypassed and authentication must be performed by the Moodle 2.0 way, that is by sending either an wsusername/wspassword couple or a wstoken value to Moodle 2.0 Web Service entry points :

* in REST either http://yourmoodle/webservice/rest/simpleserver.php 

* or http://yourmoodle/webservice/rest/server.php 

* in SOAP  either http://yourmoodle/webservice/soap/simpleserver.php 

* or http://yourmoodle/webservice/soap/server.php 

## Installation in Moodle 2.0 WS API :

## Current limitations : ##