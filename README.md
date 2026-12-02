# Basketball Live Scoreboard

A one-file website for a basketball tournament:

- **Main page:** live scores and game clock, pools with "matches left", top scorers, teams and players.
- **Admin page:** password login to add games, score each player, run the clock, edit teams and set pools.

It isn't connected to any database. Follow the steps below once to connect it to your own free Firebase database. It takes about 10 minutes.

---

## 1. Create a Firebase project
1. Go to https://console.firebase.google.com and click **Create a project**. Any name works.
2. Go to **Databases & Storage → Realtime Database → Create Database**. Pick a location near you, choose **Start in locked mode**, and click **Enable**.
   (Use *Realtime Database*, not *Firestore*.)

## 2. Set the database rules
In Realtime Database, open the **Rules** tab, replace everything with this, and click **Publish**:

```json
{
  "rules": {
    "scoreboard": {
      ".read": true,
      ".write": "auth != null && auth.token.email == 'admin@scoreboard.app'"
    }
  }
}
```

## 3. Create the admin login
1. Go to **Security → Authentication → Get started**. Open **Email/Password**, switch on the first toggle, and click **Save**.
2. Open the **Users** tab and click **Add user**:
   - Email: `admin@scoreboard.app`
   - Password: **your password + `!bb`** (for example `12345!bb`)

On the website you type only your password, `12345` in this example. The page adds `!bb` itself because Firebase needs at least 6 characters.

## 4. Connect the page
1. Go to **⚙️ Project settings → General → Your apps** and click the **</>** (Web) icon. Register the app and leave Hosting unticked.
2. Copy the values from the `firebaseConfig` block it shows.
3. Open `index.html` in any text editor. Find `FIREBASE_CONFIG` and replace each `PASTE_HERE` with your value: `apiKey`, `authDomain`, `databaseURL`, `projectId` and `appId`.
   If `databaseURL` is missing from Firebase's block, copy the link shown at the top of Realtime Database → **Data**.

## 5. Put it online
1. Go to https://app.netlify.com/drop.
2. Drag in the folder that contains `index.html`.
3. You get a public link to share. The admin page is the same link with `#admin` on the end, or tap **🔒 Admin login**.

---

## Using it
- **Teams:** the page comes with a sample roster. On first admin login it's saved to your database. Change teams, players, colours and pools in **Admin → Teams**. Search the file for `DEFAULT_POOLS` to change which teams start in which pool.
- **Games:** add a game or tap **+ Add** next to an unscheduled pool match. Press **Start game**, score with the player buttons, and press **Final** when it ends.
- **Settings:** change the tournament name and show an announcement banner.

## If something goes wrong
- **"Almost there" screen:** the Firebase settings in `index.html` haven't been filled in yet.
- **"Blocked by database rules":** the rules from step 2 weren't published.
- **"Wrong password":** the user in step 3 is missing, or its password doesn't end in `!bb`.
- **"Not allowed":** the email in the rules doesn't match `admin@scoreboard.app`.
