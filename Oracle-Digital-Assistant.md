## What a Digital Assistant Does

A digital assistant enables a user to interact with multiple skills through a unified user interface. To help facilitate this, a digital assistant performs the following functions.

* Greets the user upon access.
* Upon user request, lists what it can do and provide entry points into the given skills.
* Routes explicit user requests to the appropriate skill.
* Handles interruptions to flows.
For example, if a user inputs something that reflects a different intent or which requires a different skill, the digital assistant prompts the user to confirm a transition to the desired flow. And once that new flow is completed, offers to return the user to the preceding flow.
* Handles disambiguation.
For example, if a user types ”cancel”, it may need to prompt the user whether to cancel a request that she previously made, to leave the existing flow, or to exit the bot entirely.
* Handles requests to exit the bot.

### What Are Skills?

Skills are individual chatbots that are designed to interact with users and fulfill specific types of tasks, such as ordering food, making reservations, and changing contact information. Each skill helps a user complete a task through a combination of text messages and simple UI elements like select lists.

### Basic Concepts

Before you dive into digital assistant and skill development, here are some concepts you’ll want to get familiar with:

* **Intents**—Categories of actions or tasks users expect your skill to perform for them.
* **Entities**—Variables that identify key pieces of information from user input that enable the skill to fulfill a task.
  Both intents and entities are common NLP (Natural Language Processing) concepts. NLP is the science of extracting the intention of text and relevant information from text.
* **Components**—Provide your skill with various functions so that it can respond to users. These can be generic functions like outputting text, or they can return information from a backend and perform custom logic.
* **Dialog Flow**—The definition for the skill-user interaction. The dialog flow describes how your skill responds and behaves according to user input.
* **Channels**—Digital assistants and skills aren’t apps that you download from an app marketplace, like iTunes. Instead, users access them through messaging platforms or through client messaging apps. Channels, which are platform-specific configurations, allow this access. A single digital assistant or skill can have several channels configured for it so that it can run on different services simultaneously.

## Create and deploy Oracle Digital Agent

To create Digital Assistance, navigate to Analytics & AI and click on Digital Assistance
<img width="946" height="413" alt="image" src="https://github.com/user-attachments/assets/b57361a6-4a1d-4de1-952c-f8bc19c121d5" />

Click on Create digital assistant instance and provide the requested details
<img width="800" height="622" alt="image" src="https://github.com/user-attachments/assets/b5e8996c-5d0c-4a26-9b36-456b564faa7d" />

Our Digital Assistant has been created, now click on Actions tab then service console
<img width="957" height="433" alt="image" src="https://github.com/user-attachments/assets/f4003197-a9f9-4574-91ac-409dfd9892be" />

Login to Service console using the mobile authentication
<img width="958" height="500" alt="image" src="https://github.com/user-attachments/assets/72f7a910-4874-4039-9ebf-62ccf57b6d2f" />

Click on burger menu, select Development > Digital Assistants, and click New Digital Assistant.
<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/7225bec3-9473-450f-ab2c-7e7f5c04b032" />

Provide the requested details and click on create
<img width="958" height="494" alt="image" src="https://github.com/user-attachments/assets/d58f83ee-b97c-4195-981e-f97af6bc8ae0" />

After you create the digital assistant, it appears in the Digital Assistant page in draft mode.
<img width="956" height="495" alt="image" src="https://github.com/user-attachments/assets/14a8a977-e368-4bad-bfbc-4863fcfe5c2b" />

Add a Skill to a Digital Assistant

* Open the side menu, select Development > Digital Assistants, and double-click your digital assistant
* Add Skill
<img width="955" height="489" alt="image" src="https://github.com/user-attachments/assets/1875cc63-6a9d-4284-8572-b139e8f563ea" />
<img width="959" height="498" alt="image" src="https://github.com/user-attachments/assets/cea98a06-60f7-483d-9f9b-650aed844580" />

