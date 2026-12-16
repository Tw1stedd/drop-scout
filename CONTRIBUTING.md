# Contributing to Drop Scout

Thanks for your interest in improving Drop Scout. Bug reports, fixes, and
documentation improvements are welcome.

## Reporting issues

- Search the [existing issues](https://github.com/Tw1stedd/drop-scout/issues) first to see if the problem is already reported.
- Open a new issue and include:
  - your operating system and Python version (`python --version`)
  - the steps to reproduce the problem
  - what you expected and what actually happened
  - relevant log lines from the Feed view (remove any tokens, passwords, or personal details first)

## Running locally

1. Install [Python 3](https://www.python.org/downloads/).
2. Clone your fork and install the dependency:

   ```bash
   git clone https://github.com/<your-username>/drop-scout.git
   cd drop-scout
   pip install discord.py-self
   ```

3. Start the server:
   - Windows: double-click `START.bat`
   - macOS / Linux: `bash start.sh`

4. Open <http://localhost:7890> in your browser.

For the desktop app and build tooling, install `pip install -r requirements_desktop.txt`.

## Opening a pull request

1. Fork the repository and create a branch from `master` (for example `fix-dashboard-layout`).
2. Make your change and test it locally.
3. Keep each pull request focused on one change, and describe what changed and why.
4. Do not commit personal data, tokens, or generated config files such as `monitor_config.json`.
5. Open the pull request against `master`.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
