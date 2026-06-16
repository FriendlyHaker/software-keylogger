# software-keylogger
the simple keylogger software !!!

## 📋 System Prerequisites

Before running the application, your Linux distribution requires a system-level windowing package that standard Python package managers cannot bundle.

Open your terminal and install the **Tkinter** system library:

```bash
sudo apt update && sudo apt install python3-tk python3-venv -y
```

---

## 🛠️ Installation & Environment Setup

It is highly recommended to isolate your application dependencies inside a Python virtual environment to avoid disrupting core system files.

1. **Create a virtual environment:**
   ```bash
   python3 -m venv myenv
   ```

2. **Activate the environment:**
   ```bash
   source myenv/bin/activate
   ```

3. **Install the required packages:**
   ```bash
   pip install customtkinter pynput
   ```

---

## 🚀 How to Run the Application

The interface uses an auto-connect sequence upon launch. Ensure your receiver infrastructure is up and running first so the handshake succeeds.

### Step 1: Start your Netcat Receiver
Open an independent terminal window and spin up your server backend listening on your designated port (default: `4444`):
```bash
nc -lvnp 4444
```

### Step 2: Launch the GUI Application
Return to your environment terminal window and run the dashboard script:
```bash
python3 google_style_app.py
```

---

## ⚙️ Application Logic & Features

- **Asynchronous Execution**: Network communication runs on a dedicated background thread to prevent the UI from freezing.
- **Auto-Connect Pipeline**: The dashboard pulls the configured IP and port instantly on startup and initiates the handshake.
- **Fail-safe Fallback**: If the server is offline, the interface displays an operational warning, resets the status flags, and changes the "Next" button layout back to manual connection mode.
- **Clean Disconnects**: Safe closing intercepts (`WM_DELETE_WINDOW`) ensure that all active socket loops and device capture pipes close properly when you exit.
