# Running Jupyter Lab with Virtual Environment

## Quick Start

1. Open terminal and navigate to the project folder:
   ```bash
   cd ~/i320/week1
   ```

2. Activate the virtual environment:
   ```bash
   source venv/bin/activate
   ```

3. Start Jupyter Lab:
   ```bash
   jupyter lab
   ```

4. Your browser should open automatically. If prompted for a password/token, check the terminal output for a URL containing `?token=...`

## Starting with a Custom Token

If you want to set your own password:
```bash
source venv/bin/activate
jupyter lab --ServerApp.token='your-password-here'
```

Then use `your-password-here` as the password.

## Stopping Jupyter Lab

Press `Ctrl+C` in the terminal where Jupyter is running (press twice to skip confirmation).
