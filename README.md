# Telegram AI Automation Assistant

This project provides an intelligent automation system that integrates Telegram messaging with various productivity tools including Gmail and Google Calendar. The system handles both text and voice messages from Telegram users and processes them through AI-powered agents.

## Features

- **Voice Message Processing**: Automatically transcribes voice messages from Telegram using OpenAI's speech-to-text capabilities
- **Text Message Handling**: Processes text commands sent via Telegram
- **Email Management**: 
  - Summarizes incoming emails
  - Sends new emails with proper formatting
- **Calendar Integration**:
  - Schedules new appointments
  - Retrieves existing calendar events
- **AI-Powered Responses**: Natural language processing for understanding and responding to user requests
- **Conversation Memory**: Maintains context across multiple interactions

## Architecture

The system consists of two main workflows:

### Main Telegram Workflow
- Receives messages from Telegram
- Routes messages based on type (text or voice)
- Processes voice messages through transcription service
- Handles text messages directly
- Routes processed input to AI agent
- Responds back to Telegram chat

### Sub-Workflow for Web Search
- Dedicated search functionality
- Access to Wikipedia and Hacker News
- Can be called by the main workflow as needed

## Setup Requirements

- Telegram Bot API token
- OpenAI API key
- Gmail OAuth2 credentials
- Google Calendar OAuth2 credentials

## How It Works

1. User sends a message (text or voice) to the Telegram bot
2. System identifies message type and routes appropriately
3. For voice messages: audio is downloaded and transcribed
4. Processed text is sent to AI agent with custom instructions
5. AI determines which tools to use based on request
6. Results are returned to the user via Telegram
7. Conversation history is maintained for context

## Use Cases

- Schedule meetings by sending voice or text messages to Telegram
- Get summaries of recent emails
- Send emails without typing on mobile
- Check calendar availability
- Get information through web searches