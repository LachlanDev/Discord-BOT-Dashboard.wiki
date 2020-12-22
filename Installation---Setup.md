# Installation Process
The installation process is fairly simple, this Wiki page will explain how to install and setup Discord BOT Dashboard.

## 🔒 Requirements
* [Node.JS](https://nodejs.org/en/) (v12.3.1 or later)

## 🚀 Installation / Setup
#### ⌚ Installing Requirements
Download the latest version from [Releases](https://github.com/papasnags/Discord-BOT-Dashboard/releases), open up the root directory and run the following command.
```bash
npm install
```

#### 🖥️ Setting up BOT
Open up the config.json file found in the **cfg** folder and input the required fields.
```json
{"token":"token_here","prefix":"prefix_here"}
```
Make sure to enable both "Privileged Gateway Intents" on the [**Discord Developer Dashboard**](https://discord.com/developers). This is to fix errors  with "Kick / Ban" Commands!

#### 📡 Starting the application 
Open up the root directory and run the following command.
```bash
node index.js
```
You should now be able to access the dashboard at **http://localhost:3000**. Goto the Plugins tab and enable what commands you want!
</br>
Got an issue or need help setting up join the [**Discord Server**](https://discord.com/invite/w7B5nKB)