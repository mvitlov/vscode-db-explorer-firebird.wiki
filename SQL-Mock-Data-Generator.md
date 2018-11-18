## About
This tool allows you to generate SQL mock data that you can use to populate an empty table in your Firebird Database.  
It uses [Mockaroo](https://www.mockaroo.com/) API backend. 
### Features
- Instantly generate data to populate your table
- Over 50 different data types
- Results formatted as SQL INSERT statement


## Getting started
1. Get your **API key** [here](https://www.mockaroo.com/users/sign_up). 
2. Put your **API key** into required field under extension settings (VS Code > Settings > Firebird Mockaroo Api Key).  

![API_KEY](https://github.com/mvitlov/vscode-db-explorer-firebird/blob/master/images/wiki_api_key.png)

## Usage
After you've added an API key, go back to your **Firebird DB Explorer** tree view, expand the database and right-click the table you want to generate data for:  
![USAGE](https://github.com/mvitlov/vscode-db-explorer-firebird/blob/master/images/wiki_generate_click.png)  

You will be presented with the tool's main screen that contains selected table's field names together with the field type and null/not null attributes:  
![MAIN](https://github.com/mvitlov/vscode-db-explorer-firebird/blob/master/images/wiki_generator_main.png)  

For each field, select from the predefined generator data types list. Start typing to filter the list:  
![SELECT](https://github.com/mvitlov/vscode-db-explorer-firebird/blob/master/images/wiki_generator_choose.png)  
> **HINT**: Some of predefined data types have additional options. Remember to adjust them before clicking GENERATE DATA

After every field type has been selected and options adjusted accordingly, select the number of rows you want to generate, hit the button, et voilà!  
![RESULTS](https://github.com/mvitlov/vscode-db-explorer-firebird/blob/master/images/wiki_generated_results.jpg)  

