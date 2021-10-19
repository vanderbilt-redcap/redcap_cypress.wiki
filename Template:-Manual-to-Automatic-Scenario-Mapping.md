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
            <td align="left" valign="top">

<br>
The Home page is visible with tabs to:
<br><br>

- My Projects
- New Project
- Help & FAQ
- Control Center

Other tabs may be visible dependent on optional system settings.</td>
            <td align="left" valign="top"> 

**Scenario:** Login as administrator

**Given** I am an "admin" user who logs into REDCap 

**When** I visit "/"

**Then** I should see "My Projects"

**And** I should see "New Project"

**And** I should see "Help & FAQ"

**And** I should see "Control Center"
</td>
        </tr>

<tr>
<td align="left" valign="top">Navigate to the Control Center</td><td align="top">The Control Center left sidebar contents include:

- Control Center Home

- Notifications & Reporting

- To- Do List 2

- Dashboard

- System Statistics

- Activity Log

- Activity Graphs

- Map of Users

- Projects

- Browse Projects

- Edit a Project's Settings

- Users

- Browse Users

- Add Users (Table- based Only)

- User Whitelist

- Email Users

- API Tokens

- Administrators & Acct Managers

- Miscellaneous Modules

- Custom Application Links

- Publication Matching

- Dynamic Data Pull (DDP)

- Find Calculation Errors in Projects

- Technical / Developer Tools

- MySQL Dashboard

- API Documentation

- Plugin & Hook Documentation

- System Configuration

- Configuration Check

- General Configuration

- Security & Authentication

- User Settings

- File Upload Settings

- Modules Configuration

- Field Validation Types

- Home Page Settings

- Project Templates

- Default Project Settings

- Footer Settings (All Projects)

- Cron Jobs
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