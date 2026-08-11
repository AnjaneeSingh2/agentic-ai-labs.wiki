Create knowledge base

<img width="659" height="360" alt="image" src="https://github.com/user-attachments/assets/e85c0237-2bb5-419a-b0af-194f85b14073" />
<img width="738" height="416" alt="image" src="https://github.com/user-attachments/assets/4ca874c6-886b-4f06-a5b8-4de6ace5e6af" />
<img width="941" height="413" alt="image" src="https://github.com/user-attachments/assets/61883e36-e73b-4aa8-91ab-d9b1018a0b95" />
<img width="956" height="268" alt="image" src="https://github.com/user-attachments/assets/ec4831dc-6e59-41c1-9f3c-9095e33a2b3d" />

Let's create agent

<img width="655" height="392" alt="image" src="https://github.com/user-attachments/assets/5128b707-e2c9-4a63-bd7d-64ea1e6f5219" />
<img width="509" height="59" alt="image" src="https://github.com/user-attachments/assets/0a69fcd4-0b78-4a7f-973e-acf07bb2e9df" />

What "routing" costs on top of that

The routing LLM choice you asked about earlier also carries its own separate cost, since it's a model call:

* Default (Llama 3.3 70B): billed as on-demand inferencing under "Oracle Cloud Infrastructure Generative AI - Large Meta," at a rate per 10,000 transactions, where a transaction = 1 character of prompt + response. 
* Generative AI model: same on-demand, per-character billing, but the rate depends on which model you pick (Cohere, other Meta models, Grok, Gemini, GPT-oss, etc. — each has its own per-token/per-character rate).
* Generative AI endpoint: if it's a dedicated AI cluster, you're charged by the unit-hour rather than by transaction, with a minimum commitment of 1 unit-hour per cluster for hosting

<img width="731" height="374" alt="image" src="https://github.com/user-attachments/assets/e73d1c84-6e92-407f-a825-dfb45a70211e" />
<img width="746" height="421" alt="image" src="https://github.com/user-attachments/assets/b94b435d-b66b-4ad7-bd1b-4d07dffe71a7" />
<img width="842" height="239" alt="image" src="https://github.com/user-attachments/assets/9f52cbed-0822-4b83-a963-ba159d155e98" />
<img width="808" height="320" alt="image" src="https://github.com/user-attachments/assets/47b45dc7-4843-4ce0-b4cd-9e7178488955" />
<img width="747" height="326" alt="image" src="https://github.com/user-attachments/assets/5cbf4536-5994-42e4-9e73-d5267bf97805" />
<img width="945" height="454" alt="image" src="https://github.com/user-attachments/assets/cad1bf67-3c5b-4296-97ef-5fb06ce14ce2" />
<img width="959" height="344" alt="image" src="https://github.com/user-attachments/assets/ab31adeb-9e4f-49de-992c-d8a6afec3a7c" />

Finally bot answers my questions...

<img width="956" height="295" alt="image" src="https://github.com/user-attachments/assets/e73c9814-2cfa-43cc-9625-5077b159f1d4" />
<img width="473" height="94" alt="image" src="https://github.com/user-attachments/assets/eeed3e0c-5ec4-4602-88be-2849a35e3ab1" />
<img width="491" height="104" alt="image" src="https://github.com/user-attachments/assets/eefc5027-8170-4c88-8a2f-45be1eeb939b" />
<img width="239" height="222" alt="image" src="https://github.com/user-attachments/assets/087e94f9-4672-4f72-bba8-ab8a49872741" />
<img width="957" height="413" alt="image" src="https://github.com/user-attachments/assets/c545dcf5-edd6-4377-b272-5da8db982cd0" />
<img width="557" height="98" alt="image" src="https://github.com/user-attachments/assets/e544a1ee-a808-4b33-9ed7-eb05b91dbe42" />



