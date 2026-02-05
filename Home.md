# Dynamic Island for Android

**Introduction**

Dynamic Island for Android is a multitasking interface designed to surface ongoing background activities and notifications in a non-intrusive overlay. The application monitors system events to provide real-time status updates and interactive controls for media, timers, battery status, and notifications. It leverages the Android Accessibility Service to read system state and Shizuku for advanced system modifications.

**Core Features**

The Music Player plugin acts as a media controller that syncs with the active media session. It displays album art, track information, and a progress bar. The interface supports play, pause, and skip actions directly from the overlay. It automatically detects playback state changes and includes an inactivity timeout to dismiss the overlay when music has been paused for a set duration.

The Notification system intercepts incoming notifications to display them in a compact or expanded view. It supports direct text replies for messaging applications and maps up to three standard notification actions such as archive or mark as read. Users can configure filters to ignore specific packages, force display based on keywords, or filter by notification priority. The system also includes an auto-dismiss timer to keep the screen uncluttered.

The Timer plugin synchronizes with system clock applications like Google Clock and Samsung Clock. It visualizes the countdown of running timers and provides buttons to pause or stop the timer. The plugin utilizes text parsing and chronometer extras to ensure the displayed time remains accurate even if the clock app is in the background.

Battery management is handled by the Charging plugin. It provides visual feedback when the device is plugged in or when the battery level drops below a configured threshold. The plugin includes a frequency throttle that prevents repeated low-battery alerts unless the battery level drops by an additional 5 percent. Users with Shizuku access can enable a direct action to toggle the system Power Saver mode from the low-battery prompt.

The Voice Recorder plugin detects active recording sessions from supported apps like Google Recorder. It displays the elapsed recording time and offers controls to pause, resume, or stop the recording. The interface distinguishes between recording and paused states to provide relevant context.

**External API Integration**

The application exposes a broadcast API that allows external third-party applications to trigger the Dynamic Island overlay. Developers can send standard Android Intents to specific actions to display custom content.

The Notification API allows apps to post custom alerts using `ACTION_POST_NOTIFICATION` with extras for title, message, and pending intents for clicks and replies.

The Music API enables external audio apps to push playback state using `ACTION_UPDATE_MUSIC`.

The Timer API supports `ACTION_UPDATE_TIMER` to sync external countdowns and control intents.

The Voice Recorder API uses `ACTION_UPDATE_RECORDER` to visualize recording status and duration from external sources.

**Permissions and Requirements**

This application requires the Accessibility Service permission to function. This permission is necessary to detect notification posts, read toast messages for timer parsing, and overlay content on the screen. The Charging plugin optionally utilizes Shizuku to execute shell commands for toggling battery saver mode without root access.