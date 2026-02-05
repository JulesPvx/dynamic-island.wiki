# Developer Integration Guide

**Overview**

External applications can integrate with the Dynamic Island overlay by sending standard Android Broadcast Intents. This mechanism allows third-party developers to utilize the multitasking interface without modifying the core application code. The system listens for specific actions and extracts data from the intent extras to render the UI. All broadcasts must be sent to the specific action strings defined below.

**Notification API**

Applications can trigger a notification overlay by broadcasting to `fr.julespvx.dynamicisland.NOTIFICATION_POST`. This intent requires a unique string identifier passed in the `key` extra to track updates. The visual content is defined by `title` and `message` strings. Developers may optionally include a `package_name` string and a `icon` Bitmap to customize the appearance.

Interactivity is managed through PendingIntents. The main tap action is defined by `intent_click`. To enable inline replies, the broadcasting app must provide a PendingIntent in `intent_reply` and a string identifier for the input result in `remote_input_key`. The API supports up to three additional buttons. These are configured by passing title strings to `action_1_title`, `action_2_title`, and `action_3_title`, with their corresponding PendingIntents in `action_1_intent`, `action_2_intent`, and `action_3_intent`.

To dismiss a specific notification programmatically, send a broadcast to `fr.julespvx.dynamicisland.NOTIFICATION_REMOVE` containing the original `key` string.

**Music Player API**

Media applications can push playback state to the overlay using the action `fr.julespvx.dynamicisland.MUSIC_UPDATE`. This action overrides the internal system media session detection. The intent should contain `title` and `artist` strings for metadata, and a `is_playing` boolean to indicate state. Album artwork is passed as a Bitmap in the `album_art` extra. The progress bar is controlled by `duration` and `progress` Long values representing milliseconds.

Control buttons on the island execute actions via PendingIntents provided in the extras `intent_play_pause`, `intent_next`, and `intent_previous`. To remove the music overlay and return control to the internal media session detector, broadcast to `fr.julespvx.dynamicisland.MUSIC_CLEAR`.

**Timer API**

External timer applications synchronize with the island by broadcasting to `fr.julespvx.dynamicisland.TIMER_UPDATE`. The state of the timer is defined by the `is_running` boolean. For a running timer, the app must provide the `base_time` extra as a Long representing the Unix timestamp in milliseconds when the timer will end. For a paused timer, the app must provide `remaining_ms` as a Long representing the time left on the clock.

The overlay supports interactive buttons that trigger PendingIntents supplied by the external app. These include `intent_pause`, `intent_resume`, `intent_stop`, and `intent_add_1m`. Sending `fr.julespvx.dynamicisland.TIMER_CLEAR` will immediately dismiss the timer overlay.

**Voice Recorder API**

Recording apps interface with the island using the action `fr.julespvx.dynamicisland.RECORDER_UPDATE`. The logic differentiates between recording and paused states using the `is_paused` boolean. When recording, the `base_time` extra must be provided as a Long representing the Unix start time of the recording. When paused, the `duration` extra must be provided as a Long representing the total recorded milliseconds.

The interface exposes controls to manage the recording session. The external app must provide PendingIntents for `intent_pause`, `intent_resume`, and `intent_stop` to enable these buttons. The overlay can be dismissed by broadcasting to `fr.julespvx.dynamicisland.RECORDER_CLEAR`.