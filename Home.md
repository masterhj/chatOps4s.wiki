# ChatOps4s - Slack Integration

A just a start to Build a library a very Basic or even a broken one...continously workiing on it...

## Project Structure

```
chatops4s/
├── build.sbt                             
├── project/
│   ├── build.properties                   
│   └── plugins.sbt                        
└── modules/
    ├── chatops4s-core/                     
    │   └── src/main/scala/chatops4s
    │       └── package.scala               
    ├── chatops4s-slack/                    
    │   ├── src/main/scala/chatops4s/slack/
    │   │   ├── models/
    │   │   │   └── SlackModels.scala       
    │   │   ├── SlackClient.scala          
    │   │   ├── SlackOutboundGateway.scala  
    │   │   ├── SlackInboundGateway.scala  
    │   │   ├── SlackServer.scala           
    │   │   └── SlackGateway.scala          
    │   ├── src/test/scala/chatops4s/slack/
    │   │   ├── SlackClientSpec.scala       
    │   │   └── SlackGatewayIntegrationSpec.scala
    │   └── src/main/resources/
    │       └── logback.xml                 
    └── chatops4s-examples/                 
        └── src/main/scala/chatops4s/examples/slack/
            ├── Main.scala                  
            └── SimpleExample.scala         
```

## Features

✅ **Clean API**: Simple, composable interfaces for sending messages and handling interactions  
✅ **High Performance**: Built with Cats Effect, STTP, and Tapir for async, non-blocking operations  
✅ **Minimal Dependencies**: Carefully selected, lightweight dependencies  
✅ **Interactive Buttons**: Support for Slack's interactive button components  
✅ **Thread Replies**: Send follow-up messages in threads  
✅ **Comprehensive Testing**: STTP testing framework with real Slack API response mocking  
✅ **Type Safety**: Full Scala 3 type safety with Circe JSON handling  

## Quick Start

### 1. Setup Slack App

1. Create a new Slack app at https://api.slack.com/apps
2. Add the following Bot Token Scopes:
   - `chat:write` - Send messages
   - `chat:write.public` - Send messages to channels the bot isn't in
3. Instell the app to your workspace
4. Copy the Bot User OAuth Token (starts with `xoxb-your token`)
5. Copy the Signing Secret from Basic Information

### This is just a guide for a users who want to setup Slack Bot from scartch
### 2. Environment Variables

```bash
export SLACK_BOT_TOKEN="xoxb-my-bot-token"
export SLACK_SIGNING_SECRET="your-signing-secret"
export SLACK_CHANNEL_ID="C1234567890" 
export PORT="3000"  
```



## Testing

The library includes comprehensive tests using STTP's testing framework:

```bash
# Run all tests
sbt test
# Run only Slack module tests
sbt "chatops4s-slack/test"
# Run specific test
sbt "chatops4s-slack/testOnly *SlackClientSpec"
```

## Configuration

### SlackConfig

```scala
case class SlackConfig(
  botToken: String,       
  signingSecret: String, 
  port: Int = 3000        
)
```

### Server Setup

For interactive buttons to work, your server needs to be accessible by Slack:

1. **Local Development**: Use ngrok or similar:
   ```bash
   ngrok http 3000
   ```

2. **Production**: Deploy to any cloud provider and ensure HTTPS



