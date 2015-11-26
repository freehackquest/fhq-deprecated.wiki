look html: http://freehackquest.com/api/?html

API-Functions will be handling parameters GET or POST (anything which you will be used)

2. Security

Methods for login, logout, registration and restore password.

  2.1. Login
   Method for login user in the the system.
   Method access for all.

   URL:
     * http://freehackquest.com/api/security/login.php
     * In future: http(s)://api.freehackquest.com/security/login/

   Input prameters:
     * email - string, required, Identificator of the user
     * password - string, required, Password of a user
     * client - string, optional, Indentifier for frontend 

   Errors:
     * 1001 Parameter email was not found
     * 1316 Parameter password was not found
     * 1002 email or/and password was not found in system 

  2.2. Logout

  2.3. Registration

  2.4. Restore password

3. todo