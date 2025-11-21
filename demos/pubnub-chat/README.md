# PubNub Real-Time Chat Demo

A fully functional real-time chat application built with PubNub's JavaScript SDK.

## Features

- **Real-time messaging**: Messages are delivered instantly with sub-30ms latency
- **User presence**: See how many users are currently online
- **Beautiful UI**: Modern, responsive design with smooth animations
- **System notifications**: Join/leave notifications for users
- **User identification**: Each user has their own username
- **Message history**: All messages are displayed in chronological order

## Technologies Used

- **PubNub JavaScript SDK**: Real-time publish/subscribe messaging
- **HTML5/CSS3**: Modern, responsive UI design
- **Vanilla JavaScript**: No framework dependencies

## How It Works

### PubNub Core Concepts

1. **Publish/Subscribe Pattern**:
   - Users publish messages to a channel
   - All users subscribed to that channel receive the messages instantly

2. **Channels**:
   - This app uses a single channel: `pubnub-demo-chat`
   - All users join this channel to participate in the chat

3. **Presence**:
   - Tracks who is currently in the channel
   - Shows online user count in real-time

4. **User IDs**:
   - Each user has a unique identifier (their username)
   - Used to distinguish between different chat participants

## Code Highlights

### Initialization
```javascript
pubnub = new PubNub({
    publishKey: 'demo',
    subscribeKey: 'demo',
    userId: username
});
```

### Publishing Messages
```javascript
pubnub.publish({
    channel: CHANNEL,
    message: {
        sender: currentUser,
        text: text,
        timestamp: new Date().toISOString()
    }
});
```

### Subscribing to Messages
```javascript
pubnub.addListener({
    message: function(event) {
        displayMessage(event.message);
    }
});

pubnub.subscribe({
    channels: [CHANNEL],
    withPresence: true
});
```

## How to Use

1. **Open the application**: Simply open `index.html` in a web browser
2. **Enter a username**: Type your desired username in the input field
3. **Click "Join Chat"**: You'll be connected to the chat room
4. **Start chatting**: Type messages and press Enter or click Send
5. **Test real-time**: Open the page in multiple browser tabs/windows to see real-time synchronization

## API Keys

This demo uses PubNub's public demo keys:
- **Publish Key**: `demo`
- **Subscribe Key**: `demo`

**Note**: These demo keys are for testing only and have rate limits. For production applications, create your own keys at [PubNub Admin Portal](https://admin.pubnub.com/).

## Security Features

- **XSS Prevention**: All user input is escaped before display
- **Input Validation**: Username and message length limits
- **Clean Disconnect**: Properly unsubscribes when leaving the page

## Browser Compatibility

Works in all modern browsers that support:
- ES6 JavaScript
- CSS Grid/Flexbox
- Fetch API

## Possible Enhancements

- Message history persistence
- User avatars
- Typing indicators
- Private messages
- File/image sharing
- Emoji support
- Message reactions
- Multiple chat rooms

## Learn More

- [PubNub Documentation](https://www.pubnub.com/docs/)
- [PubNub JavaScript SDK](https://www.pubnub.com/docs/sdks/javascript)
- [PubNub Tutorials](https://www.pubnub.com/tutorials/)

## License

This is a demo application for educational purposes.
