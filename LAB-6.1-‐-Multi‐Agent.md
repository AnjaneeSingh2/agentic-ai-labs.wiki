Create application and deploy the function.

<img width="821" height="305" alt="image" src="https://github.com/user-attachments/assets/0989345b-5387-4f4a-8c09-afc69cb2cb8b" />
<img width="608" height="364" alt="image" src="https://github.com/user-attachments/assets/12a6c555-5433-4b4c-aec6-4cbaf17ba070" />
<img width="767" height="360" alt="image" src="https://github.com/user-attachments/assets/2ec7477e-964a-4006-99d2-047f622083a2" />

Let's create our 2nd agent which calls OCI Resources using Function.

We have to add custom tool to our existing agent 

<img width="761" height="373" alt="image" src="https://github.com/user-attachments/assets/44d93768-0b14-46f8-90eb-0bd0c2a5c5b4" />
<img width="746" height="270" alt="image" src="https://github.com/user-attachments/assets/9db93051-7861-49a2-a06b-32b5af6285ab" />
<img width="766" height="329" alt="image" src="https://github.com/user-attachments/assets/f1b3684d-2b41-4088-b757-ef7728c56b31" />

Function Parameter

```
{
  "name": "search_oci_resources",
  "description": "Search live OCI resources with the Resource Search service. Structured mode takes an OCI search query such as \"query instance resources where lifecycleState = 'RUNNING'\". Freetext mode takes a name or keyword in 'text'. output='summary' returns counts by type, state and compartment; output='list' returns individual resources.",
  "parameters": {
    "type": "object",
    "properties": {
      "type": { "type": "string", "enum": ["structured", "freetext"], "description": "Search mode. Default structured." },
      "query": { "type": "string", "description": "OCI structured search query, used in structured mode." },
      "text": { "type": "string", "description": "Free text to search for, required in freetext mode." },
      "output": { "type": "string", "enum": ["list", "summary"], "description": "summary for counts, list for individual resources. Default list." },
      "max_results": { "type": "integer", "description": "Max items for list output, 1-1000. Default 50." },
      "include_tags": { "type": "boolean", "description": "Include freeform and defined tags. Default false." }
    },
    "additionalProperties": false
  }
}
```

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/262ca8bb-3045-4f2e-b433-5c38a6230fbe" />
<img width="959" height="424" alt="image" src="https://github.com/user-attachments/assets/81f99f76-7d40-4cce-a86e-e215f4774313" />
<img width="955" height="322" alt="image" src="https://github.com/user-attachments/assets/76fbdf60-08e8-4c17-9aad-8f3151e7cbda" />
<img width="894" height="221" alt="image" src="https://github.com/user-attachments/assets/1f790542-d423-486c-8d20-fedf3f00d456" />
<img width="959" height="326" alt="image" src="https://github.com/user-attachments/assets/a6583436-335a-4e6f-a786-c68d34b894da" />
<img width="959" height="434" alt="image" src="https://github.com/user-attachments/assets/d24f41c4-9567-4dc3-af03-690b852aba94" />
<img width="959" height="421" alt="image" src="https://github.com/user-attachments/assets/5b8acc0e-5db9-4325-bea5-b4101cc29da6" />
<img width="959" height="477" alt="image" src="https://github.com/user-attachments/assets/0f9bb463-2f15-4bff-aff2-5c07e63018ee" />

Now, in Gateway section I have existing deployment there we'll add one more tool

<img width="1510" height="911" alt="image" src="https://github.com/user-attachments/assets/ec5efcd2-409d-48a5-899d-b37f9d86b116" />
<img width="1535" height="895" alt="image" src="https://github.com/user-attachments/assets/cb3c3d55-7044-4464-9958-7f644f66594a" />



 
