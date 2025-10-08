# Health Records PWA

Offline-first Progressive Web App for rural ASHA/PHC workers on low-end Android devices.

## Features

### Core Functionality
- **Offline-First Architecture**: All data stored in IndexedDB, works completely offline
- **PWA Capabilities**: Installable, works offline, app-like experience
- **Voice Input**: Web Speech API for voice-to-text transcription
- **SOS Emergency**: Quick emergency SMS with patient info and GPS location
- **Smart Sync**: Auto-sync when online, manual sync option, unsynced badge counter
- **Export/Import**: JSON and CSV export, JSON import for data portability

### Screens
1. **Onboarding + Login**: Worker registration with voice input test
2. **Patient List**: Search, filter by gender/village, sync status badges
3. **Patient Detail**: Full patient info, visits, reminders, call/SOS actions
4. **Add Patient**: Minimal fields with voice input for all text fields
5. **Add Visit**: Symptoms, vitals, diagnosis, treatment with voice input
6. **Reminders**: Upcoming/completed tabs, mark done, call patient
7. **Sync Center**: View unsynced records, manual sync, export/import
8. **Eligibility Wizard**: Step-by-step eligibility check for government programs
9. **Settings**: Language selector, permissions testing, data management

## Testing Guide

### 1. Install as PWA

**Desktop (Chrome/Edge):**
- Open `http://localhost:5173` (or your dev server URL)
- Click the install icon in the address bar (⊕)
- Or: Menu → Install Health Records PWA

**Android:**
- Open in Chrome
- Tap menu (⋮) → "Add to Home screen"
- Or: Chrome will show banner "Add Health Records to Home screen"

**iOS (Safari):**
- Open in Safari
- Tap Share button → "Add to Home Screen"

### 2. Test Offline Functionality

**Method 1: DevTools**
1. Open DevTools (F12)
2. Go to Network tab
3. Check "Offline" checkbox
4. Reload page - app should still work
5. Add a patient - should save locally with "Unsynced" badge

**Method 2: Airplane Mode**
1. Enable Airplane Mode on device
2. Open installed PWA
3. Add patients, visits, reminders
4. All should save locally
5. Check Sync Center - should show unsynced count

**Method 3: Service Worker**
1. Open DevTools → Application tab
2. Service Workers section → check "Offline"
3. Test all features

### 3. Test Voice Input

**Prerequisites:**
- HTTPS or localhost (required for microphone access)
- Microphone permission granted

**Steps:**
1. **Voice Test on Login**: Click "Test Microphone" button
2. **Voice Search**: Patient list → microphone icon → speak patient name
3. **Voice Forms**: Any text field with mic icon → click → speak
4. **Verification**: Text should appear in field as you speak

**Troubleshooting:**
- If blocked: Check browser settings → Site permissions → Microphone
- If not working: Check browser support (works in Chrome, Edge, Safari)
- Check console for errors

### 4. Test SOS Function

**With Location Permission:**
1. Open patient detail
2. Click "SOS" button
3. Confirm dialog appears
4. Should open SMS app with:
   - Patient name, age, village
   - Worker name and phone
   - GPS coordinates (lat,lng)
   - Timestamp
5. Message also copied to clipboard as fallback

**Without Location Permission:**
1. Same flow but location shows "Location unavailable"
2. SMS still opens with all other info

**Fallback Test:**
- If SMS doesn't open, check if text copied to clipboard
- Paste in notes app to verify

### 5. Test Sync

**Online Sync:**
1. Add patients/visits/reminders offline
2. Note unsynced badge count
3. Go online (disable offline mode)
4. Click sync button or wait for auto-sync
5. Badge should clear
6. Records marked as synced

**Manual Sync:**
1. Navigate to Sync Center
2. View unsynced records list
3. Click "Sync Now"
4. Should show success message
5. List should clear

**Export/Import:**
1. Sync Center → "Export JSON"
2. Downloads `health-records-[timestamp].json`
3. Open in text editor to verify data
4. Sync Center → "Import JSON" → select file
5. Data should be imported

### 6. Test Reminders

**Create Reminder:**
1. Open patient detail
2. Click "Set Reminder"
3. Select type, date/time, message
4. Save - reminder appears in patient detail
5. Navigate to Reminders view - should appear in "Upcoming" tab

**Mark as Done:**
1. Reminders view → Upcoming tab
2. Click "Mark Done" on reminder
3. Should move to "Completed" tab
4. Badge count should decrease

**Call from Reminder:**
1. Reminder with phone number
2. Click "Call" button
3. Should open phone dialer

