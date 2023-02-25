````
#timeOfDayGreeting(getTimeOfDay)
- IF: ${getTimeOfDay == 'morning'}
- Buongiorno!
- ELSEIF: ${getTimeOfDay == 'afternoon'}
- Buon pomeriggio!
- ELSE:
- Buonasera!

#CardActionTemplate(title, text, value, type)
[CardAction
   Title = ${title}
   Value = ${value}
   Text = ${title}
   Type = ${type}
   displayText = ${title}
]
#GenericHeroCards(title, items)
[Activity
    Text = ${title}
    Attachments = ${foreach(items,x,GenericHeroCard_noButton(x.title,x.subtitle,x.description,x.image))}
    AttachmentLayout = carousel
]
#GenericHeroCard_noButton(title,subtitle,text,imageUrl)
[HeroCard     
    title = ${title}
    subtitle =${subtitle}
    text=${text}
    images = ${imageUrl}    
]
#GenericHeroCard(title,description,text,imageUrl,buttonText)
[HeroCard     
    title = ${title}
    subtitle =${description}
    text=${text}
    images = ${imageUrl}
    buttons = ${CardActionTemplate(buttonText,buttonText,buttonText,"imBack")}
]

# Adaptive card

#adaptivedefinition()
- ```{
    "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
    "type": "AdaptiveCard",
    "version": "1.3",
    "body": [
        {
            "type": "TextBlock",
            "text": "Select device",            
            "style": "heading"
        },
        {
            "type": "Input.ChoiceSet",
            "id": "deviceModel",
            "value": "Device",
            "choices": [
                {
                    "$data": "Printer1",
                    "title": "Printer1",
                    "value": "Printer1"
                },
                {
                    "$data": "Printer2",
                    "title": "Printer2",
                    "value": "Printer2"
                },
                {
                    "$data": "Not Present",
                    "title": "Not Present",
                    "value": "Not Present"
                }
            ],
            "placeholder": "Select your device"
        }
    ],
    "actions": [
        {
            "type": "Action.Submit",
            "title": "Confirm",
            "data": {
                "x": "Confirm"
            }
        }
    ]
}```
# TextInput_Prompt_DXCLLc()
[Activity
    Text = text
    Attachments = ${json(adaptivedefinition())}
]
