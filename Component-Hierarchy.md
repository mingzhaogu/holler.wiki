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
    - `MessageList`
  + `MainPage` (all other Components are rendered inside here)
    - `FriendBar`
    - `MessageView`
      * `LiveChat`
      * `Input`
      * `MessageAdditions`
    - `FriendDetails` (retractable)
  + `Footer` (haven't decided what this is for, but will include anyway for now)