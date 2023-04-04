## On your own device

### System requirements
Dispenser requires:
- an Internet connection at all times
- 40 MB of free disk space
- Node.JS 16.9 and NPM 7 or newer

Dispenser theoretically could run on your toaster. We however don't support that. We only provide support for Windows and Linux deployments.

To install Dispenser, you must first clone the repository:
```bash
git clone https://github.com/NebulaServices/Dispenser.git
cd Dispenser
```
Then install dependencies:
`npm i` (this may take some time)

Then copy `.env.example` to `.env`:
```bash
# Windows
copy .env.example .env

# Linux
cp .env.example .env
```
Then edit `.env` with your favourite text editor and fill out the keys.
An example of a complete `.env` is below.
![A complete .env file](https://raw.githubusercontent.com/joebobbio/assets/main/WindowsTerminal_JWwKdR154I.png?token=GHSAT0AAAAAACAEU2JQWQHQH4RPIBZKMJXGZBLPXMA)

Finally, start the bot with `npm start`. Happy Dispensing!

(Tip: You can use a process manager like PM2 or systemd to run the bot in the background)

## On a free cloud service like Repl.it
Unfortunately, we do not have official support for these services yet. Contributions are welcome!