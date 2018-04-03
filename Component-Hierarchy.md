# Component Hierarchy

## Functional Component Hierarchy

+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar

### `Nav`
+ functional component

### `MessageList`
components: `MessageListContainer` + `MessageList`
+ state: `conversations`
+ dispatch: `fetchLatestMessage` (or method on user class `most_recent_message`
+ `MessageListItem`

*Note:* All other components are rendered inside of MainPage

## MainPage

### `FriendBar`
functional component

### `MessageView`
functional component with subcomponents:
+ `LiveChat`
+ `MessageInput`
+ `MessageAdditions`
+ `FriendDetails`

#### `LiveChat`
components: `ChatRoomContainer` + `ChatRoom`
+ state: `messages`
+ dispatch: `fetchMessages`

#### `MessageInput`
components: `MessageInputContainer` + `MessageInput`
+ dispatch: `createMessage`

#### `MessageAdditions`
functional component
+ may need container for bonuses

#### `FriendDetails`
functional component

## `Footer`
+ (haven't decided what this is for, but will include anyway for now)