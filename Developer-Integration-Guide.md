# External API Integration

This guide details the broadcast intents available for third-party applications to interface with Dynamic Island. All interactions are performed by sending standard Android Broadcasts to the specified actions.

## Notification API

The Notification API allows external apps to post temporary pop-ups with support for reply actions and custom buttons.

**Broadcast Action**
`fr.julespvx.dynamicisland.NOTIFICATION_POST`

**Parameters**

| Extra Key | Type | Description |
| :--- | :--- | :--- |
| `key` | String | **Required.** Unique identifier for the notification. Used to update or remove it later. |
| `title` | String | The primary header text. |
| `message` | String | The body text of the notification. |
| `package_name` | String | Optional source package name. |
| `icon` | Bitmap | Optional Bitmap for the icon. |
| `intent_click` | PendingIntent | Fired when the user taps the main island area. |
| `intent_reply` | PendingIntent | Fired when the user submits a text reply. |
| `remote_input_key` | String | The bundle key used to attach the text reply string to the `intent_reply` intent. |
| `action_1_title` | String | Label for the first custom button. |
| `action_1_intent` | PendingIntent | Intent for the first custom button. |
| `action_2_title` | String | Label for the second custom button. |
| `action_2_intent` | PendingIntent | Intent for the second custom button. |

**Removal**
To dismiss a notification, broadcast to `fr.julespvx.dynamicisland.NOTIFICATION_REMOVE` with the extra `key` matching the original post.

### Code Example

```kotlin
val context: Context = getContext() // Your activity or service context

// 1. Create a PendingIntent for when the user taps the notification
val tapIntent = Intent(context, MyActivity::class.java)
val pendingTap = PendingIntent.getActivity(
    context, 0, tapIntent, PendingIntent.FLAG_IMMUTABLE
)

// 2. Build the Broadcast Intent
val intent = Intent("fr.julespvx.dynamicisland.NOTIFICATION_POST").apply {
    putExtra("key", "msg_101")
    putExtra("title", "New Message")
    putExtra("message", "Hey, are we still on for lunch?")
    putExtra("package_name", context.packageName)
    putExtra("intent_click", pendingTap)
    
    // Optional: Add a custom action button
    putExtra("action_1_title", "Archive")
    putExtra("action_1_intent", pendingTap) // Reusing intent for demo
}

// 3. Send
context.sendBroadcast(intent)
```

---

## Music Player API

The Music Player API allows media apps to override system media session detection and push accurate playback state directly to the island.

**Broadcast Action**
`fr.julespvx.dynamicisland.MUSIC_UPDATE`

**Parameters**

| Extra Key | Type | Description |
| :--- | :--- | :--- |
| `title` | String | Track title. |
| `artist` | String | Artist name. |
| `album_art` | Bitmap | Cover art image. |
| `is_playing` | Boolean | `true` if media is currently playing. |
| `duration` | Long | Total track duration in milliseconds. |
| `progress` | Long | Current playback position in milliseconds. |
| `intent_play_pause` | PendingIntent | Action to toggle playback. |
| `intent_next` | PendingIntent | Action to skip to the next track. |
| `intent_previous` | PendingIntent | Action to return to the previous track. |

**Clear**
Broadcast to `fr.julespvx.dynamicisland.MUSIC_CLEAR` to remove the custom state and revert to system media detection.

### Code Example

```kotlin
val intent = Intent("fr.julespvx.dynamicisland.MUSIC_UPDATE").apply {
    putExtra("title", "Blinding Lights")
    putExtra("artist", "The Weeknd")
    putExtra("is_playing", true)
    putExtra("duration", 200000L) // 3:20 total
    putExtra("progress", 45000L)  // 0:45 current position
    
    // Pass PendingIntents that your Service/Activity will handle
    putExtra("intent_play_pause", pendingPlayPauseIntent)
    putExtra("intent_next", pendingNextIntent)
    putExtra("intent_previous", pendingPrevIntent)
    
    // Optional: Pass a Bitmap for album art
    // putExtra("album_art", myBitmap)
}

context.sendBroadcast(intent)
```

---

## Timer API

The Timer API synchronizes external countdowns. It supports both running and paused states with appropriate visualizations.

**Broadcast Action**
`fr.julespvx.dynamicisland.TIMER_UPDATE`

**Parameters**

| Extra Key | Type | Description |
| :--- | :--- | :--- |
| `is_running` | Boolean | `true` if the timer is actively counting down. |
| `base_time` | Long | **If running:** The Unix timestamp (milliseconds) when the timer *ends*. |
| `remaining_ms` | Long | **If paused:** The amount of time remaining in milliseconds. |
| `label` | String | Optional label (e.g., "Work", "Cooking"). |
| `intent_pause` | PendingIntent | Action to pause the timer. |
| `intent_resume` | PendingIntent | Action to resume the timer. |
| `intent_stop` | PendingIntent | Action to stop or reset the timer. |
| `intent_add_1m` | PendingIntent | Action to add one minute to the timer. |

**Clear**
Broadcast to `fr.julespvx.dynamicisland.TIMER_CLEAR` to dismiss the timer immediately.

### Code Example

```kotlin
// Example: Timer ending in 60 seconds from now
val endTime = System.currentTimeMillis() + 60000L

val intent = Intent("fr.julespvx.dynamicisland.TIMER_UPDATE").apply {
    putExtra("is_running", true)
    putExtra("base_time", endTime)
    putExtra("label", "Pomodoro")
    
    // Control Intents
    putExtra("intent_pause", pausePendingIntent)
    putExtra("intent_stop", stopPendingIntent)
    putExtra("intent_add_1m", addMinutePendingIntent)
}

context.sendBroadcast(intent)
```

---

## Voice Recorder API

The Voice Recorder API visualizes active recording sessions.

**Broadcast Action**
`fr.julespvx.dynamicisland.RECORDER_UPDATE`

**Parameters**

| Extra Key | Type | Description |
| :--- | :--- | :--- |
| `is_paused` | Boolean | `true` if the recording is currently paused. |
| `base_time` | Long | **If recording:** The Unix timestamp (milliseconds) when the recording *started*. |
| `duration` | Long | **If paused:** The total recorded duration in milliseconds. |
| `intent_pause` | PendingIntent | Action to pause recording. |
| `intent_resume` | PendingIntent | Action to resume recording. |
| `intent_stop` | PendingIntent | Action to stop and save the recording. |

**Clear**
Broadcast to `fr.julespvx.dynamicisland.RECORDER_CLEAR` to dismiss the recorder overlay.

### Code Example

```kotlin
// Example: Recording started 5 seconds ago
// Note: This calculates the start time in Unix millis
val startTime = System.currentTimeMillis() - 5000L 

val intent = Intent("fr.julespvx.dynamicisland.RECORDER_UPDATE").apply {
    putExtra("is_paused", false)
    putExtra("base_time", startTime)
    
    // Control Intents
    putExtra("intent_pause", pausePendingIntent)
    putExtra("intent_stop", stopPendingIntent)
}

context.sendBroadcast(intent)
```