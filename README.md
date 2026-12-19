# 💼 JobKhuji — Interactive Job Portal Web App

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**JobKhuji** is a modern, responsive, single-page job portal web application built with **HTML5, Tailwind CSS, and Vanilla JavaScript**. It enables job seekers to search, filter, bookmark, and apply for jobs seamlessly, while allowing employers to publish new job openings directly to the live feed.

---

## ✨ Key Features

- **🔍 Real-Time Search & Multi-Filtering**
  - Instant search by job title, company name, or skill tags.
  - Location-based filtering (city, country, or `Remote`).
  - Dropdown filters for **Category** (Software Engineering, Design, Marketing, Data Science, Finance) and **Job Type** (Full-time, Part-time, Remote, Contract).
- **🔖 Bookmark & Application Tracking (`localStorage`)**
  - Save jobs to a dedicated **Saved Jobs** tab and track submitted roles in the **Applied** tab.
  - All saved and applied states persist across browser refreshes using `localStorage`.
- **📄 Interactive Job Details & Application Modal**
  - View full role descriptions, salary ranges, requirements, and perks.
  - Built-in application form with resume file selector (`.pdf`, `.doc`, `.docx`) and instant submission confirmation.
- **➕ Post a New Job (Live Feed Update)**
  - Employers can add new openings via the **Post a Job** modal, complete with auto-generated company initials and tags.
  - New listings appear immediately at the top of the job board.
- **🏢 Top Companies Directory**
  - Dedicated **Companies** view listing active employers and their open role counts, with one-click filtering to view a company's jobs.
- **🔔 Custom Toast Notifications**
  - Clean, non-blocking pop-up notifications for saving, removing, applying, and posting jobs.
- **📱 Fully Responsive UI**
  - Mobile-friendly layout with sticky navigation, adaptive grid cards, and accessible keyboard support (`Esc` to close modals).

---

## 🛠️ Tech Stack

- **Structure:** HTML5
- **Styling:** Tailwind CSS (via CDN) & Google Fonts (`Inter`)
- **Icons:** Font Awesome 6.5.1
- **Logic & State:** Vanilla JavaScript (ES6+) & Browser `localStorage`

---

## 📂 Project Structure
<img width="1359" height="710" alt="image" src="https://github.com/user-attachments/assets/0f44dff9-9130-4352-81da-1c44f0610ae1" />


<img width="1353" height="717" alt="image" src="https://github.com/user-attachments/assets/dee50062-343d-41b3-bad8-1da3ecfb50f8" />


```text
JobKhuji/
├── index.html      # Complete single-page application (HTML, Tailwind config & JS)
└── README.md       # Project documentation
