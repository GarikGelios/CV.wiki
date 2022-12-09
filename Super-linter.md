[github.com/github](https://github.com/github/super-linter)

1. Create a folders in project root <br>
```
|-.github/
  |-linters/
    |-markdown-lint.yml
    |-.stylelintrc.json
  |-workflow/
    |-linter.yml  
```
2. In linte.yml add [connecting with GitHub Action Workflow](https://github.com/github/super-linter#example-connecting-github-action-workflow)
3. Add in `linters/` folder [basic template](https://github.com/github/super-linter/tree/main/TEMPLATES) and setup it for your needs

## Stylelint in VSCode

![image](https://user-images.githubusercontent.com/14859611/206700879-bb2449ba-6fb6-42e7-9761-e9aeb45b5539.png)

1. Install the extension from Extension Marketplace (icon in vscode sidebar)
2. Edit extension configuration (ope in vscode extension page and click gear-icon > click Edit in settings.json)
3. Add config and some rules
```
"stylelint.config": {
    
    "extends": "stylelint-config-standard-scss",
    "rules": {
      "no-empty-source": null,
      "no-missing-end-of-source-newline": null,
      "max-line-length": [
        300,
        {
          "ignore": [
            "comments"
          ]
        }
      ],
      "selector-combinator-space-after": "never",
      "selector-combinator-space-before": "never"
    }
  },
```
4. Check and add, if necessary, file extensions required for snippet and validation
![image](https://user-images.githubusercontent.com/14859611/206700790-0dec1bbb-6031-412d-8846-0e58fa588c01.png)

