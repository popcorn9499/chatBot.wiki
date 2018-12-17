## Explaination

Chatbot is a module designed to relay messages from channels to other channels as specified.

###Configuration

You have two parts to configure. Chatbot.json and chatbotIdentifier.json
the configs are located under `.\configs\chatbot\`

### chatbot.json

This is the part of the config for relaying messages around to relay the messages between different channels defining where everything should go.


basically to make a channel relayed you have to

```

"thing2":{ //this is just a name to make a new section in the json config (may be used later)
        "From":{ //these define where messages come from
            "Channel": "Youtube", //defines the channel to come from
            "Service": "Youtube", //defines the server the channel and server r in
            "Server": "Youtube", //defines the server the channel and messages from from
            "Module": "Site" //defines the module for the channel to come from by default. (for now always site)
        },
        "To":{ //where the messages go to
            "Channel": "test", //the channel messages go to
            "Service": "Discord", //the service messages go to (different sites avaliable
            "Server": "Popicraft Network", //the server in said service messages go to
            "Module": "Site" //defines the module for the channel to come from by default. (for now always site)
        }
    }
```
please remove the comments if copying and pasting to the chatbot.json file
comments are (// whatever behind this)

You can have multiple channels just by following the json format and making more of the same thing just with a different key


### chatbotIdentifier.json



