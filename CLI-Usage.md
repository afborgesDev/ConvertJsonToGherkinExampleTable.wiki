Parameters list:
| Long name  | Short name | Required | Used for                                                     | Behavior                                               |
| :--------- | :--------: | :------: | :----------------------------------------------------------- | :----------------------------------------------------- |
| jsonFile   |    jfl     |  false   | Determine a JSON file to be converted                        | This parameter override the folder one                 |
| jsonFolder |    jfr     |  false   | Determine a folder to get all JSON files to be converted     |                                                        |
| destFolder |            |  false   | Determine where will be the output file after the convention | If it wasn't set, then the result will go to clipboard |
| fromclp    |    fclp    |  false   | Determine if the payload lives at the clipboard              | this parameter override the file and folder            |

Usage example:
```bash
CLI --fromclp
```
