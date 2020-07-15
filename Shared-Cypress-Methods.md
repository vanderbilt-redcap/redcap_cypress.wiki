These are the shared methods added into the REDCap Cypress Test Framework and available to you via this repository.

They'll assist you in testing REDCap.


Some shared helper methods are generic and could be used on any kind of test.  Others are specific to the core tests that we're writing.


***


### **Generic Shared Methods**

These are the methods that are helpful to all types of tests of REDCap.  (They are not specific to tests of projects, plugins, hooks, modules, or core testing initiative.)  

### **Location of Generic Methods**
https://github.com/aldefouw/redcap_cypress/blob/master/cypress/support/commands.js


* **visit_version** - visit a REDCap page that requires a specific version number in the URL

* **visit_base** - visit a REDCap page that does not require a specific version in the URL

* **set_user_type** ( admin, standard) - set the current user session to an admin user or a standard user

* **mysql_db** - inject a custom SQL seed into the database

* **upload_data_dictionary** - provides an automated method to upload a data dictionary

* **upload_file** - provides a means of uploading a file to REDCap

* **edit_field_by_label** - 

* **select_checkbox_by_label** -


***

### **Core Shared Methods**

These are methods that are helpful to the core tests written for REDCap validation package.  They are methods that are specific to this type of testing.


### **Location of Core Methods**
https://github.com/aldefouw/redcap_cypress/blob/master/cypress/support/core/commands.js

* **contains_cc_link**

* **find_online_designer_field**

* **compare_value_by_field_label**

* **select_field_by_label**

* **initial_save_field**

* **save_field**

* **add_field**

* **add_users_to_project**

* **add_users_to_data_access_group**

* **check_column_sort_values**

* **check_column_sort_classes**

* **check_column_sort_titles**

* **visible_projects_user_input_click_view**

* **visible_projects_user_input**

* **select_record**

* **get_project_table_row_col**

* **require_redcap_stats**  
