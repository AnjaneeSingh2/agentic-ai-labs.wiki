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

### Required policies
<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/a0bf51b6-420b-4a87-935a-c716246a4d67" />

## Create and deploy Oracle Digital Agent

To create Digital Assistance, navigate to Analytics & AI and click on Digital Assistance
<img width="946" height="413" alt="image" src="https://github.com/user-attachments/assets/b57361a6-4a1d-4de1-952c-f8bc19c121d5" />

Click on Create digital assistant instance and provide the requested details
<img width="800" height="622" alt="image" src="https://github.com/user-attachments/assets/b5e8996c-5d0c-4a26-9b36-456b564faa7d" />

Our Digital Assistant has been created, now click on Actions tab then service console
<img width="957" height="433" alt="image" src="https://github.com/user-attachments/assets/f4003197-a9f9-4574-91ac-409dfd9892be" />

Login to Service console using the mobile authentication
<img width="958" height="500" alt="image" src="https://github.com/user-attachments/assets/72f7a910-4874-4039-9ebf-62ccf57b6d2f" />

## Let's setup our Rest Service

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
    "description": "",
    "displayName": "",
    "idleTimeoutInSeconds": "1200"
}
```

Let's test our GenAIAgentChat result for that body should be like this

```
{
    "userMessage": "What can you help me with?",
    "shouldStream": false,
    "sessionId": "ocid1.genaiagentsession.oc1.eu-frankfurt-1.amaaaaaa7mjirbaacuxttp3gd342ghnlnykbsq32c4msptneaukjfvxlnfmq"
}
```
<img width="959" height="444" alt="image" src="https://github.com/user-attachments/assets/5a3b2661-f867-4482-8c36-9ec1683e9211" />
<img width="959" height="482" alt="image" src="https://github.com/user-attachments/assets/4d3116fd-0ef8-4aac-8ee7-925393fd5a9d" />
<img width="959" height="493" alt="image" src="https://github.com/user-attachments/assets/c72ce7e4-4236-48f8-ae67-409f5430dcf9" />


## Import the skill

Import the skill (downloaded). Click on Import Skill & select the zip file to import
<img width="958" height="503" alt="image" src="https://github.com/user-attachments/assets/8d0c9635-df91-47db-be07-bbbf04048281" />
<img width="959" height="527" alt="image" src="https://github.com/user-attachments/assets/6bf2082a-6388-4c99-adb7-bee98ea63815" />

Skill has been imported
<img width="956" height="508" alt="image" src="https://github.com/user-attachments/assets/05560792-3d80-4012-833a-be803c07f1d0" />

Open the GenAIRAGAgentChatbot, go to “Flows” and click on “user.StartFlow”
<img width="959" height="498" alt="image" src="https://github.com/user-attachments/assets/4cbcda25-445a-4ea5-a03b-fd5d23ee3125" />

Open the second step “SetGenAIAgentEndpointIdVariable”, remove the old value and set the correct OCID value of the GenAI Agent Endpoint
<img width="951" height="504" alt="image" src="https://github.com/user-attachments/assets/383b8296-e92a-4b48-81de-88d976b9aa33" />
<img width="956" height="498" alt="image" src="https://github.com/user-attachments/assets/5d650c7f-0759-4524-9285-9e3a7edcfe3e" />

In "user.StartFlow" open the third block "SetObjectStorageURLVariable" and change the value under Component to your own object storage PAR for the bucket, for this you have to create pre-authenticated request under our bucket.

<img width="959" height="497" alt="image" src="https://github.com/user-attachments/assets/c1096ca6-b142-408b-acda-1d4eeab4a024" />
<img width="956" height="493" alt="image" src="https://github.com/user-attachments/assets/66dbb507-9678-4f9c-96ae-be8a6b4599fb" />
<img width="959" height="489" alt="image" src="https://github.com/user-attachments/assets/74677a29-c6aa-42b7-94a6-bdbeccb14d92" />


Ensure the Chatbot Training is completed

Then click on the “Preview” button at top-right corner.

<img width="958" height="507" alt="image" src="https://github.com/user-attachments/assets/58191505-1da1-411d-82fe-ca2a6a8bfbab" />

You should be able to successfully the ODA Skill
**NOTE** to start the conversation loop in ODA preview, send this initial message: "Hi"
<img width="948" height="476" alt="image" src="https://github.com/user-attachments/assets/ef943840-240e-4f98-924c-61e62ab10ec8" />
<img width="943" height="469" alt="image" src="https://github.com/user-attachments/assets/dd649b0e-a018-47a9-968b-453fc8659e5c" />

## Create channel to embed ODA in visual Builder application or in any custom web app

Click on hamburger menu and select Development > Channels, and click on Add Channel

<img width="956" height="501" alt="image" src="https://github.com/user-attachments/assets/a8876bfa-b315-45a8-9abf-4abb949b49ba" />

Enter the Channel Name and Description. Select the following option on the form:
<img width="956" height="499" alt="image" src="https://github.com/user-attachments/assets/ced09325-e4bf-451d-8a7c-9ddade9bb2fb" />

After channel creation, route it to skill imported earlier, and enable the Channel by using the toggle button.
<img width="482" height="233" alt="image" src="https://github.com/user-attachments/assets/cd86e103-c9ef-4680-9570-7fd5489f3af1" />

Ensure that the Client Authentication Enabled is disabled. Take note of Channel Id.
<img width="535" height="83" alt="image" src="https://github.com/user-attachments/assets/b6500dbd-f512-4969-9e12-9d8900d45dad" />

## Setup OCI Visual Builder (VB)

Click on main hamburger menu on OCI cloud console and navigate Developer Services > Visual Builder
<img width="959" height="410" alt="image" src="https://github.com/user-attachments/assets/30652923-8720-4e67-99ce-fc4008ca45dd" />

Create Visual Builder Instance by providing the details and click Create Visual Builder Instance:
<img width="960" height="496" alt="image" src="https://github.com/user-attachments/assets/dcf10379-d25a-4729-ae7c-d91e6e3859b6" />
<img width="955" height="490" alt="image" src="https://github.com/user-attachments/assets/c606e34a-1e02-4e99-ae29-b2d6edf6f0f9" />

Wait for the instance to come to Active (green color) status
<img width="959" height="479" alt="image" src="https://github.com/user-attachments/assets/ebed9496-8a3c-4274-9703-d08ba7427a43" />

Import the application in provisioned instance as per the screenshots. Users only need one VCBS instance created. They can import/create multiple applications in the instance for each additional chatbot they have

* Click on Import from Visual Builder Instance

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/7d1ed9db-062d-4928-b088-17476606b969" />
<img width="959" height="493" alt="image" src="https://github.com/user-attachments/assets/b7788316-4c69-4e61-ad7e-bf24e434f84a" />
<img width="959" height="497" alt="image" src="https://github.com/user-attachments/assets/ecea8c13-d99d-4fff-9b31-1ae035a80fc5" />

Note If you are do not see the standard left hand menu bar and instead see a yellow upgrade banner like the image below, upgrade the runtime dependency by clicking on the Upgrade button in the top right. After the migration is successful and you close the window. The page should refresh and you should now have a nav bar on the left hand side.

<img width="967" height="499" alt="image" src="https://github.com/user-attachments/assets/7efdfd6c-973d-49a9-8e24-6d958eca98d9" />

###  Configure and Customize Application

1. Once import is completed, update the ODA JavaScript

* In the Web Applications sidebar on the left
* Click on the carrot next to atom -> main -> main-embedded-chat
* On the main screen, make sure you are on the JavaScript tab for main-embedded-chat

Update ODA Web URL and Channel ID

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/1015f448-642a-42c8-b54b-2ef5b6c79150" />
<img width="731" height="65" alt="image" src="https://github.com/user-attachments/assets/38ff6b71-63e5-4c9a-8851-aba95c7126c4" />
<img width="963" height="506" alt="image" src="https://github.com/user-attachments/assets/3026b7d1-3588-451d-8d75-f841a9425b74" />

2.Install the Markdown Component

* In the components sidebar on the left
* Browse for Markdown Document Viewer and install it

<img width="316" height="502" alt="image" src="https://github.com/user-attachments/assets/b8304a0e-e196-439b-ab9f-92246d826b5a" />

3. Update the Acknowledgement page

* In the Web Applications sidebar on the left
* Click on the carrot next to atom -> main -> main-start
* On the main screen, make sure you are on the Page Designer tab for main-start
* Under Structure, look for the Markdown Document Viewer under the flex containers
* To edit a line, click on the corresponding Markdown Document Viewer component and click on it's data tab on the right (under Properties)

<img width="966" height="504" alt="image" src="https://github.com/user-attachments/assets/4719e484-f046-466f-86a8-852f4b8c0891" />

4. Click on the Play button shown in the above image on the top right corner to launch ATOM chatbot and start chatting with ATOM.

<img width="966" height="504" alt="image" src="https://github.com/user-attachments/assets/e8b1dff2-bf36-462f-9e23-fb439f9038a8" />
<img width="959" height="497" alt="image" src="https://github.com/user-attachments/assets/0a2cc869-f56b-410e-ae44-7258d4723fce" />
<img width="956" height="419" alt="image" src="https://github.com/user-attachments/assets/0fc5f46c-9fca-4530-87ec-d704e28cdaf9" />
<img width="959" height="350" alt="image" src="https://github.com/user-attachments/assets/13514741-a3b5-4705-b072-b5c876aee4f8" />






