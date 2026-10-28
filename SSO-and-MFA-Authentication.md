<img width="1442" height="902" alt="image" src="https://github.com/user-attachments/assets/704565fa-6ff3-4b85-9aa1-df9f13247f37" />
<img width="1430" height="907" alt="image" src="https://github.com/user-attachments/assets/686b1812-3109-40ff-8d5e-d65ba0692452" />
<img width="1427" height="571" alt="image" src="https://github.com/user-attachments/assets/3c944315-53fd-4e8c-b22b-710dcb93b6c8" />
<img width="1122" height="592" alt="image" src="https://github.com/user-attachments/assets/5546464b-c773-4c86-ad04-4c7044548bbf" />
<img width="1426" height="906" alt="image" src="https://github.com/user-attachments/assets/836e7163-da17-4995-bfe1-9f1a82691111" />
<img width="1120" height="886" alt="image" src="https://github.com/user-attachments/assets/1dad5fcd-f41b-44ef-b1ae-de17dc54a6be" />
<img width="1441" height="686" alt="image" src="https://github.com/user-attachments/assets/d50a248f-cc92-4ad1-8dcd-397b84893ab5" />
<img width="1132" height="635" alt="image" src="https://github.com/user-attachments/assets/25c8a114-77cd-40af-aff4-e068abd858f6" />
<img width="1096" height="591" alt="image" src="https://github.com/user-attachments/assets/f68d4e00-24c4-401c-9d86-b300934b72b1" />
<img width="1102" height="802" alt="image" src="https://github.com/user-attachments/assets/41e39f80-1ce7-4121-8818-5216a3c97fe3" />
<img width="1110" height="781" alt="image" src="https://github.com/user-attachments/assets/dd7f5a54-0c9a-4321-8b6d-e62ea317c0b0" />
<img width="1102" height="877" alt="image" src="https://github.com/user-attachments/assets/c93b1f9f-88ed-4a68-82d5-c33903923784" />
<img width="1107" height="832" alt="image" src="https://github.com/user-attachments/assets/6a7bed0d-41bd-471f-809b-914e305d60d4" />
<img width="1112" height="935" alt="image" src="https://github.com/user-attachments/assets/1c203be7-5212-40f2-912c-a67bb84870fa" />
<img width="1167" height="900" alt="image" src="https://github.com/user-attachments/assets/ccd034ad-3816-4069-b889-c94f96ea2e65" />
<img width="1101" height="567" alt="image" src="https://github.com/user-attachments/assets/f3c53b17-286e-480e-a53e-4e001bec1525" />


Create Vault and save secret
<img width="1427" height="962" alt="image" src="https://github.com/user-attachments/assets/ed687581-10e2-4c49-a825-5030789001c8" />
<img width="1461" height="915" alt="image" src="https://github.com/user-attachments/assets/d7390da6-ca08-4f9b-bf4b-a4200107ecc5" />
<img width="1442" height="917" alt="image" src="https://github.com/user-attachments/assets/e56ffcc0-dd6a-463e-96c8-a5a1a0fc6d04" />
<img width="1447" height="897" alt="image" src="https://github.com/user-attachments/assets/81395ad5-0d66-4e51-a7fc-f800071dd692" />
<img width="1427" height="875" alt="image" src="https://github.com/user-attachments/assets/d0340719-f5b3-4efc-a10d-47207adadfd9" />
<img width="1437" height="270" alt="image" src="https://github.com/user-attachments/assets/345bf259-aef7-4504-b074-450809dd3ec8" />
<img width="1096" height="892" alt="image" src="https://github.com/user-attachments/assets/06884dcd-6da3-4e28-a83a-b69e9fb211d4" />
<img width="1446" height="982" alt="image" src="https://github.com/user-attachments/assets/389a6e16-63a4-412b-946a-0d383a83b113" />

Go to Identity & Security → Policies, and select the root compartment and create policy

```
Allow any-user to read secret-bundles in compartment Hub_Compartment:Hub_Network_Compartment where ALL {request.principal.type = 'ApiGateway'}
```
Turn on SSO in API Gateway

