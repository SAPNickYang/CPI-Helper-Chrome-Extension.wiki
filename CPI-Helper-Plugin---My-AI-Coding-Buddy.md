In 2022, AI services such as those offered by OpenAI, Amazon CodeWhisperer, or many others, have become increasingly popular among software developers. These services allow developers to leverage powerful AI algorithms to automate various aspects of their work, such as generating code, explaining code, and preparing unit tests.

One of the key AI services offered by OpenAI is its GPT AI models , which includes a suite of AI models trained to assist with software development tasks. This includes the Code Davinci 002, Text Davinci 002, and Text Davinci 003 models, which are capable of generating code and providing explanations of code, as well as the Code Davinci Edit 001 and Text Davinci Edit 001 models, which are trained to fix errors and rewrite code.

As an SAP CPI/IS integration consultant, using these AI services can greatly benefit our project delivery. The plugin I developed for the CPI Helper Chrome Extension allows you to easily leverage OpenAI API to call these AI models and incorporate their results into your work. You only need to tick "activate" in the CPI Helper Plugins dialog, then you can open the below main window from clicking button in "Messages" floating box.
![image](https://user-images.githubusercontent.com/13759617/206884038-dcdf0ae8-60f2-4ed1-b23f-95cec298b346.png)

Below is the main screen of the plugin.
![image](https://user-images.githubusercontent.com/13759617/206853137-d7bd8fd3-c642-4af1-bedc-a6a9c2fde715.png)

* Button "Set Key" and "Load Key" allow you to set and load your [OpenAI API key](https://beta.openai.com/docs/api-reference/authentication) without having to fill it in each time you call the APIs. The key is encrypted with the AES algorithm and stored in the Chrome/Edge browser storage for added security.

* Parameter "Max Return Tokens" which determines the maximum number of tokens (i.e., words or other elements of the input text) that the model will use to generate its output. This can be useful for limiting the length of the output, for example if you only want a short code snippet or explanation. 

* Parameter "Stop sequence" is a sequence of tokens that the model will use to determine when to stop generating output. For example, you could specify a stop sequence of "//end" to tell the model to stop generating code once it reaches a line that includes that sequence.

When calling the OpenAI API, there are three main types of operations that you can perform: Complete, Insert, and Edit. These modes correspond to different AI models that are trained to perform specific tasks.
* * **Complete** mode is used to generate text or code based on a given input. For example, you could use the mode to generate a groovy script or XSLT code based on a requirement or description. This mode is supported by several AI models, including Code Davinci 002, Text Davinci 002, and Text Davinci 003. These models are trained to generate text or code that is coherent and follows the structure and style of the input.
* * **Insert** mode is used to insert text or code into an existing script or code. For example, you could use the mode to add a new function or code block to an existing script. This mode is supported by the Code Davinci 002, Text Davinci 002, and Text Davinci 003 models, which are trained to insert text or code in a way that is coherent and consistent with the existing script or code.
* * **Edit** mode is used to fix errors or make changes to an existing script or code. For example, you could use the "edit" operation to correct a syntax error or rewrite a section of code to improve its efficiency. This mode is supported by the Code Davinci Edit 001 and Text Davinci Edit 001 models, which are trained to identify and fix errors in text or code, as well as to rewrite text or code to improve its structure or style.

In all of these different modes, it's important to provide clear and unambiguous instructions to the AI model to ensure that it produces accurate and useful results.

## Use Cases
Case 1. Using Code Davinci 002 and Text Davinci 003 models to generate XSLT. In this scenario, I provide input XML, output XML, mapping rules, and first line of XSLT. Both models generate workable XSLT. Don't forget to copy first line from request to response to form a complete XSLT.
![image](https://user-images.githubusercontent.com/13759617/206893622-808838d7-d3c9-4e8c-a07b-603dfa1543bd.png)
Case 2. Using Code Davinci 002 and Text Davinci 003 models to insert a check in the given XSLT. In this scenario, I provide input XML and ask models to insert a if check in the given XSLT.
![image](https://user-images.githubusercontent.com/13759617/206894092-bfd91382-3636-4db7-b41f-ef5f27c658db.png)
Case 3. Continue case 2. I give my request in Chinese and surprisingly the models gave the same response.
![image](https://user-images.githubusercontent.com/13759617/206894429-1e972f37-3900-4191-9539-69b1feb7453a.png)

## Rules of Thumb
1. It's important to provide as much clear and detailed information as possible to the model. This will help the model understand the context and requirements of the task, and produce better results. 
2. It can be helpful to provide the first few lines of code, or comments in the code, or input/output sample messages to the model to give it hints about the language and style of the code you want it to generate.
3. It is important to think about the user's perspective and what they want to achieve with the code. This will help you provide the right instructions to the AI model, and ensure that the resulting code is useful and effective. 
4. It's helpful to think about how a senior developer would approach the task, and provide instructions to the AI model accordingly.
5. The above AI models may not know SAP CPI/IS proprietary Groovy APIs or specific syntax but it knows Groovy language syntax and XSLT. You could specify some common SAP Groovy classes that you want use in the script in import declaration. This will give AI models hints to use right method and parameters in the generated script.
6. Be mindful of the maximum number of tokens allowed in your request.
7. If the response from AI models does not align with your requirements, consider utilizing another model or rephrasing your requirements.
8. The Code Davinci model is capable of generating code, but it is not capable of generating comments or summaries.

Overall, using AI services for software development can greatly benefit developers by increasing their productivity and allowing them to quickly and easily generate high-quality code. However, it's important to remember that **AI models are not perfect, and their output should be carefully examined and tested after being incorporated into your integration project**. Writing code is only part of integration flow development, there are more topics to consider at different level such as synchronous/asynchronous, error handling, integration pattern...etc. Developers should use their own judgment and expertise to evaluate the results of the AI model and ensure that they are accurate and fit the project's requirements.

## Disclaimer
This plugin is developed in accordance with the OpenAI Bring Your Own Key rule. When using this plugin to call OpenAI APIs, you are solely responsible for the content that you send to OpenAI. The author of this plugin makes no representations or warranties with regard to the use of OpenAI APIs through this plugin, and the author of this plugin shall not be liable for any damages arising from such use. By using this plugin, you acknowledge and agree to OpenAI Terms&Conditions.