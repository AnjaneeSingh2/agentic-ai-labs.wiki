Get API Key from https://aistudio.google.com

<img width="956" height="448" alt="image" src="https://github.com/user-attachments/assets/a03fd287-6ca4-4c56-9398-7f72af6f899c" />

Step 1: Prepare the Oracle Linux VM

```
# Update package repositories
sudo dnf update -y

# Install Python 3, development header tools, and pip
sudo dnf install -y python3 python3-pip
```
Step 2: Install the Official Gemini SDK

```
pip install -U google-genai
```

<img width="1448" height="894" alt="image" src="https://github.com/user-attachments/assets/88346733-b6a6-4914-ba26-de00911c3bb6" />

Step 3: Pass Your Gemini API Key

To avoid hardcoding your secret API key into scripts, export it as an environment variable (GEMINI_API_KEY).

```
export GEMINI_API_KEY="YOUR_ACTUAL_GEMINI_API_KEY"
```
<img width="1077" height="92" alt="image" src="https://github.com/user-attachments/assets/fb01a773-cdfc-4579-8d57-2b15a2265c6f" />

Permanent Export (Persists Across Reboots)
Append the variable to your shell startup file (~/.bashrc):

```
echo 'export GEMINI_API_KEY="YOUR_ACTUAL_GEMINI_API_KEY"' >> ~/.bashrc
source ~/.bashrc
```

<img width="1438" height="66" alt="image" src="https://github.com/user-attachments/assets/d5957e5c-2942-4701-a32a-0c219682c51f" />

Step 4: Run Gemini on Your Linux Machine

Step 1: Install Node.js & npm

```
sudo dnf install -y nodejs npm
```
<img width="1897" height="940" alt="image" src="https://github.com/user-attachments/assets/49a44397-290a-49aa-b5a7-210569e3a56e" />

Step 2: Install Gemini CLI

Install the tool globally using npm:

```
npm install -g @google/gemini-cli
```
<img width="688" height="93" alt="image" src="https://github.com/user-attachments/assets/1297f163-415f-4efd-bfcf-161224561326" />

Step 3: Run Gemini Prompts

```
gemini "Summarize the history of Oracle Linux in 2 sentences"
```
<img width="1900" height="757" alt="image" src="https://github.com/user-attachments/assets/8311d0da-de83-4860-a467-9e5cee71c57b" />

2. Interactive Terminal Agent
Launch the interactive shell where you can converse continuously with Gemini:
```
gemini
```
<img width="1889" height="298" alt="image" src="https://github.com/user-attachments/assets/0b3f49b2-600a-4791-a5e6-5118848eee21" />

<img width="884" height="245" alt="image" src="https://github.com/user-attachments/assets/5ce973ea-fb79-43ee-b88d-b55b7bbafc86" />
<img width="976" height="279" alt="image" src="https://github.com/user-attachments/assets/99eee4f5-fe78-49e2-a2c9-079ee22176be" />
<img width="1219" height="529" alt="image" src="https://github.com/user-attachments/assets/78c1ef45-5fac-46b8-b9a1-f7033d413a21" />
