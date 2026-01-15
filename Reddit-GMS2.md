This guide shows you how to set up the Reddit target export, which is available from GameMaker 2024.14.3 onwards (starting with beta 2024.1400.3).

## Requirements

1. A GameMaker version with the Reddit platform (2024.14.3 or 2024.1400.3 betas and above)
2. Node.js 22+ ([install here](https://nodejs.org/en))
3. Reddit Developer account ([sign up here](https://developers.reddit.com/))

## Creating A Devvit Project

Follow the [Devvit documentation](https://developers.reddit.com/docs/quickstart) to set up your Devvit project. When creating a project, select 'Game Engines' and choose the ‘GameMaker’ template.

<img width="579" height="457" alt="reddit_setup" src="https://github.com/user-attachments/assets/2b70db87-53bc-41c2-9c1a-16a1fcc45fbd" />

This is the process I followed for creating a Devvit project:

1. In your terminal, run `npx devvit init`
2. This will prompt you to press Enter to open Devvit in your browser
3. Choose the ‘GameMaker’ template and give your project a name; accept the account request for Devvit
4. Close the tab and go back to the terminal
5. It will eventually notify you that your project directory has been created locally; take note of this directory

> NOTE: Take note of the directory where the terminal is operating; the newly created project folder will be in that directory.

It should look something like this by the end:

<img width="574" height="167" alt="terminal" src="https://github.com/user-attachments/assets/cba29f90-ae44-4512-9a55-9367f063dde5" />

## Setting Up GameMaker

<img width="302" height="218" alt="game_options" src="https://github.com/user-attachments/assets/6e4bdee6-a38b-4966-b75e-e03c1977cec5" />

1. Open your GameMaker project
2. Go to your Game Options and open the Reddit section

<img width="801" height="262" alt="reddit_options" src="https://github.com/user-attachments/assets/948cebe6-f90e-4b6e-8c60-90507fc0fd3c" />

1. Enter any desired name in ‘Game Name’
2. Set the ‘Devvit Project Id’ to the name of your app on Devvit
3. Set the ‘Devvit Project Path’ to the local project directory created in the previous section
4. Click 'Apply' or 'OK' to save your changes.

## Running The Game

### Devvit

In the terminal where you ran the `npx devvit init` command, `cd <NAME>` into the project directory:

    cd test-app-3-grt

Then run it:

    npm run dev

You should eventually see:

> We'll create a default playtest subreddit for your app! (or a similar message)

This will then give you a link that you can keep open in your browser to test your game and refresh to receive updates from GameMaker.

<img width="714" height="169" alt="image" src="https://github.com/user-attachments/assets/734211fe-64f3-41eb-a98c-778f533a1326" />

> NOTE: If this fails with an error, go to Reddit and accept the admin request for the new subreddit created for your game, then run `npm run dev` again.

Opening this link will allow you to test the sample GameMaker project that Devvit provides:

<img width="707" height="687" alt="test_project" src="https://github.com/user-attachments/assets/5f900a57-b368-48ba-b6e5-2fb547a197b0" />

You can use this test tool to test your game in the different aspect ratios supported by Reddit. To add support for multiple aspect ratios in your game, [read this tutorial](https://gamemaker.io/en/tutorials/resolution-scaling-mobile).

This `npm run dev` command should keep running as long as you are in development. When you want to finish a development session, use CTRL+C to stop the Devvit project.

### GameMaker

In the Target Manager, set the export to Reddit:

<img width="886" height="173" alt="target" src="https://github.com/user-attachments/assets/b4d66ea9-323b-4c2e-a8b9-35843e4169b4" />

Click on the Run button or press F5 to start compilation:

<img width="178" height="66" alt="run" src="https://github.com/user-attachments/assets/089ea225-bacb-4119-b186-ea512a38ba38" />

This will compile your game and place the files in the Devvit project directory. Devvit will pick up the change and upload it to the link it gave before. You can now reload the page and play the game in your browser.

> NOTE: If the Devvit program does not pick up your changes, use CTRL+C to stop it and run `npm run dev` again.

## Development Tips

* **Keep `npm run dev` running**: Don't stop the development server between builds. It's designed to run continuously.
* **Build time**: The first build may take longer; subsequent builds are typically faster.
* **File watching**: Devvit monitors the project directory, so any file changes trigger an upload.
* **Browser cache**: If changes don't appear, try a hard refresh (Ctrl+Shift+R or Cmd+Shift+R).

## Publishing The Game

See [Devvit documentation](https://developers.reddit.com/docs/guides/launch/launch-guide) on publishing a game.

Run `npm run deploy` in your terminal (which should be running inside the Devvit project directory).

This command uploads your game however it doesn’t make it public. When you are ready to publish for review, run:

    npm run launch

This will submit your uploaded game for Reddit’s review process.

## Devvit Project Structure

    your-project/
    ├── src/
    │   ├── client/           # Frontend (GameMaker integration)
    │   │   ├── index.html    # Game canvas and loading UI
    │   │   ├── main.ts       # GameMaker runtime integration
    │   │   ├── style.css     # Game styling
    │   │   └── public/       # Static assets + GameMaker files
    │   ├── server/           # Backend (Devvit APIs)
    │   └── shared/           # Shared types
    ├── setup-gamemaker-devvit.bat  # Windows automation script
    └── setup-gamemaker-devvit.sh   # Linux/macOS automation script

## Adding Game Features
### Communicate between GameMaker and Reddit
GameMaker games communicate with Reddit through HTTP requests. The default template includes working examples of this data exchange:

* GameMaker client code: [reddit_demo_server_api.gml](https://github.com/YoYoGames/GM-RedditDemo/blob/main/source/Reddit_gml/scripts/reddit_demo_server_api/reddit_demo_server_api.gml) — Shows how to send requests from GameMaker to retrieve user data, save scores, and interact with Reddit features.
* Devvit server code: [src/server/index.ts](https://github.com/reddit/devvit-template-gamemaker/blob/main/src/server/index.ts) — Handles incoming requests from GameMaker, accesses Reddit APIs, and stores data in Redis.

### Server code example
Add game-specific endpoints in src/server/index.ts:

```typescript
// Example: Save player score
router.post("/api/save-score", async (req, res) => {
  const { score } = req.body;
  // Save to Redis, database, etc.
  res.json({ success: true });
});
```
### Type Definitions
Add API types in src/shared/types/api.ts:
```typescript
export type SaveScoreRequest = {
  score: number;
  level: number;
};
```

## Troubleshooting
### `npm run dev` doesn't detect changes
Solution:

* Verify the Devvit Project Path in GameMaker is correct
* Ensure files are being copied to the correct directory (`src/client/public/`)
* Check terminal for any error messages
* Try stopping `npm run dev` (Ctrl+C) and starting it again
### GameMaker build fails
Solution:

* Verify you have the Reddit target selected
* Check that the Reddit target is properly configured
* Ensure the Devvit Project Path exists and is writable
### Game doesn't appear on Reddit
Solution:

* Confirm `npm run dev` completed the upload successfully
* Check the terminal for any error messages
* Try a hard refresh in your browser (Ctrl+Shift+R or Cmd+Shift+R)
* Verify you're logged in to the correct Reddit account and accepted the admin invite for the game's subreddit
### Files are in the wrong location
Solution:

* GameMaker should copy files to `src/client/public/` in your Devvit project
* Verify the Devvit Project Path setting in GameMaker Game Options
* Check folder permissions
### Node.js version issues
Solution:

* Devvit requires Node.js 22+
* Run `node --version` to check your version
* Update Node.js if necessary: [Download latest version](https://nodejs.org/)