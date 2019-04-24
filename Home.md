This is a Wordpress Plugin that provides an open-source ticketing portal that works with the Apptivo Cases App, or extensions of the Cases App.

Deploy this plugin onto your Wordpress site, or just harvest the code for Apptivo API examples to customize your own application.

This plugin is designed to work with the matching sample theme here: https://github.com/Apptivo/Apptivo-Portal-Theme

Installation Steps:
1. Copy this plugin code and the linked theme code into your Wordpress folders
2. Rename the included file from "default.config.php" to "config.php" 
3. Update the following details in your config.php file

* API/Access Keys - Find the keys inside of your Apptivo account using this link: https://www.apptivo.com/answers/questions/10413/where-can-i-find-my-api-key-and-access-key
* API_USER_EMAIL - Needs to be an Apptivo user with super user access.  Typically use your own Apptivo email.  Changes are made using this user's name.
* DEFAULT_ASSIGNEE_OBJECT_ID/NAME - You need to select an employee or team here that are in your Apptivo firm.  Then you need to set the proper reference ID for that record.  Default config is set for a team, must change the TYPE_ID option to employee if needed.  This step will require that you navigate in Apptivo and inspect the browser traffic when viewing that employee/team page.
* DEFAULT_STATUS_NAME/SOURCE/PRIORITY - You either need to create these values in your Apptivo configuration, or change the values to match your Apptivo settings exactly.
* PENDING_ACTION_NAME/CLOSED_STATUS*/REOPEN_STATUS* - Similar to above, but these are for the special actions and statuses supported in this portal code.  You'll need to get the ID as well for closed/reopen (for performance reasons at the moment).

Additional settings included that can be left as default and operate fine.  Auth_Method has a few options with Apptivo based authentication, but you also might want to integrate with your own SSO, or your Wordpress user management.  If you want to change how the login page operates, find the function cases_login within apptivoportal-cases.php.


![](https://www.apptivo.com/wp-content/uploads/2019/04/acportal.png)

