Items in this game are created by using the PopUpUi component. This helps create droppable items and interactable actions.
It looks like this when you hover over it:



![image](https://github.com/Nolankicks/sbox-OpenWorld/assets/95300917/8c9d1898-a823-4c64-90dc-27003efdcbf0)



This component comes with a few fields:
"Name" is the main text that is displayed on the pop-up. The description is the smaller text at the bottom. The selected input in the input that needs to be pressed to interact with the UI.



![image](https://github.com/Nolankicks/sbox-OpenWorld/assets/95300917/8f100059-2276-437e-a40b-6eebfc8cb080)



The function of the item is defined by the action graph tied to the item.



![image](https://github.com/Nolankicks/sbox-OpenWorld/assets/95300917/acc43f13-2af6-4bc6-bb78-c2214197e371)



This can have many functions like picking up a weapon: 



![image](https://github.com/Nolankicks/sbox-OpenWorld/assets/95300917/ce4ca8f9-ec91-4f53-8a87-611ab9ee3322)



Adding ammo to the player:



![image](https://github.com/Nolankicks/sbox-OpenWorld/assets/95300917/fb6bf2f1-c9bf-435d-8866-34a57b6914f1)



Or just logging things to the console:



![image](https://github.com/Nolankicks/sbox-OpenWorld/assets/95300917/9b30b2f2-18f5-41ff-8038-603fc18de14a)

Paste this code into the action graph to preview these nodes:



Adding a weapon: 


actiongraph:H4sIAAAAAAAACp1TXWvCMBR9F/wPpc+tq/20exv4IgwR3HwZQ26TtGSNSUmiIOJ/X2rrap3K2FO45+bck3vuzWE4sCx7vd4Rqajg9rMVOy1UbCk2sZ0EOMpQHrj+BHw3jIjnpiiOXR+8BMLAz/JobDekFUgKGSPK8D4+G2wucBPXkWUdmsMkZnV1z/mJ3/YVqfUor7babuCjc5M1/s1CwJjdwQspKiI1PUn/sOu+qFpq0BQZPAemiHOZ5LA5VXvBeKbJxu4ldStVASqhICMuGPCSolKNMAEcMpJr/2nGd4RrIfdtC10Tpsa7InIKGq4etRCK6sZ+O4h8x+u4rQ/10Rr6Snl509AVsC3pezpV+towA83bLpdM3Dd6KdH1hAx0pq4VLThcOv5Y6nz/f2qdp3/W0yALcr+7s1e91TgPuDBFRPZFkO4tQCHqpAdJNEaB2f8QJm7oTTI3C7zUTSE1PyWNkyTFt0b/+L203rbLWQ8Hx28HrzrgnAMAAA==



Adding ammo:



actiongraph:H4sIAAAAAAAACp1S0WrCMBR9F/yHkufWdW3VbW8yX4QhgpsvQ+SapF1oTEoSBRH/fYkttjrdyp7CPbfnnp5z76Hb8Ty0Wu2o0kwK9OIN/ArKtozYGg1j0l/jNA6iJ4iCpE/D4BkPBkEE4RCSOFqn/UdUkhagGKw51Zb3uSyxqSRl7SrPO5SPbUzc9NA/1+/7gjo9JoqtQSV89G+ykhs0DJyjGp4pWVBl2En7THfGmJ4bMAxbPAWuqd9sCticpo0IGW02El00TSVVAM4hoz0hOYic4Vz3CAWScJqa6GEidlQYqfaVh9qFnfGhqRqDgaufmknNTJk/isPED2tuFYR7qkTfmMhvJjpX+DpUC00rSyvNMgHNjMba/IjTYteEe6v4Xa6Oob2gAZXR+7tfAN+6D+Ow9UhwS/yfAUd9lcIAE1S1N3FJ+8uKXWb2ZS5PrY3C6eqbp9HtHL8BWB+LMcwDAAA=