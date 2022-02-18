Welcome to the FAQs! Here I attempt to anticipate and answer some questions that may come up about this application. 

## Can you see what username and password I put in the app? 
No, I cannot. This information is entirely local to your machine. I have no way of seeing it, fetching it, etc. 

Each time you start the app, the username and password that you used the last time will appear. ⚠This information is stored in a plain text configuration file located at `\Claim Skimmer\bin\Debug\net5.0-windows`. You can open that file in a plain text editor like Notepad or WordPad and delete the values stored after the `=` sign if you do not want those values to appear. (But they will be stored again, of course, next time you enter them in the app window.)

![image](https://user-images.githubusercontent.com/23597622/154605216-8441ebcd-59cd-43f0-8eee-b6dde27c9ab8.png)

## Why do I get an error when the spreadsheet is generated telling me the tab name was invalid? 
Excel (or any .csv editing application) typically has a character limit to sheet tabs. The default action of the application is to name the tab after the prompt meme. If your prompt meme name is too long, then it will not fit in the tab's character limit, and you'll get an error. You can safely click "Recover" - your data will all be there as normal, and you can name the tab something else. 

![image](https://user-images.githubusercontent.com/23597622/154605640-129eb30b-e89b-4f25-835b-d8def7393090.png)

## Summaries in the Summary column are just one huge block.
This is a limitation of comma-separated value files. They do not allow new line characters (`\n`) to be inserted into the sheet, so summaries will always be one block instead of what you see on the archive.

## Someone entered HTML in their Summary, but it isn't pulled into the spreadsheet. 
This is intentional! We strip HTML from the Summary and Title fields when we put the values into the .csv file. If folks browsing the spreadsheet would like to see the prompt as the prompter intended, they can use the Prompt URL field to open the prompt on the archive.

## I don't have Visual Studio, but I still want to use this tool. Can I? 
Yes! You can [download a pre-built version](https://github.com/JaneBuzJane/AO3PromptMemeSkimmer/wiki/Download-pre-built-version). 

## Who can use this tool? 
Anyone! The tool was built for prompt meme administrators in mind, but people who'd just like to browse the meme more easily can also use it. If you're a prompt meme administrator, it may be worth hosting a public-facing version of the spreadsheet for people to browse. 
### Hosting a public-facing version
Since this tool generates a comma-separated values file, the logical train of thought would be to host it on a public Google sheet so that others can browse. I, too, thought this, then realized the most annoying thing about that: if multiple users are viewing a sheet at the same time, then Person B sees whatever Person A is filtering on, and any changes Person B makes affect what Person A sees. 

To get around this, the best method that I found was to embed the spreadsheet in an external website. Of course, with most cloud-based software - Google Sheets included - sorting and filtering options are stripped out of the HTML used to embed the sheet, so it becomes functionally useless. 

Oddly enough, Microsoft Excel Online is the real winner here. It is free with an Outlook email account. When you embed an Excel Online document on your website, users will be able to interact with the embed without affecting anyone else's view. AND they can sort and filter, too! 

[Example:](https://sportsanigirls.moe/#search)

![image](https://user-images.githubusercontent.com/23597622/154610805-3a972d9d-dbdf-41d8-b69f-22d635ddc3f8.png)

**tl;dr** Excel Online with a website embed. You can even use carrd! (You will need the paid version to access embeds, and currently the "Pro Standard" plan - the lowest tier that still includes embeds - is $19 per year.) 

* I actually upgraded to the Pro Plus plan so I could make the spreadsheet iframe mobile responsive. If you're interested in that, let me know!

## Do I have to use Excel to open this spreadsheet?
Nope! This program generates a comma-separated values file, which is not exclusive to Excel. You can import this sheet into cloud-based software like Google Sheets or Zoho Sheets without ever opening it in Excel.

## Does this application follow the AO3's Terms of Service? 
Yes! Per AO3, they [do not have a policy against bots or scraping](https://archiveofourown.org/tos_faq?language_id=en#nifty_formatting). Additionally, this application waits five seconds between page requests.

