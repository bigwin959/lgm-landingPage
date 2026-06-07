# LGM Landing Page

A simple, fast, and fully customizable landing page for sharing links and images, designed to be deployed easily to Netlify.

## Features
- **Modern Landing Page**: Clean responsive grid design for showing links with images.
- **Admin Panel**: Manage site titles, subtitles, and add/remove links with a built-in UI (`admin.html`).
- **Netlify-Ready**: Fully static site requiring zero backend services or databases.

## How it Works (File-Based Configuration)
To make this static site shareable and free of databases, the site's content is controlled by a central [data.json](file:///c:/Users/jaxon/OneDrive/Documents/LGM-fb-landingPage/data.json) file.

1. **Visitors view the site**: When someone visits the site, [index.html](file:///c:/Users/jaxon/OneDrive/Documents/LGM-fb-landingPage/index.html) fetches [data.json](file:///c:/Users/jaxon/OneDrive/Documents/LGM-fb-landingPage/data.json) and displays the links.
2. **You edit the site**:
   - Open [admin.html](file:///c:/Users/jaxon/OneDrive/Documents/LGM-fb-landingPage/admin.html) (locally or on the live site).
   - Enter your password (default is `admin`).
   - Add/remove links, or change the header titles.
   - Go to the **Settings** tab and click **"Download data.json"**.
3. **Publish your changes**:
   - Replace the [data.json](file:///c:/Users/jaxon/OneDrive/Documents/LGM-fb-landingPage/data.json) file in your local repository with the downloaded one.
   - Commit and push to GitHub.
   - Netlify will automatically detect the push and deploy the updated links in seconds!

## Local Development
Since the site uses `fetch()` to load the data file, browsers may restrict loading it directly via the `file://` protocol due to CORS policy.
To test locally, run a local web server in this directory:

Using Python:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Deployment to Netlify
1. Log in to [Netlify](https://www.netlify.com/).
2. Click **"Add new site"** -> **"Import an existing project"**.
3. Select **GitHub** and choose the `lgm-landingPage` repository.
4. Leave the build settings empty (since it's a pure static HTML/JS project, no build command is needed).
5. Click **Deploy**.
