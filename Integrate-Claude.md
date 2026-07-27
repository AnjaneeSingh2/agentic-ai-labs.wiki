Step 1- Get your Anthropic API key

Go to console.anthropic.com
Sign in / create an account

Navigate to API Keys

<img width="950" height="515" alt="image" src="https://github.com/user-attachments/assets/4cf192c1-da10-498e-8e84-026e896e9fe5" />
<img width="392" height="225" alt="image" src="https://github.com/user-attachments/assets/a6761bb0-1987-4a2c-b320-02db314aff8b" />

my Anthropic API key

```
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
```
<img width="755" height="89" alt="image" src="https://github.com/user-attachments/assets/30a4992b-0f21-4fb6-be75-0576753e83c8" />

Step 2- Install Claude Code

```
curl -fsSL https://claude.ai/install.sh | bash
```
<img width="446" height="161" alt="image" src="https://github.com/user-attachments/assets/7a8147a8-b178-4333-8cb7-76ef913e312e" />

Step 3- Check claude version

```
claude --version
```
<img width="353" height="26" alt="image" src="https://github.com/user-attachments/assets/e1b3ffb6-5b6f-469d-a1b4-53fd50c7ceee" />

Step 4- Configure the API key

Set it as an environment variable and persist it in your shell profile so it survives new Cloud Shell sessions:
```
echo 'export ANTHROPIC_API_KEY="sk-ant-your-key-here"' >> ~/.bashrc
```
```
source ~/.bashrc
```
<img width="896" height="19" alt="image" src="https://github.com/user-attachments/assets/b5cce2b0-381e-44c8-a53f-0f773d846951" />
<img width="530" height="58" alt="image" src="https://github.com/user-attachments/assets/9f6a683d-7e5f-4743-8668-ace632faf00a" />

Step 5- To login in claude inside cloud shell

```
claude
```

<img width="862" height="357" alt="image" src="https://github.com/user-attachments/assets/5732aa49-3bf7-4215-afd8-60e034b85680" />
<img width="896" height="341" alt="image" src="https://github.com/user-attachments/assets/aea55662-8e44-4ea5-a68a-f0e72b570663" />

