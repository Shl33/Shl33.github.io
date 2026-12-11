---
title: "AFTERWORD"
category: "Transcription software"
status: "development"
summary: "Afterword transcribes conversations live using audio from your microphone or computer."
logo: "/projects/afterword/logo.svg"
download: "/downloads/afterword/Afterword-Web-Setup-x64.exe"
featured: true
featuredOrder: 4
---

<details id="install-afterword">
<summary><h3>Install Afterword</h3></summary>

1. **Run the Windows installer.** Open `Afterword-Web-Setup-x64.exe` from your downloads. It installs a launcher for your Windows account and adds Afterword to the Start menu. Select the desktop shortcut option if you want one.
2. **Open Afterword and approve the first download.** The small installer includes the launcher. On first launch, it downloads and verifies the app and its core transcription software (about 226 MB). Keep your internet connection on for this step and the model download.
3. **Choose a transcription model.** Follow the setup wizard, select **Download selected model**, and wait for it to finish. The model is what turns speech into text on your computer. Select **Finish** to open the studio. You can change your devices, model, language and output folder later in **Settings**.

CPU transcription works without a graphics-card download. If you choose GPU acceleration, Afterword needs a compatible NVIDIA graphics card and driver and will offer the extra download. Speaker identification also has its own optional setup.

</details>

<details id="record-a-live-conversation">
<summary><h3>Record a live conversation</h3></summary>

1. Open **Record Live** and choose your source. **Microphone** captures your voice or people in the room. **System audio** captures sound playing through your selected playback device. For a call where you want both your voice and the other participants, choose **Both**.
2. Select **Record transcript** and start speaking or playing audio. Text appears in the main window. Select **Pop out transcript** if you want a separate transcript window beside your call.
3. Select **Stop recording** when you finish. Wait for the save confirmation, then select **Open folder** to find the transcript.

For audio only, choose **Simple recording**. Stop when you finish to save a WAV file. You can transcribe it later, using the same steps as for any other audio file.

</details>

<details id="transcribe-an-existing-file">
<summary><h3>Transcribe an existing file</h3></summary>

1. Open **Transcribe a file** and select **Choose file…**. Pick an audio or video file, such as an MP3, WAV or MP4.
2. If you want speaker labels, turn on **Identify speakers**. Leave **Speaker count** on **Auto**, or choose the number of speakers if you know it.
3. Select **Transcribe**. When processing finishes, select **Open folder**. Use the **.txt** file to read or edit the words and the **.srt** file to add timed subtitles to a video.

To set up speaker labels for the first time, follow the speaker setup in **Settings** to accept the model terms, create a Hugging Face read token and download the speaker model. Afterword keeps the audio used for labelling and creates an extra transcript with speaker labels. Use **Rename speakers in a transcript** in Settings to give those labels names.

</details>

<details id="use-the-system-tray">
<summary><h3>Use the system tray</h3></summary>

You can minimise the studio during a call and control Afterword from its icon beside the Windows clock. If the icon is hidden, open the tray’s hidden-icons menu. **Closing the main window exits Afterword**, so use the minimise button to keep it available.

- **Start a session.** Right-click the icon, open **Start Recording**, then choose **System Audio**, **Microphone** or **Both**. During a recording, the menu offers **Stop Recording** so you can finish and save the session from the tray.
- **Follow the words.** Choose **Live Transcript** to show or hide the separate transcript window. Choose **Open Afterword** to bring the main studio back.
- **Find your files or change a device.** Choose **Open Transcripts Folder** to open your configured output folder, or **Settings** to change your recording preferences.
- **Exit the app.** After your recording has saved, choose **Quit**.

</details>

<details id="hints-and-tips">
<summary><h3>Hints and tips</h3></summary>

- **Make a short test recording before a call.** Speak into your microphone and play a few seconds of computer audio. Check that both appear in the transcript. If one side is missing, check the source in **Record Live** and the microphone and playback devices in **Settings**.
- **Give the transcript room to scroll.** Use **Auto-scroll** in the pop-out window to follow new lines. **Clear** clears that display and keeps your saved files.
- **Review names and speaker changes.** Check unusual spellings and any passages where people talked over one another before sharing a transcript. If speaker labelling failed, use **Label a saved recording** in Settings and select the saved session’s `session.json` to try again.
- **Hover over an unfamiliar control.** Afterword shows short tips for recording, model selection and transcript controls.

</details>
