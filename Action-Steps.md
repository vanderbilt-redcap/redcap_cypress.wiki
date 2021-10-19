### Manual to Automatic Scenario Mapping


<table width="100%">
    <thead>
        <tr>
            <th width="25%">Manual Action Step</th>
            <th width="25%">Manual Expected Results</th>
            <th width="50%">Automatic Scenario</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="left" valign="top">Login as administrator</td>
            <td align="left" valign="top">The Home page is visible with tabs to:


My Projects
New Project
Help & FAQ
Control Center

Other tabs may be visible dependent on optional system settings.</td>
            <td align="left" valign="top"> **Scenario:** Login as administrator<br><br>**Given** I am an "admin" user who logs into REDCap <br>**Then** I should see "My Projects"<br>**And** I should see "New Project"<br>**And** I should see "Help & FAQ"<br>**And** I should see "Control Center"</td>
        </tr>

<tr>
<td align="left" valign="top">Navigate to the Control Center</td><td align="top">The Control Center left sidebar contents include:

<br><br><br>Control Center Home<br>Notifications & Reporting<br>To-Do List 2<br>Dashboard<br>System Statistics<br>Activity Log<br>Activity Graphs<br>Map of Users<br>Projects<br>Browse Projects<br>Edit a Project's Settings<br>Users<br>Browse Users<br>Add Users (Table-based Only)<br>User Whitelist<br>Email Users<br>API Tokens<br>Administrators & Acct Managers<br>Miscellaneous Modules<br>Custom Application Links<br>Publication Matching<br>Dynamic Data Pull (DDP)<br>Find Calculation Errors in Projects<br>Technical / Developer Tools<br>MySQL Dashboard<br>API Documentation<br>Plugin & Hook Documentation<br>System Configuration<br>Configuration Check<br>General Configuration<br>Security & Authentication<br>User Settings<br>File Upload Settings<br>Modules Configuration<br>Field Validation Types<br>Home Page Settings<br>Project Templates<br>Default Project Settings<br>Footer Settings (All Projects)<br>Cron Jobs

</td>

<td align="left" valign="top">

**Scenario:** Control Center contains the appropriate links

**Given** I am an "admin" user who logs into REDCap 

**And** I click the link labeled "Control Center"

**Then** I should see "Control Center"

**And** I should see "Notifications & Reporting"

.... </td></tr>

<tr><td>Run the Configuration Check in the Control Center’s System Configuration group.</td><td>The Basic and Secondary test results appear. Green indicates the check passed. Yellow or red indicates an issue to be reviewed or resolved.</td><td></td></tr>
    </tbody>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       