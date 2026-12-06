# Baraa Abu Al-Haija — Portfolio

QA Engineer from Amman, Jordan. This is my personal portfolio website — built from my Figma design — to show my work, skills and experience to companies and recruiters.

**Live site:** https://profound-panda-2000055.netlify.app/

**Contact:** baraahmad017@gmail.com · +962 7 8631 3545  
**LinkedIn:** https://www.linkedin.com/in/baraa-abu-al-haija’a-873b111b5/  
**Figma design:** https://www.figma.com/design/nL9Ug3A4rhIlyK7CitzSlO/Untitled?node-id=2-12&t=xOiQZfir3gJWYzUc-1

## What is in this repo

| Folder | What it is |
|---|---|
| `website/` | Static website — HTML / CSS / JS, no server needed. **Use this for GitHub Pages / Netlify.** |
| `aspnet/` | ASP.NET Core MVC (.NET 8) + SQL Server project, Visual Studio-ready. |
| `README.md` | This file. |

The design is beige `#F4EEE3`, professional blue `#1B4A7A`, and orange `#FF6B1A` for the main call to action, exactly as in Figma.

### Projects shown (7)

- Face Detection Attendance System using ML — graduation project, featured
- To-Do List
- Tranquility Clinic
- Project Management System
- WordPress Portfolio
- WooCommerce Grocery Store
- ERP QA work (Nudra / Phenix ERP, GOClinic, Vision POS)

All screenshots are real screenshots from my own work — no AI placeholder images. The full list and source of each image is in `website/images/README-images.md`.

## Screenshots

### To-Do List

![To-Do List](website/images/todo-list.png)
![To-Do List — completed tasks](website/images/todo-completed.png)
![To-Do List — incomplete tasks](website/images/todo-incomplete.png)

### Tranquility Clinic

![Tranquility Clinic — home](website/images/clinic-home.png)
![Tranquility Clinic — doctors](website/images/clinic-doctors.png)
![Tranquility Clinic — sections](website/images/clinic-sections.png)

### Project Management System

![Project Management System — home](website/images/pms-home.png)
![Project Management System — about](website/images/pms-about.png)
![Project Management System — login](website/images/pms-login.png)
![Project Management System — tasks](website/images/pms-tasks.png)

### WordPress Portfolio

![WordPress Portfolio](website/images/wordpress-portfolio.png)

### WooCommerce Grocery Store

![Grocery Store — shop](website/images/grocery-shop.png)
![Grocery Store — store](website/images/grocery-store.png)
![Grocery Store — cheesecake product](website/images/grocery-cheesecake.png)

### Admin / CMS

The static site is data-driven: all content lives in `website/js/site-data.js` and is rendered from it.

- Open **Admin** from the footer of the live site, sign in with the admin code, and edit Home copy, Experience, Projects, Images and Messages (5 tabs).
- Edits save in your browser only. To make them permanent for all visitors: **Admin → Download site-data.js**, replace `website/js/site-data.js` with the downloaded file, and re-deploy.
- Set your own admin code in `website/js/config.js` before publishing. Do **not** commit a real code to a public repo — the code in the static site is visible in page source, so it is only a light lock.

## Run the static site locally

Open `website/index.html` directly in a browser, or serve it:

```bash
cd website
python3 -m http.server 8000
# then open http://localhost:8000
```

Or with Node:

```bash
npx serve website
```

The contact form in the static version saves messages in the visitor's browser and they appear in **Admin → Messages** on the same device. To also receive messages by email, add a free Formspree endpoint in `website/js/config.js` (`formspreeEndpoint`).

## Deploy

### GitHub Pages (free)

GitHub Pages serves from the repo root, so upload the **contents of `website/`** to the repo root (not the `website/` folder itself):

1. Create a new repo on GitHub, e.g. `baraa-portfolio`
2. Upload `index.html`, `admin.html`, `contact.html`, `case-study.html`, `css/`, `js/` and `images/` to the root of the repo
3. Go to **Settings → Pages**, choose branch `main` and folder `/ (root)`
4. Your site will be at `https://<username>.github.io/baraa-portfolio/`

If you want to keep the full repo (website + ASP.NET) on GitHub, use Netlify or Vercel instead — see below — and keep this README at the repo root.

### Netlify Drop (easiest, free)

1. Go to https://app.netlify.com/drop
2. Drag the whole `website/` folder onto the page
3. You get a live link in seconds. You can rename it in the site settings.

### Vercel (free)

1. Go to https://vercel.com/new
2. **Add New → Project**, import this GitHub repo, and set the root directory to `website/`
3. Leave the defaults and click Deploy.

## Run the ASP.NET version

Requirements: Visual Studio 2022 (with ASP.NET workload), SQL Server / SQL Server Express / LocalDB, .NET 8 SDK.

1. Open `aspnet/BaraaPortfolio.sln` in Visual Studio.
2. In SQL Server Management Studio (SSMS), run `aspnet/SQL/01_CreateDatabase.sql` — this creates the `BaraaPortfolioDb` database and seeds it with my CV data, 7 projects, 14 images and 15 skills.
   ```bash
   sqlcmd -S (localdb)\mssqllocaldb -i aspnet\SQL\01_CreateDatabase.sql
   ```
3. Check `ConnectionStrings:DefaultConnection` in `aspnet/src/BaraaPortfolio/appsettings.json`. Default:
   ```
   Server=(localdb)\mssqllocaldb;Database=BaraaPortfolioDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True
   ```
4. Press **F5** (or `dotnet run` from the project folder).
5. In this version the contact form saves messages to the `ContactMessages` table in SQL Server and they appear in **Admin → Messages**. Set the admin code in `appsettings.json` (`Admin:Code`).

## Tech

- Static site: HTML, CSS, JavaScript — data-driven from `js/site-data.js`
- Backend version: ASP.NET Core MVC (.NET 8), SQL Server
- QA focus: Manual / API testing, SQL, Selenium WebDriver, Postman, Jira
- Languages: Python, JavaScript, C#, PHP, HTML / CSS

## About me

QA Engineer at Nudra Technology / Phenix Soft ERP since Feb 2024, testing ERP, healthcare, web, POS and e-commerce systems. Bachelor of Computer Engineering, Yarmouk University, 2018–2023.
