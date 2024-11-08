# VS Code

https://code.visualstudio.com/

Supports Gherkin and JavaScript syntax.


### **Recommended Extension**


Cucumber:

![Screen Shot 2024-11-08 at 11 08 04 AM](https://github.com/user-attachments/assets/721f8350-8cf5-49f9-8217-647b684ed5ee)

**Prerequisite:** Assuming starting point of `redcap_cypress_docker` folder:

![Screen Shot 2024-11-08 at 10 46 18 AM](https://github.com/user-attachments/assets/dd49141d-a27e-4327-a023-fc18467d033a)

They key settings for picking up **Step Definitions**:
```
      "cucumber.features": [       
        "redcap_cypress/redcap_rsvc/Feature Tests/**/*.feature", //These are the RSVC features
        "redcap_cypress/cypress/features/*.feature" //Standard feature folder
      ],
      "cucumber.glue": [
        "redcap_cypress/node_modules/rctf/step_definitions/*.js", //This is where the step definitions are
        "redcap_cypress/node_modules/rctf/step_definitions/support/*.js", // This picks up the parameter types - VERY important
       ],
```

Overall, here is a recommended `settings.json`

```
{
    "editor.renderWhitespace": "all",
    "editor.experimentalWhitespaceRendering": "font",
    "workbench.colorTheme": "Visual Studio Light",
    "window.zoomLevel": 1,
    "workbench.iconTheme": "material-icon-theme",
    "terminal.integrated.fontFamily": "Monospace",
    "editor.fontFamily": "Helvetica, Arial",
    "editor.fontSize": 14,
    "editor.fontWeight": "normal",
    "editor.tokenColorCustomizations": {
        "textMateRules": [
          {
            "scope": ["string.quoted.double.json.comments"],
            "settings": {
              "foreground": "#000"
            }
          },
          {
            "scope": ["keyword.language.gherkin.feature"],
            "settings": {
              "foreground": "#4949a5",
              "fontStyle": "bold"
            }
          },
          { 
            "scope": ["comment.line.number-sign"],
            "settings": {
            "foreground": "#666" // Light gray color
            }
          },
          {
            "scope": ["string.quoted.double"],
            "settings": {
              "foreground": "#302cb5",
              "fontStyle": "bold"
            }
          },
          {
            "scope": ["string.language.gherkin.scenario.title.title", "string.language.gherkin.feature.title"],
            "settings": {
              "foreground": "#3c3c3c",
              "fontStyle": "bold"
            }
          }
          // Add more customizations for other scopes if needed
        ]
      },
      "workbench.colorCustomizations": {
        "activityBar.background": "#aaa",
        "sideBar.background": "#fbfbfb",
        "editorError.foreground":   "#ff000088",
        "editorWarning.foreground": "#ff000088",
        "editorWarning.background": "#f6ebbc",
        "editorInfo.foreground":    "#ff000088",
      },
      "workbench.editor.enablePreview": false,
      "git.ignoreLegacyWarning": true,
      "cucumber.features": [       
        "redcap_cypress/redcap_rsvc/Feature Tests/**/*.feature",
        "redcap_cypress/cypress/features/*.feature"
      ],
      "cucumber.glue": [
        "redcap_cypress/node_modules/rctf/step_definitions/*.js",
        "redcap_cypress/node_modules/rctf/step_definitions/support/*.js",
      ]
}
```

