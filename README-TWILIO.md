# MediVault - Twilio Emergency Integration

This document provides instructions on how to set up and use the Twilio integration for emergency calls and SMS in the MediVault application.

## Features

- **Emergency Calls**: When a user clicks the "Call Emergency Services" button on the emergency page, the system automatically initiates a call to the primary emergency contact.
- **SMS Notifications**: The system sends SMS messages with the user's current location and medical information to all emergency contacts.
- **Location Sharing**: The user's current geolocation is included in emergency notifications.
- **Medical Information**: Critical medical information (blood type, allergies, conditions) is included in emergency notifications.

## Setup Instructions

### 1. Twilio Account Setup

1. Sign up for a Twilio account at [twilio.com](https://www.twilio.com/)
2. Purchase a Twilio phone number with voice and SMS capabilities
3. Locate your Account SID and Auth Token from the Twilio Dashboard

### 2. Backend Configuration

1. Open the `.env` file in the `backend` directory
2. Update the following values with your Twilio credentials:
   ```
   TWILIO_ACCOUNT_SID=your_account_sid
   TWILIO_AUTH_TOKEN=your_auth_token
   TWILIO_PHONE_NUMBER=your_twilio_phone_number
   ```

### 3. Running the Backend

1. Navigate to the backend directory:
   ```
   cd backend
   ```

2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Start the Flask server:
   ```
   python app.py
   ```

### 4. Emergency Contact Configuration

For the emergency feature to work properly, users need to configure their emergency contacts:

1. Log in to MediVault
2. Navigate to the Profile or Settings page
3. Add emergency contacts with their names, relationships, and phone numbers
4. Make sure to include the phone number in international format (e.g., +1XXXXXXXXXX)

## How It Works

1. When a user activates the emergency feature, the system:
   - Captures the user's current geolocation (if available)
   - Retrieves the user's emergency contacts and medical information
   - Makes an API call to the backend server

2. The backend server:
   - Sends SMS messages to all emergency contacts with location and medical info
   - Initiates a voice call to the primary emergency contact
   - Returns success/failure status to the frontend

3. The voice call includes TwiML instructions that:
   - Informs the recipient that this is an emergency alert
   - Directs them to check their text messages for more information
   - Repeats the information to ensure clarity

## Testing

For testing purposes, you can:

1. Use your own phone number as an emergency contact
2. Use the Twilio test credentials in development mode
3. Check the Twilio console to verify SMS and call logs

## Limitations

- Free Twilio accounts have limitations on API usage
- Trial accounts can only send SMS to verified numbers
- The system requires internet connectivity to function properly
- Location accuracy depends on the user's device capabilities

## Troubleshooting

- If calls or SMS are not being sent, check the Twilio console for error messages
- Ensure your Twilio account has sufficient credits
- Verify that phone numbers are in the correct international format
- For trial accounts, make sure recipient numbers are verified
- Check the backend server logs for any API errors 