# Bluebird Component Hierarchy

## General
+ `App`
  + `NavBar`
    + `FriendBar`
  + `MainPage` (all other Components are rendered inside here)
    + `MessageList`
    + `MessageView`
      + `LiveChat`
      + `Input`
      + `MessageNav`
    + `FriendDetails`
  + `Footer`

## Alternate
+ `App`
  + `NavBar` (left column)
    - `Nav`
    - `MessageList` - (all conversations/users in the conversation)
  + `MainPage` (all other Components are rendered inside here)
    - `FriendBar` - (friend details)
    - `MessageView`
      * `LiveChat` - (conversation messages)
      * `Input` - (maintain it's own state, add to messages/conversation)
      * `MessageAdditions`
    - `FriendDetails` (retractable, friend details)
  + `Footer` (haven't decided what this is for, but will include anyway for now)