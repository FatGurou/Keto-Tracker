# Keto Tracker

A phone-friendly keto tracker that runs in the browser and installs on your home screen. It tracks:

- **Calories:** a daily target, or a weekly budget, calculated from your weight, height, age and sex (Mifflin-St Jeor formula, sedentary activity level, with a deficit you choose)
- **Food:** a search of Open Food Facts, barcode scanning, quick keto foods and your own custom foods. Each food shows kcal, protein, fat and net carbs, with feedback against your targets.
- **Health score (0–100):** carbs, calories, protein, water, walk, movement breaks, electrolytes and an energy/sleep check-in
- **Weekly weigh-ins and BMI,** with a cartoon character that changes with your BMI, plus waist measurements and a progress chart
- **Water,** with a goal of about 35 ml per kg and reminders
- **3 daily freddo espressos, morning walks (with a streak), movement breaks, electrolytes, energy and sleep, and notes**
- **A weekly summary, a keto cheat sheet, and backup export/import**

All data stays in your phone's browser. Nothing is sent anywhere except food searches to Open Food Facts.

## 1. Put it on GitHub Pages

1. Create a new **public** repository on GitHub, for example `keto-tracker`.
2. Upload every file from this folder, including the `.github` folder. (On the GitHub website: **Add file → Upload files**. If the `.github` folder doesn't upload, create the file `.github/workflows/water-reminders.yml` by hand with **Add file → Create new file** and paste its contents in.)
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your app is at `https://YOUR-USERNAME.github.io/keto-tracker/`.

## 2. Install it on your Android phone

1. Open the link in **Chrome**.
2. Tap **⋮ → Install app** (or **Add to Home screen**).
3. Open it from the home screen. It runs full screen and works offline.

## 3. Water notifications

There are two kinds of reminders.

**In-app reminders** (More → Water reminders → Turn on). These work while the app is open or was used recently. Android may hold them back once the app has been closed for a while.

**Reminders that always arrive: ntfy (free).** These are sent by GitHub on a schedule.

1. Install the **ntfy** app from the Play Store.
2. In ntfy, tap **+** and subscribe to a topic with a long, hard-to-guess name, for example `keto-water-7f3k9q2x`. Topics on ntfy.sh are public, so anyone who knows the name could see the messages.
3. In your GitHub repo: **Settings → Secrets and variables → Actions → New repository secret**. Name: `NTFY_TOPIC`, value: your topic name.
4. Optional: in the same place, open the **Variables** tab and add `APP_URL` with your app link, so tapping the notification opens the tracker.
5. Test it: **Actions → Water reminders → Run workflow**. A notification should arrive within seconds.

By default reminders go out every 2 hours from about 09:00 to 21:00 Cyprus time. To change this, edit the `cron` line in `.github/workflows/water-reminders.yml`. GitHub can delay scheduled runs by a few minutes. It also pauses schedules after 60 days without any commits to the repo; if that happens, re-enable it in the Actions tab.

## Back up your data

Your data lives only in this browser on this phone. Clearing Chrome's site data, or uninstalling Chrome, erases it. Go to **More → Export backup** every week or so, and use **Import backup** to restore it.

## Notes

- Calorie and nutrition values are estimates. Online food data comes from [Open Food Facts](https://world.openfoodfacts.org) and is entered by the community, so check the label if a value looks wrong.
- BMI doesn't account for muscle, so the waist measurement is there as a second check.
- This app isn't medical advice. If you take medication for blood sugar or blood pressure, check with your doctor before starting keto.