<img width="1105" height="887" alt="image" src="https://github.com/user-attachments/assets/bf0797ee-c601-4b88-b8b3-14561c33d498" />
<img width="1115" height="907" alt="image" src="https://github.com/user-attachments/assets/41d42971-f7ae-448c-929b-2421dd2a7981" />
<img width="1126" height="702" alt="image" src="https://github.com/user-attachments/assets/417d2c1d-4b3d-48a4-a15e-ab0f17623e41" />
<img width="1136" height="712" alt="image" src="https://github.com/user-attachments/assets/403b112d-57f9-48c8-bd92-cc893d64367c" />
<img width="1135" height="706" alt="image" src="https://github.com/user-attachments/assets/d997a51e-ebe7-4bf2-841f-82d3b41ea566" />
<img width="1136" height="707" alt="image" src="https://github.com/user-attachments/assets/99194a32-5486-4627-a8f3-df5af7bdb15e" />
<img width="1136" height="266" alt="image" src="https://github.com/user-attachments/assets/48115396-33d6-4097-867e-3cd009c12b4a" />
<img width="1137" height="687" alt="image" src="https://github.com/user-attachments/assets/620937ef-ea8d-4925-8739-c8e6239ae83f" />
<img width="1147" height="797" alt="image" src="https://github.com/user-attachments/assets/7232888c-75c8-4b0a-b552-0439fe9456a1" />
<img width="1125" height="802" alt="image" src="https://github.com/user-attachments/assets/4ea13d73-f6d9-4bf8-a9fb-617dc517c0b7" />
<img width="1142" height="892" alt="image" src="https://github.com/user-attachments/assets/ee520d31-534f-4d84-b37c-fa96c749ad1c" />

Discovery URL
<img width="1572" height="855" alt="image" src="https://github.com/user-attachments/assets/f0be4cdd-1de4-4952-81f2-de4760ba99fe" />

<img width="1340" height="886" alt="image" src="https://github.com/user-attachments/assets/8e7591cc-0451-446f-b187-df33b538d914" />

Let's troubleshoot URL Login

<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/60c36a95-a424-4980-bfab-8dfc88f4bceb" />

1. Go to Identity & Security → Domains → Default → Integrated applications → InfraQuery-Bot.

<img width="1447" height="1002" alt="image" src="https://github.com/user-attachments/assets/8932e09f-3496-4498-b51b-dec65a3d2b9c" />

2. Open the OAuth configuration tab and click Edit OAuth configuration.

<img width="1457" height="1015" alt="image" src="https://github.com/user-attachments/assets/656c2092-8433-4dde-bc53-bd4334c35b6f" />

3. Scroll to Allowed operations and tick Introspect. Leave “On behalf of” unticked.

<img width="1100" height="312" alt="image" src="https://github.com/user-attachments/assets/83fcf886-e112-42b5-8c3f-ef641a281881" />

https://github.com/user-attachments/assets/02e26033-c95f-4b8a-bfab-7a79381b2b22

MFA

<img width="1911" height="991" alt="image" src="https://github.com/user-attachments/assets/e1fa53c6-2e96-48b0-9e5b-9fa65c9e3540" />
<img width="1917" height="986" alt="image" src="https://github.com/user-attachments/assets/d3e9c06f-ebce-4e10-8b2b-46d89a7da560" />
<img width="1587" height="901" alt="image" src="https://github.com/user-attachments/assets/0300be9f-0c93-4642-8949-5945fed188d6" />
<img width="1452" height="540" alt="image" src="https://github.com/user-attachments/assets/5c091f23-1c48-4d6e-902d-29093c86b42a" />
<img width="1426" height="692" alt="image" src="https://github.com/user-attachments/assets/02f25a41-7cd3-40ce-9ed7-a500b8823efe" />
<img width="1412" height="687" alt="image" src="https://github.com/user-attachments/assets/d4baa1b8-a4c6-4efe-b393-943330cae67d" />
<img width="1415" height="545" alt="image" src="https://github.com/user-attachments/assets/48f86dce-ba68-48b0-a9ae-8ff08ee50d3d" />
<img width="1452" height="922" alt="image" src="https://github.com/user-attachments/assets/d875b34e-268c-4c9d-a03e-7d74c1dffef1" />
<img width="1427" height="901" alt="image" src="https://github.com/user-attachments/assets/3b92538e-d21c-4b88-baf7-dacf028a4daa" />
<img width="1442" height="972" alt="image" src="https://github.com/user-attachments/assets/3eb97e59-8fb5-41b0-9a83-4e38a06713c8" />
<img width="1437" height="961" alt="image" src="https://github.com/user-attachments/assets/90e27cc9-5ab2-46f8-8b39-d785eaa2c155" />
<img width="1450" height="962" alt="image" src="https://github.com/user-attachments/assets/dbc02392-a288-4c9d-8f34-18e4a7a5be53" />
<img width="1325" height="732" alt="image" src="https://github.com/user-attachments/assets/d653a15f-888f-4633-91a4-026507318948" />
<img width="1436" height="971" alt="image" src="https://github.com/user-attachments/assets/45de871f-432f-41e5-8640-3f9fc93adc8a" />

https://github.com/user-attachments/assets/fec79943-390a-495d-ad93-8ea8496ad977


