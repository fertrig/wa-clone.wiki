# Assumptions
Since this whatsapp clone will be web-based only, users will use a handle (instead of a phone number) to identify themselves. 

# Scenarios
## Scenario 1 - First time usage
### Context
Luke and Sally would like to talk to each other via a whatsapp clone. Sally is already part of the system. Luke is using the system for the first time.

### Steps
1. Luke goes to the whatsapp clone URL (i.e. https://whatsapp-clone.herokuapp.com)
1. Since it is the first time Luke uses the system, he sees a screen to set up his profile. (a. Profile setup page)
1. Luke sees two fields: handle and name
1. In the handle field, Luke enters his desired handle: agentsmith
1. In the name field, Luke enters his full name: Luke Niles
1. Luke submits his profile
1. Luke then sees an empty chat list with a message stating “Looks like you don’t have any contacts yet, click below to start adding contacts” (b. Chats page - no contacts)
1. Luke clicks Add Contact (b-1. Add Contact popup)
1. Luke sees the add-contact screen with one field: contact handle
1. In the contact handle field, Luke enters Sally’s handle: snowflake
1. Luke submits the add-contact screen
1. Luke now sees the chat list with one chat item (b. Chats page)
1. The chat item on the list shows an S as an icon (Sally’s first initial) and Sally’s full name: Sally Vivaldi
1. Luke clicks on the Sally chat
1. Luke sees the chat screen, from top to bottom Luke sees: (c. Chat page)
    1. an arrow to go back to the chat list,
    1. an S icon
    1. Sally’s full name
    1. an area where message will go,
    1. and a text box where he can enter messages.
1. Luke enters a message in the text box “Hi, Sally” and hits enter
1. Luke sees the message added to the message list
1. After an instant, Luke sees one checkmark under the message (indicating the server has received the message)
1. An instant later, Luke sees a second checkmark under the message (indicating that Sally has received the message)
1. A few second later, Luke sees Sally’s reply “Took you long enough!”
1. Each message displays the time when it was sent

## Scenario 2 - Multiple chats
### Context
Luke has already added 5 contacts (b. Chats page) and he has been offline. While he was offline, 3 of his contacts sent him messages Luke hasn’t read yet. (b-2. Different status of Chats: Read or Unread indicators)

### Steps
1. Luke goes to the whatsapp clone url
1. Luke sees a button to add more contacts and the chat list
1. The chat list has 5 items, one for each of his contacts
1. 3 of those items have unread counters
1. Luke goes to the first chat with unread messages
1. Luke reads the new messages, then goes back to the chat list
1. Luke now sees only 2 of the items with unread counters
1. While Luke is on the chat list he sees the unread counter appearing on another chat, he has received yet another new message
