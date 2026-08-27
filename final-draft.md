Let's setup our Rest Service
Navigate to API Services and then rest Services

<img width="955" height="482" alt="image" src="https://github.com/user-attachments/assets/4b229fa8-65fc-4ac2-830c-34a93838265d" />
<img width="956" height="407" alt="image" src="https://github.com/user-attachments/assets/be121706-0208-4718-a0f0-7451b8bfb449" />
<img width="956" height="473" alt="image" src="https://github.com/user-attachments/assets/f08488ec-68cc-4e0d-8f99-00e4a7a59b8e" />
In parameter pass the agent endpoint ocid.

Let's test the GenAIAgentCreateSession result
<img width="955" height="500" alt="image" src="https://github.com/user-attachments/assets/0f8bf097-7a5b-4e45-986b-912aea56ee13" />
<img width="956" height="499" alt="image" src="https://github.com/user-attachments/assets/e67c7cf4-a6c5-4b68-8840-8b743005f963" />

Import the skill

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

In "user.StartFlow" open the third block "SetObjectStorageURLVariable" and change the value under Component to your own object storage PAR for the bucket
<img width="959" height="495" alt="image" src="https://github.com/user-attachments/assets/80b733a4-3c29-4bc7-aa93-fd631a33222f" />

Ensure the Chatbot Training is completed

Then click on the “Preview” button at top-right corner.

<img width="958" height="507" alt="image" src="https://github.com/user-attachments/assets/58191505-1da1-411d-82fe-ca2a6a8bfbab" />

You should be able to successfully the ODA Skill
**NOTE** to start the conversation loop in ODA preview, send this initial message: "Hi"
<img width="948" height="476" alt="image" src="https://github.com/user-attachments/assets/ef943840-240e-4f98-924c-61e62ab10ec8" />

Create channel to embed ODA in visual Builder application or in any custom web app

Click on hamburger menu and select Development > Channels, and click on Add Channel

<img width="956" height="501" alt="image" src="https://github.com/user-attachments/assets/a8876bfa-b315-45a8-9abf-4abb949b49ba" />

Enter the Channel Name and Description. Select the following option on the form:
<img width="956" height="499" alt="image" src="https://github.com/user-attachments/assets/ced09325-e4bf-451d-8a7c-9ddade9bb2fb" />

After channel creation, route it to skill imported earlier, and enable the Channel by using the toggle button.
<img width="482" height="233" alt="image" src="https://github.com/user-attachments/assets/cd86e103-c9ef-4680-9570-7fd5489f3af1" />

Ensure that the Client Authentication Enabled is disabled. Take note of Channel Id.
<img width="535" height="83" alt="image" src="https://github.com/user-attachments/assets/b6500dbd-f512-4969-9e12-9d8900d45dad" />