### 7. Test Accessibility

**Screen Reader:**
- Enable screen reader (NVDA, JAWS, VoiceOver)
- Navigate app - all buttons/links should be announced
- ARIA labels present on icon buttons

**High Contrast:**
- OS Settings → Enable High Contrast mode
- App should remain readable

**Touch Targets:**
- All buttons minimum 44x44px
- Easy to tap on small screens

**Keyboard Navigation:**
- Tab through all interactive elements
- Enter/Space to activate buttons
- Forms should be keyboard accessible

## Development

### Run Locally
```bash
npm install
npm run dev
```

### Build
```bash
npm run build
```

### Test PWA
```bash
npm run build
npm run preview
```

### Project Structure
```
/
├── index.html          # Main HTML structure
├── styles.css          # Mobile-first responsive styles
├── app.js              # Core app logic, IndexedDB, sync, voice
├── service-worker.js   # Offline caching strategy
├── manifest.json       # PWA configuration
└── README.md           # This file
```

## Browser Support

- **Chrome/Edge**: Full support (all features)
- **Safari**: Full support (iOS PWA support)
- **Firefox**: Most features (limited voice recognition)
- **Opera**: Full support

## Minimum Requirements

- **Device**: 1GB RAM, Android 5.0+
- **Browser**: Chrome 67+, Safari 11.1+
- **Network**: Works offline, syncs when online
- **Storage**: 50MB+ free space for IndexedDB

## Acceptance Tests

### ✅ Test 1: Offline Patient Creation
1. Go offline
2. Add patient with name "Test Patient"
3. Verify unsynced badge appears (count = 1)
4. Go to Sync Center
5. Verify patient appears in unsynced list

### ✅ Test 2: Auto Sync
1. While offline, add 3 patients
2. Verify badge shows 3
3. Go online
4. Wait or click sync button
5. Verify badge clears
6. Verify patients marked as synced

### ✅ Test 3: Voice Transcription
1. Click microphone on patient name field
2. Speak "John Doe"
3. Verify text appears in field
4. Click Save
5. Verify patient saved with spoken name

### ✅ Test 4: SOS Function
1. Add patient with name and village
2. Open patient detail
3. Click SOS
4. Confirm dialog
5. Verify SMS opens with patient info OR clipboard contains info
6. Verify GPS coordinates included (or "unavailable")

### ✅ Test 5: Reminder Persistence
1. Create reminder for tomorrow
2. Close browser/app
3. Reopen
4. Navigate to Reminders
5. Verify reminder still exists

### ✅ Test 6: PWA Installation
1. Open in browser
2. Install as PWA
3. Close browser
4. Open PWA from home screen
5. Verify works independently of browser
6. Verify offline functionality

## Data Export Format

### JSON Export
```json
{
  "workers": [...],
  "patients": [
    {
      "id": "timestamp-random",
      "workerId": "worker-id",
      "name": "Patient Name",
      "age": 45,
      "gender": "Female",
      "phone": "9876543210",
      "village": "Village Name",
      "bloodGroup": "B+",
      "medicalHistory": "Diabetes, Hypertension",
      "synced": true,
      "createdAt": "2025-10-01T10:30:00Z",
      "updatedAt": "2025-10-01T10:30:00Z"
    }
  ],
  "visits": [...],
  "reminders": [...],
  "exportDate": "2025-10-01T12:00:00Z"
}
```

### CSV Export (Patients)
```csv
Name,Age,Gender,Phone,Village,Blood Group,Medical History
"Patient Name",45,"Female","9876543210","Village Name","B+","Diabetes, Hypertension"
```

## Troubleshooting

### PWA Not Installing
- Check manifest.json is served with correct MIME type
- Verify HTTPS (or localhost)
- Check DevTools → Application → Manifest for errors

### Voice Input Not Working
- Grant microphone permission
- Use HTTPS or localhost
- Check browser compatibility
- Test with "Test Microphone" button first

### Offline Not Working
- Check Service Worker registered (DevTools → Application → Service Workers)
- Clear cache and reload
- Check IndexedDB for data (DevTools → Application → IndexedDB)

### SOS Not Opening SMS
- Check device has SMS app installed
- Verify URI format: `sms:?body=...`
- Check clipboard as fallback

### Data Not Syncing
- Check online status (green indicator)
- View Sync Center for unsynced records
- Check browser console for errors
- Try manual export as backup

## License

This PWA is designed for rural healthcare workers. Use freely for health and humanitarian purposes.