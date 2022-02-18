Welcome to the FAQs! Here I attempt to anticipate and answer some questions that may come up about this application. 

## Can you see what username and password I put in the app? 
No, I cannot. This information is entirely local to your machine. I have no way of seeing it, fetching it, etc. 

Each time you start the app, the username and password that you used the last time will appear. ⚠This information is stored in a plain text configuration file located at `\Claim Skimmer\bin\Debug\net5.0-windows`. You can open that file in a plain text editor like Notepad or WordPad and delete the values stored after the `=` sign if you do not want those values to appear. (But they will be stored again, of course, next time you enter them in the app window.)

![image](https://user-images.githubusercontent.com/23597622/154605216-8441ebcd-59cd-43f0-8eee-b6dde27c9ab8.png)

## Why do I get an error when the spreadsheet is generated telling me the tab name was invalid? 
Excel (or any .csv editing application) typically has a character limit to sheet tabs. The default action of the application is to name the tab after the prompt meme. If your prompt meme name is too long, then it will not fit in the tab's character limit, and you'll get an error. You can safely click "Recover" - your data will all be there as normal, and you can name the tab something else. 

![image](https://user-images.githubusercontent.com/23597622/154605640-129eb30b-e89b-4f25-835b-d8def7393090.png)

## I don't have Visual Studio, but I still want to use this tool. Can I? 
Yes! You can [download a pre-built version](https://github.com/JaneBuzJane/AO3PromptMemeSkimmer/wiki/Download-pre-built-version). 

## Who can use this tool? 
Anyone! The tool was built for prompt meme administrators in mind, but people who'd just like to browse the meme more easily can also use it. If you're a prompt meme administrator, it may be worth hosting a public-facing version of the spreadsheet for people to browse. 

## Do I have to use Excel to open this spreadsheet?
Nope! This program generates a comma-separated values file, which is not exclusive to Excel. You can import this sheet into cloud-based software like Google Sheets or Zoho Sheets without ever opening it in Excel.

## Does this application follow the AO3's Terms of Service? 
Yes! Per AO3, they [do not have a policy against bots or scraping](https://archiveofourown.org/tos_faq?language_id=en#nifty_formatting). Additionally, this application waits five seconds between page requests.

