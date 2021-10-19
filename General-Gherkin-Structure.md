## Typical Scenario Structure in Terms of Gherkin Keywords

`Given .... < condition >`

`When ... < some action >`

`Then ... < assertion >`

`And ... < additional [assertions, actions, conditions] >`


## Multiple Conditions, Actions, Assertions

Thus, when you have multiple conditions, actions, or assertions in a row:

### Given 
`Given .... < condition >`

`And ... < additional condition >`

### When
`When .... < action >`

`And ... < additional action >`

### Then 
`Then .... < assertion >`

`And ... < additional assertion >`

## Concrete Examples

### Given 
`Given I am an "admin" user who logs into REDCap`

`And I visit "/"`

### When
`When I visit "Control Center"`

### Then 
`Then I should see "Control Center"`