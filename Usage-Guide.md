# Overview 
The Front End is the primary attraction of this ecosystem, as it has the most features, namely, it takes advantage of features added in by Discord, called slash commands, which are commands that can link back to functions predefined by the developer, with the advantage of a convenient interface for users.

# Running the Program
0. Have the [Ayakashi Backend](https://github.com/Project-Netherworld/Ayakashi) currently running. 
1. **It is imperative to make sure that the configuration file that you downloaded from the settings builder is with the config folder. Otherwise, the program will not work properly. If you do not have said folder, you will need to make it within the same directory as the Front End.**
2. **To run the program, you will need to pass the configuration file like such:**
`python netherworld_main “your_config_file_here.json”`. Some installations of Python 3 utilize `python3` as a prefix to run python commands instead, so if this is the case, run the command as such instead:
`python3 netherworld_main “your_config_file_here.json”`
3a. If you are utilizing the discord frontend, you'll be able to verify that the program works if your chatbot is online(marked off by a green dot near their profile picture), and on top of that, has access to slash commands as seen below:![Picture of the settings, including all the slash commands pulled up.](https://github.com/Project-Netherworld/.github/blob/main/images/image30.png?raw=true)

If your bot is not online, it likely is a problem to deal with either the program or your bot’s `token` setting. If slash commands do not show up, there is an issue with your `main_guild_id` setting.

3b. If you are utilizing the terminal front end, you'll be able to verify that the program works if your chatbot responds to one of your messages. 

# Using the Bot: Discord
## Chatting
Using the bot is as simple as talking to it! If `Conditional Response Only?` wasn't checked, you can send any message to a channel the bot is enabled in, and it will automatically reply. Otherwise, call it by one of its nicknames for what you put in `Bot Nicknames` for its settings file, mentioning it, or replying to any of its messages. 

## Slash commands
Using each slash command is as simple as typing / and then the command's name. This section will describe the commands in brief, however, much of the command is documented through the discord command descriptions as seen in the below screenshot:

### Displaying a Chatbot's memories
For instance, if a user were to use `/display_memories`, the chatbot’s memory would be displayed as such:
![An image displaying the chatbot's memories.](https://github.com/Project-Netherworld/.github/blob/main/images/image31.png?raw=true)
In this case, `/display_memories` just displays all of the chat history excluding the prompt. This can help in debugging the bot's memories, though is used more to quickly look through the chat.

### Clearing Memories
`/clear_memories` is similarly terse in use, when used, it simply clears the memories. This can be useful especially if the bot is too repetitive, as oftentimes messages can have a cascading effect.
![Image of the bot's memories being cleared.](https://github.com/Project-Netherworld/.github/blob/main/images/image32.png?raw=true)

### Regenerating a Response
**`/regenerate` only works if you have do_sample = True enabled. In the settings builder, this is the option "Use stochastic sampling?" under sampler settings.**

This command also will only work if the last message is yours, the chat history isn’t empty, and the last message was a reply. This is to ensure people don't erase the bot's conversation with other people, or to try regenerating based on other people's conversations. 

That being said, it can help when you are given a response you don’t like, or just adding variety to the conversation:

Before:
![Image of the non re-generated text. The text the chatbot says is "Hello Octavius" in response to "Hi Miller."](https://github.com/Project-Netherworld/.github/blob/main/images/image34.png?raw=true)

After: 
![Image of the regenerated text. The text the chatbot now says is "Hey Miller" in response to "Hi Miller", where it said "Hey Octavius" prior ](https://github.com/Project-Netherworld/.github/blob/main/images/image1.png?raw=true)

### Autocompleting your next response

   `/autocomplete` Guesses/autocompletes the next response you'll make. This can allow for some hilarious situations, or some much needed assistance in what to say if you don't know what to say. Here it is in action: ![The conversation with an example of autocomplete in action. Octavius: Hi miller. Miller: Hi Octavius. Octavius(Autocompleted): What's up? Miller: Nothing much.](https://github.com/Project-Netherworld/.github/blob/main/images/image33.png?raw=true)
  
 ### Generating Text Independent of the Chatbot
 `/generate` generates text totally independent of the chatbot. This means any memories, bot personality, or settings play a role in the generated text as a result of this command. This command has a lot of parameters, so please look towards the wiki of the settings builder for more. 

The main purpose of this command is to generate short stories. 

The only difference from the main settings shown in the settings builder (outside of names) is that it uses `max_new_tokens` rather than `max_length`, as this command isn’t bound by the chatbot’s memories.

For example, here is a short story created from this command: 
![An example of a short story generated. "Once upon a time, the world was ruled by gods."](https://github.com/Project-Netherworld/.github/blob/main/images/image2.png?raw=true)
 
 ### Changing a Bot's Settings on the Fly
 `/change_settings` allows a user to change a bot's settings via discord slash command. Like the previous section, all of the commands will not be explained here for brevity's sake, and instead, one can find an explanation on the [Settings Builder wiki](https://github.com/Project-Netherworld/IdolaDeus/wiki/List-of-Setting-Descriptions). The key difference is the limitations of this command and the removal of certain settings, such as the prompt, as those settings typically take much longer to edit. 

![Image of the settings being changed.](https://github.com/Project-Netherworld/.github/blob/main/images/image3.png?raw=true)