Create a new skill and provide the requested details
<img width="953" height="493" alt="image" src="https://github.com/user-attachments/assets/b3fa33c9-59a0-46ea-8e07-932d0b1a7cfa" />
<img width="953" height="503" alt="image" src="https://github.com/user-attachments/assets/e994fe22-64a1-4e58-bf22-8b118d5a4ac2" />

Add Intents to our assistant
<img width="954" height="500" alt="image" src="https://github.com/user-attachments/assets/83a37a56-4623-4453-b51b-2ce5ee3d2491" />
<img width="958" height="455" alt="image" src="https://github.com/user-attachments/assets/bde7a7bf-ca63-4d82-9b41-487caf14309a" />
<img width="953" height="497" alt="image" src="https://github.com/user-attachments/assets/15eff977-4b75-4c46-8113-296d489ac60e" />

Created our 2nd Intent
<img width="957" height="398" alt="image" src="https://github.com/user-attachments/assets/5e805af7-a111-4c10-8c00-e4b98c309693" />
<img width="957" height="490" alt="image" src="https://github.com/user-attachments/assets/1b299025-5847-47ca-a5fb-db49ddb7a8ec" />

Let's train our assistant
<img width="959" height="489" alt="image" src="https://github.com/user-attachments/assets/f2f53473-dd27-42d8-af32-63dab9682c7a" />
<img width="958" height="500" alt="image" src="https://github.com/user-attachments/assets/c2d9a9ed-0cb0-4506-9c56-3997e8189891" />

Create Flow Designer 
Click on Create flow and provide requested details
<img width="955" height="505" alt="image" src="https://github.com/user-attachments/assets/8f93b6ad-2f03-400b-ac84-34fa517870fa" />

Let's map our flow with intent
<img width="956" height="494" alt="image" src="https://github.com/user-attachments/assets/b910e0ed-ada0-4ca9-8b6e-9621563f78b9" />

Let's setup our Rest Service
Navigate to API Services and then rest Services

<img width="955" height="482" alt="image" src="https://github.com/user-attachments/assets/4b229fa8-65fc-4ac2-830c-34a93838265d" />
<img width="956" height="407" alt="image" src="https://github.com/user-attachments/assets/be121706-0208-4718-a0f0-7451b8bfb449" />
<img width="956" height="473" alt="image" src="https://github.com/user-attachments/assets/f08488ec-68cc-4e0d-8f99-00e4a7a59b8e" />
In parameter pass the agent endpoint ocid.

Let's test the GenAIAgentCreateSession result
<img width="955" height="500" alt="image" src="https://github.com/user-attachments/assets/0f8bf097-7a5b-4e45-986b-912aea56ee13" />
<img width="956" height="499" alt="image" src="https://github.com/user-attachments/assets/e67c7cf4-a6c5-4b68-8840-8b743005f963" />


```
{
    "agentEndpointId": "ocid1.genaiagentendpoint.oc1.eu-frankfurt-1.amaaaaaabjoaylqadtqievgf46kgqrcacvllcgj2ehnp7jeip5xwlzczu3yq",
    "userMessage": "${message}",
    "sessionId": "${session.id}"
}
```
<img width="778" height="422" alt="image" src="https://github.com/user-attachments/assets/a9c79ba9-9748-4803-aecb-2798c4e609fd" />
<img width="958" height="499" alt="image" src="https://github.com/user-attachments/assets/1568dcf9-16e5-45fb-a828-9fb9ba990abd" />



In changeintent flow click on start
<img width="961" height="496" alt="image" src="https://github.com/user-attachments/assets/6f52ffc3-5f48-4d75-b42c-31584be4f58a" />
<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/a822acda-ff44-4f86-98c7-7241af70bd26" />



When you’ve completed building a version of a digital assistant, you can lock it down by publishing it
<img width="956" height="503" alt="image" src="https://github.com/user-attachments/assets/e5cf6fa7-c0fa-45c6-b9c6-b224fd672db8" />




