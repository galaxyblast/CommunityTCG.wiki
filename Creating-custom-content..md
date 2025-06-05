After loading a Minecraft world with the TCG mod, a new folder will be created in the root Minecraft folder called "tcg".
When using on a server, the folder will be in the server's root.

![image](https://github.com/user-attachments/assets/e91753d1-4874-4ca6-83ce-817cbec68983)


Inside the "tcg" folder will be 2 more folders, "cards" and "packs". This is where jsons for making custom cards and packs will go.

# Creating custom cards
Inside the "cards" folder is an example card called "example.json". This file can be used as a template for making new cards, or it can be deleted/overwritten if desired. For the purposes of this tutorial, we'll be using it as a template. So make a copy of the file and name it whatever you want.

![image](https://github.com/user-attachments/assets/e09955eb-6c27-4a4c-b062-9c0da57b1f65)

Open the new json file in any text editor to setup the card.
Each card file contains 7 variables that define that card:
| Variable  | Definition | Example |
| ------------- | ------------- | ------------- |
| cardID  | The internal ID for the card. **Must be unique!**.  | tutorial_card |
| cardName  | The display name for the card.  | Tutorial Card |
| rarity  | The "rarity" of the card. You must choose from Common, Uncommon, Rare, Super Rare, Ultra Rare, or Secret Rare  | Super Rare |
| desc  | The flavor-text for the card.  | A tutorial card. |
| pack  | The "packID" this card can be found in. **Must match to an existing "packID"!**  | base |
| cardColor  | The color of the card in ARGB format. Can be either in the form of AARRGGBB or an Integer. Use a website like https://argb-int-calculator.netlify.app/ to find the integer value.  | FFFFC800 |
| weight  | The "weight" of the card in the pack. Or how likely it is to be pulled.  | 50 |

![image](https://github.com/user-attachments/assets/e9ce4ca3-02cc-4dd2-8291-54fd393923e4)

Now you can save the file, and you can see your new card in game with /givecard tutorial_card 0 1.

![image](https://github.com/user-attachments/assets/1839c861-3564-481b-a703-3eb84e623e3a)


# Creating custom packs
Creating a custom pack is much the same as creating a custom card. Except you **cannot** remove or edit "base.json". Doing so will result in a crash or unexpected behavior. But you can still make a copy of it to use as a template. We'll call it, "tutorial_pack". Inside our newly created pack is similar to our custom card.

| Variable  | Definition | Example |
| ------------- | ------------- | ------------- |
| packID | The internal ID of the pack. **Must be unique!** | tutorial_pack |
| packName | The display name for the pack. | Tutorial Pack |
| packColor | The color of the pack in ARGB format. Can be either in the form of AARRGGBB or an Integer. Use a website like https://argb-int-calculator.netlify.app/ to find the integer value. | FF5A00BE |

![image](https://github.com/user-attachments/assets/fe1f8bb9-d970-42f4-adfa-f22cdfc70d1b)

Now you can save the file, and see your new pack in game with /givepack tutorial_pack 1

![image](https://github.com/user-attachments/assets/897b54af-852a-4311-b623-7f86fa02de13)

And we can now go back into our "tutorial_card.json" file and change the pack to "tutorial_pack" so that our tutorial pack gives us our tutorial card.

![image](https://github.com/user-attachments/assets/866ef751-5bc1-41ed-9e41-216a97281c4b)

And now, when we open the tutorial pack in game:

![image](https://github.com/user-attachments/assets/34be197e-b4e3-4b52-9827-75c7e9cb9f14)

We get 9 tutorial cards! (9 is the default number of cards per pack and this is the only card we've added to the pack in this tutorial).