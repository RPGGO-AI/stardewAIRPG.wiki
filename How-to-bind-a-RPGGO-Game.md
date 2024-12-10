
## pre-condition
**🛎️Attention:** you need to install below mod first. Otherwise, you won't see the config menu.
-  [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098)

![Screenshot 2024-12-10 084015](https://github.com/user-attachments/assets/8ca7a2f4-6b0e-463c-8755-135bf732bd82)


## Game Binding
After you setup your mod, you can move to your next step - bind the game you like.

1. Go to https://rpggo.ai,  to pick up a game/character you want to try in Stardew Valley.

![2-1](https://github.com/user-attachments/assets/ebd80634-bf1f-4035-96c5-a980de81288f)


2. Get the game id. Open any game/character, and you can see the id from the url of your browser. For example, we choose <<Meeting Evan: Blood Moon Masquerade>> as an example, the ID of the game is "GBUKIKCL2"

![2-2](https://github.com/user-attachments/assets/54916d59-87f1-44e1-9c49-9d0dd5ce6d74)


3. Get your API Key.  Login with your google or discord account, and click your avatar in the up right corner. Click the "Manage Your API Key" sub menu, 
![2-3](https://github.com/user-attachments/assets/1fe89a7e-4697-4771-9b95-2d1eb9501c84)

![2-4](https://github.com/user-attachments/assets/662885f3-297f-4aa9-82c4-b61b81a8fa88)

And click the Copy button to get your api key. For this example, the API key is 
> Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.e30.zfzrQCYS28EoKu9tAG1UuvjivPZYJ2m4pgtUvx9GGCk

4. Config your mod. Go to your mod location, and open the "stardewvalley-ai-mod" folder. 
![2-5](https://github.com/user-attachments/assets/8395bb76-ac03-4cb4-be63-3a5a2a6a9513)

![2-6](https://github.com/user-attachments/assets/57acd15c-b2a6-4a72-97d9-bd87569350b3)

![2-7](https://github.com/user-attachments/assets/5c26f04a-7034-427c-8c0b-31006dc12f12)

You will see a rpggo_config.json file. That is the config you need to modify
![2-8](https://github.com/user-attachments/assets/46a2c97d-87f4-4e68-9b57-a9b7394cefa3)


5. Rewrite this file with new settings. Fill in with the game id and api key you already have(see above example).  Do not change other parts.
```json
{
  "gameId": "GBUKIKCL2",
  "apiKey": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.e30.zfzrQCYS28EoKu9tAG1UuvjivPZYJ2m4pgtUvx9GGCk",
  "stardewCharacters": [],
  "gameCharacters": [],
  "characterBinding": {}
}
```

And copy the above json to overwrite existing content, and save it.
![2-9](https://github.com/user-attachments/assets/948da425-e755-46b3-ac8f-cc179aa780eb)


You are done with the game binding.  The next step is to bind characters.