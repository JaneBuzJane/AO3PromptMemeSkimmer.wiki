## Why do I get an error when the spreadsheet is generated telling me the tab name was invalid? 
Excel (or any .csv editing application) typically has a character limit to sheet tabs. The default action of the application is to name the tab after the prompt meme. If your prompt meme name is too long, then it will not fit in the tab's character limit, and you'll get an error. You can safely click "Recover" - your data will all be there as normal, and you can name the tab something else. 

![image](https://user-images.githubusercontent.com/23597622/154605640-129eb30b-e89b-4f25-835b-d8def7393090.png)

## Summaries in the Summary column are just one huge block.
This is a limitation of comma-separated value files. They do not allow new line characters (`\n`) to be inserted into the sheet, so summaries will always be one block instead of what you see on the archive.

## Someone entered HTML in their Summary or Title, but it isn't pulled into the spreadsheet. 
This is intentional! We strip HTML from the Summary and Title fields when we put the values into the .csv file. If folks browsing the spreadsheet would like to see the prompt as the prompter intended, they can use the Prompt URL field to open the prompt on the archive.

## I allow Dear Creator letters in my meme, but the field is not pulled into the spreadsheet. 
This is intentional. Since the spreadsheets could be made publicly available anywhere on the internet, we wanted to limit the availability of any information that may be considered personal or identifying. Additionally, Dear Creator letters aren't often used in prompt memes - they're more common in exchanges. If there is interest in adding this feature, it will be considered. 