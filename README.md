# Frouros - IoT Fire Detection Dashboard

## Overview

Real-time fire detection system dashboard with Firebase Realtime Database integration. Monitors temperature, gas levels, and flame detection with live updates and historical reporting from ESP32 IoT device.

## Features

- **Real-time Monitoring**: Live sensor data updates via Firebase
- **Smart Alerts**: Automatic status detection (SAFE, WARNING, FIRE DETECTED)
- **Historical Reports**: Complete event logging and analytics
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Data Export**: Export reports to CSV
- **Interactive Charts**: Visualize trends and statistics

## Quick Start

### 1. Firebase Setup

Firebase credentials are now loaded from `.env`.

Required keys:
- `FIREBASE_API_KEY`
- `FIREBASE_AUTH_DOMAIN`
- `FIREBASE_DATABASE_URL`
- `FIREBASE_PROJECT_ID`
- `FIREBASE_STORAGE_BUCKET`
- `FIREBASE_MESSAGING_SENDER_ID`
- `FIREBASE_APP_ID`

### 2. Database Structure

Set up your Firebase Realtime Database with this structure (automatically populated by ESP32):

```json
{
  "FireSystem": {
    "Temperature": 25.5,
    "Humidity": 60,
    "Gas": 1500,
    "Flame": 4095,
    "Alert": "SAFE",
    "AlertFlame": false,
    "AlertGas": false,
    "AlertTemp": false,
    "Timestamp": "14:30:15"
  }
}
```

Detailed setup instructions: See [FIREBASE_SETUP.md](FIREBASE_SETUP.md)

### 3. Database Rules

Enable read/write access in Firebase Console:

```json
{
  "rules": {
    "FireSystem": {
      ".read": true,
      ".write": true
    }
  }
}
```

### 4. Open Dashboard

Simply open `index.html` in your web browser, or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve
```

Then navigate to:
- `http://localhost:8000/index.html` for Dashboard
- `http://localhost:8000/report.html` for Reports

## Testing

To test the Firebase integration:

1. Go to Firebase Console
2. Navigate to Realtime Database
3. Add data to `/FireSystem` with the structure shown above
4. Watch the dashboard update in real-time
5. Or connect your ESP32 device and it will automatically upload sensor data every 3 seconds

## Status Logic

The ESP32 device automatically determines status based on sensor values:

- **FIRE DETECTED**: `Gas > 3000 ADC` OR `Flame < threshold` (calibrated)
- **WARNING**: `Temperature > threshold` (calibrated) and not fire detected
- **SAFE**: All other conditions

## Hardware Components

### ESP32 IoT Device Setup

- **ESP32 DevKit**: Main controller with WiFi connectivity
- **DHT11 Sensor** (GPIO 4): Temperature and humidity monitoring
- **MQ2 Gas Sensor** (GPIO 34): Detects combustible gases (0-4095 ADC value)
- **Flame Sensor** (GPIO 35): Infrared flame detection (lower value = flame detected)
- **Buzzer** (GPIO 5): Audio alerts for fire detection

The ESP32 uploads sensor readings to Firebase every 3 seconds.
}
```

### Python Example

```python
import firebase_admin
from firebase_admin import credentials, db

cred = credentials.Certificate("serviceAccountKey.json")
firebase_admin.initialize_app(cred, {
    'databaseURL': 'https://frouros-2005-default-rtdb.firebaseio.com'
})

# Update sensor data
ref = db.reference('sensors/latest')
}
```

### Python Testing Script (Optional)

For manual testing without ESP32 hardware:

```python
ref.set({
    'Temperature': 25.5,
    'Humidity': 60,
    'Gas': 1500,
    'Flame': 4095,
    'Alert': 'SAFE',
    'AlertFlame': False,
    'AlertGas': False,
    'AlertTemp': False,
    'Timestamp': '14:30:15'
})
```

## Project Structure

```
IOT/
├── index.html              # Main dashboard page
├── scripts.js              # Firebase integration & dashboard logic
├── styles.css              # Dashboard styling
├── FIREBASE_SETUP.md       # Detailed Firebase setup guide
├── README.md               # This file
├── app.py                  # Legacy Flask backend (optional)
└── requirements.txt        # Python dependencies (optional)
```

## Troubleshooting

### Dashboard not updating
- Check browser console for errors (F12)
- Verify Firebase configuration in [scripts.js](scripts.js)
- Ensure database rules allow read access to `/FireSystem`
- Check if ESP32 is connected and uploading data
- Verify data exists at `/FireSystem` in Firebase Console

### No historical data
- Event logs are automatically generated from alert conditions
- Ensure ESP32 is triggering alerts (gas, flame, or temperature thresholds)
- Check that alert conditions are being met in the sensor readings

### Connection errors
- Verify Firebase project is active
- Check API key and database URL are correct in both ESP32 code and [scripts.js](scripts.js)
- Ensure Realtime Database is enabled in Firebase project
- Check ESP32 WiFi connection and serial monitor output

## License

© 2026 Frouros. All rights reserved.

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request