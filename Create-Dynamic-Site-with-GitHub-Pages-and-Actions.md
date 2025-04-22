## Dynamic Elements on GitHub Pages:
1. **Form Submission**: 
   - You can create a dynamic form on your website where users submit data (like name, score, etc.).
   - Upon submission, the data is written to a **JSON file** in your GitHub repository (via GitHub Actions).
   
2. **Dynamic Content Display**: 
   - On the front-end (GitHub Pages), you can dynamically display data from that **JSON file** (e.g., showing the list of submissions in real-time). This would be done using JavaScript to **fetch** and **display** the updated JSON data.

3. **GitHub Actions**: 
   - The data updates are actually handled via **GitHub Actions** (triggered when the form is submitted), which means **changes to the data** are automatically reflected on your site.

### What Makes It "Dynamic":
- **User Input**: The user can submit data via the form (on your GitHub Page), which triggers a GitHub Action to update the content (like a JSON file).
- **Live Updates**: Your website will always show the most recent data, since it's directly fetched from the GitHub repository.

### What Is Static:
- **GitHub Pages** is **static**, meaning it doesn't support server-side processing. This means:
  - **No real-time server-side database** to handle complex operations.
  - **No server-side scripting (like PHP, Python, etc.)**. The only dynamic aspect is JavaScript running on the client-side.

### Summary:
- **Yes**, you can have a **dynamic website** with **free hosting** on GitHub Pages as long as you work within its **limitations** (mostly client-side operations).
- **Dynamic** means the **content updates** (like a form submission or data retrieval from a JSON file) without the need for server-side processing.
- This setup will work as long as you're comfortable with using **GitHub Actions** to handle things like **updating files** and **GitHub Pages** for **rendering the dynamic content**.

---

## A completely **free solution** using **GitHub Pages and GitHub Actions** only:

1. **User submits a form** on GitHub Pages (static website).
2. The form sends the data to a **JSON file** stored in the repository.
3. A **GitHub Action** reads the form data and commits it directly to the **repository's JSON file**.
4. The **GitHub Page** loads the updated JSON file.

### Key points:
- This solution **doesn't require** any external backend service.
- We will use **GitHub Actions** to **update the JSON file directly in the repository**.
- It will all stay **free** if the repository is public, and there is **no need for credit card details**.

---

### **Steps to Set It Up**:

#### 1. **GitHub Pages Form Submission**
You’ll have a form on your GitHub Page (static HTML file). When the user submits the form, it will update a **JSON file** stored directly in your GitHub repository. 

Here’s a basic example of the form (HTML):

```html
<form id="data-form">
  <input type="text" id="name" placeholder="Enter name" required>
  <input type="number" id="score" placeholder="Enter score" required>
  <button type="submit">Submit</button>
</form>

<script>
  document.getElementById('data-form').addEventListener('submit', async (event) => {
    event.preventDefault();
    const name = document.getElementById('name').value;
    const score = document.getElementById('score').value;

    // Send a request to the GitHub API to update the JSON
    fetch('https://api.github.com/repos/your-username/your-repository/contents/data.json', {
      method: 'PUT',
      headers: {
        'Authorization': `token YOUR_GITHUB_TOKEN`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        message: 'Add new entry',
        content: btoa(JSON.stringify({ name, score })),
        sha: 'SHA-of-existing-file'  // Optional: This is needed only if updating an existing file
      })
    }).then(response => response.json())
      .then(data => {
        alert('Data submitted successfully!');
      })
      .catch(error => {
        alert('Failed to submit data.');
      });
  });
</script>
```

#### Notes:
- **Authorization**: The form sends a **PUT request** to the GitHub API to update the `data.json` file. You’ll need a **GitHub Personal Access Token** for this. This allows the form to push changes directly to the repository without needing a backend.
  
  You can generate a Personal Access Token in GitHub (under **Settings > Developer Settings > Personal Access Tokens**).
  
- **Content**: The `content` in the request is Base64-encoded because GitHub’s API requires this for file updates.

#### 2. **GitHub Action to Commit Changes**
Once the form is submitted and the JSON file is updated, a GitHub Action will trigger to **commit the changes to the repository**.

Example of a GitHub Action to update the file in the repository:

```yaml
name: Update JSON from Form Data

on:
  push:
    branches:
      - main  # Trigger on push to main branch

jobs:
  update-json:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v2

      - name: Set up Git
        run: |
          git config --global user.name "github-actions[bot]"
          git config --global user.email "github-actions[bot]@users.noreply.github.com"

      - name: Commit changes to data.json
        run: |
          git add data.json
          git commit -m "Update JSON data"
          git push
```

#### 3. **Display Data in GitHub Pages**
You can then use JavaScript on your GitHub Pages to **fetch** and display the `data.json` file in real-time.

Example code to display the JSON data in your HTML page:

```html
<script>
  fetch('https://raw.githubusercontent.com/your-username/your-repository/main/data.json')
    .then(response => response.json())
    .then(data => {
      const resultDiv = document.getElementById('result');
      data.forEach(item => {
        resultDiv.innerHTML += `<p>Name: ${item.name}, Score: ${item.score}</p>`;
      });
    });
</script>

<div id="result"></div>
```

This will display the JSON data stored in the `data.json` file on your GitHub Page.

---

### **How it Works**:
1. **User Submits Form**: The form sends the user’s data to the `data.json` file stored in your GitHub repository.
2. **GitHub Action**: The action commits any changes made to the JSON file directly to the repository, ensuring the file is updated.
3. **GitHub Pages**: The GitHub Page (static HTML) fetches and displays the updated JSON data.

---

### ✅ **Free and Secure**:
- **Free Tier**: This method doesn’t require any external backend (like Firebase, AWS, or Netlify), so it stays **free** and within GitHub’s free tier.
- **Security**: Ensure that your **GitHub Personal Access Token** is not exposed in public code. You can use GitHub Secrets for this.
- **Public Repository**: This is all free for **public repositories** on GitHub.

### **Important**:
- **GitHub Personal Access Token**: Keep your token **secret**. Never expose it in public code.
- **JSON File Size**: GitHub Pages and Actions are free for public repos, but ensure your JSON file stays small to avoid hitting any limits.

---

### **In Summary**:
- **User submits a form** on your GitHub Page.
- **GitHub Action** updates the JSON file in the repo.
- **GitHub Pages** reads the updated JSON and displays it.

This method **doesn’t require any third-party services** and is completely **free** if the repository is public.

---

## Example Project:

### **Project File Structure:**

```
my-github-pages-repo/
├── .github/
│   └── workflows/
│       └── update-json.yml       # GitHub Action to update the JSON file
├── assets/
│   └── style.css                 # Optional CSS for styling the page
├── data.json                     # JSON file where form data is saved (this will be updated by the GitHub Action)
├── index.html                    # Main HTML file (GitHub Page)
├── README.md                     # Repository README
└── .gitignore                    # Git ignore file (to avoid committing unnecessary files)
```

---

### **1. `index.html`** (Main HTML File)

This is the page that users will visit. It includes the form and the script to fetch and display the data stored in `data.json`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GitHub Pages Form</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <h1>Submit Data</h1>
  
  <form id="data-form">
    <input type="text" id="name" placeholder="Enter name" required>
    <input type="number" id="score" placeholder="Enter score" required>
    <button type="submit">Submit</button>
  </form>

  <div id="result">
    <h2>Submitted Data</h2>
    <!-- Display JSON data here -->
  </div>

  <script>
    // Form submission handler
    document.getElementById('data-form').addEventListener('submit', async (event) => {
      event.preventDefault();
      const name = document.getElementById('name').value;
      const score = document.getElementById('score').value;

      // Fetch to GitHub API (put your token here)
      fetch('https://api.github.com/repos/your-username/your-repository/contents/data.json', {
        method: 'PUT',
        headers: {
          'Authorization': `token YOUR_GITHUB_TOKEN`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          message: 'Add new entry',
          content: btoa(JSON.stringify({ name, score })),
          sha: 'SHA-of-existing-file'  // Optional: Required if you are updating an existing file
        })
      }).then(response => response.json())
        .then(data => {
          alert('Data submitted successfully!');
        })
        .catch(error => {
          alert('Failed to submit data.');
        });
    });

    // Fetch and display JSON data from the repository
    fetch('https://raw.githubusercontent.com/your-username/your-repository/main/data.json')
      .then(response => response.json())
      .then(data => {
        const resultDiv = document.getElementById('result');
        data.forEach(item => {
          resultDiv.innerHTML += `<p>Name: ${item.name}, Score: ${item.score}</p>`;
        });
      });
  </script>
</body>
</html>
```

- **Form**: The form allows users to input their name and score.
- **Script**: The script handles submitting the form data to the `data.json` file in the GitHub repository and displaying it.

---

### **2. `.github/workflows/update-json.yml`** (GitHub Action Workflow)

This is the GitHub Action that will update the `data.json` file whenever the form data is submitted.

```yaml
name: Update JSON from Form Data

on:
  push:
    branches:
      - main  # Trigger on push to main branch (you can use other events too)

jobs:
  update-json:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v2

      - name: Set up Git
        run: |
          git config --global user.name "github-actions[bot]"
          git config --global user.email "github-actions[bot]@users.noreply.github.com"

      - name: Commit changes to data.json
        run: |
          git add data.json
          git commit -m "Update JSON data"
          git push
```

- This workflow is triggered on a push to the `main` branch, which means whenever the form updates `data.json`, the Action commits the new content.
- The `git config` step sets up the bot user, so the commit will be made by `github-actions[bot]`.

---

### **3. `data.json`** (JSON Data File)

This is where the form data is stored. Initially, you can start with an empty array or some mock data:

```json
[
  {
    "name": "Alice",
    "score": 90
  },
  {
    "name": "Bob",
    "score": 85
  }
]
```

- This file is updated by the GitHub Action whenever new data is submitted via the form.

---

### **4. `assets/style.css`** (Optional CSS File)

Here’s a very simple CSS file to add some styling to your page. You can add this file if you want to style the page, but it’s optional.

```css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f4f4f4;
}

h1 {
  text-align: center;
  color: #333;
}

form {
  display: flex;
  flex-direction: column;
  width: 300px;
  margin: 20px auto;
}

input, button {
  padding: 10px;
  margin: 10px 0;
  border-radius: 5px;
  border: 1px solid #ccc;
}

button {
  background-color: #4CAF50;
  color: white;
  cursor: pointer;
}

button:hover {
  background-color: #45a049;
}

#result {
  margin-top: 20px;
  text-align: center;
}
```

---

### **5. `.gitignore`** (Git Ignore File)

This file tells Git to ignore certain files from being committed to the repository (e.g., temporary files or build files). Here’s a basic `.gitignore` file:

```plaintext
# Node.js dependencies
node_modules/

# Build output
dist/
build/

# OS-specific files
.DS_Store
Thumbs.db
```

---

### **6. `README.md`** (Optional)

This file is optional but recommended to describe your project. You can put instructions like how to set up and deploy your GitHub Pages site, how the form works, etc.

```markdown
# GitHub Pages Form Submission

This project demonstrates how to submit data to a GitHub repository using a form on GitHub Pages. The data is stored in a `data.json` file, and the file is updated via GitHub Actions.

## How it works:
- User submits a form with their name and score.
- The form sends a request to the GitHub API, updating the `data.json` file.
- GitHub Actions commits the changes to the repository.
- The updated data is displayed on the GitHub Pages site.

## Deployment:
1. Push the code to GitHub.
2. Enable GitHub Pages in the repository settings.
3. Visit the provided GitHub Pages URL to see the form and data.
```

---

### **How to Use This Project:**

1. **Create a GitHub Repository** for your project.
2. Clone the repository to your local machine or edit directly on GitHub.
3. Add the files as described above:
   - **`index.html`** for the form and page.
   - **`data.json`** to store the form data.
   - **`update-json.yml`** to automatically commit changes to the repository.
   - Optionally, you can add **`style.css`** for styling the page.
4. **Generate a GitHub Personal Access Token** with permissions to access and modify the repository content. Insert the token into the form's `fetch()` request.
5. **Push the files to GitHub** and enable **GitHub Pages** in the repository settings.
6. Access your form via the GitHub Pages URL.

Now, the form will submit data to `data.json`, and the GitHub Action will keep the file updated!

---
 ## Example Project 2

## 🔐 Build a GitHub Pages Authentication App (with JSON and GitHub Actions) – Step-by-Step Guide

### 🌟 Goal:
Create a very simple user authentication app using only:
- GitHub Pages (frontend, read-only)
- JSON (to store user data)
- GitHub Actions (to update user data)
- NO backend, NO database, NO credit card needed 🥳

---

## 🏗️ Project Structure
```
auth-app-github/
├── .github/
│   └── workflows/
│       └── update-users.yml
├── assets/
│   └── style.css
├── users.json            <-- Stores all user login info (in JSON)
├── index.html            <-- Login form & registration
├── dashboard.html        <-- Protected welcome page
├── README.md
└── .gitignore
```

---

## 🔨 Step-by-Step Implementation

### 1️⃣ Create the Repository
- Go to GitHub ➜ New Repository ➜ Name it `auth-app-github`
- Initialize with README ✅

---

### 2️⃣ Add `users.json`
Create a file in the root:
```json
[]
```

This will store registered users like:
```json
[
  { "username": "alice", "password": "1234" },
  { "username": "bob", "password": "abcd" }
]
```

💡 We are keeping passwords in plain text ONLY for simplicity. DO NOT do this in real apps.

---

### 3️⃣ Create `index.html`

This is your login + register form.
```html
<!DOCTYPE html>
<html>
<head>
  <title>🔐 Login Page</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <h1>🔐 Welcome to Auth App</h1>

  <form id="authForm">
    <input type="text" id="username" placeholder="Username" required>
    <input type="password" id="password" placeholder="Password" required>
    <button type="submit">🚪 Login</button>
  </form>

  <button id="registerBtn">📝 Register Instead</button>

  <script>
    const form = document.getElementById('authForm');
    const registerBtn = document.getElementById('registerBtn');
    const apiUrl = 'https://raw.githubusercontent.com/YOUR_USERNAME/auth-app-github/main/users.json';

    let isRegister = false;

    registerBtn.addEventListener('click', () => {
      isRegister = !isRegister;
      form.querySelector('button').innerText = isRegister ? '📝 Register' : '🚪 Login';
    });

    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      const username = document.getElementById('username').value;
      const password = document.getElementById('password').value;

      const res = await fetch(apiUrl);
      const users = await res.json();

      if (isRegister) {
        if (users.some(u => u.username === username)) {
          alert('❗ User exists!');
          return;
        }
        const updatedUsers = [...users, { username, password }];
        localStorage.setItem('newUsers', JSON.stringify(updatedUsers));
        alert('✅ Registered! Now click Login');
        isRegister = false;
        form.querySelector('button').innerText = '🚪 Login';
      } else {
        const user = users.find(u => u.username === username && u.password === password);
        if (user) {
          localStorage.setItem('authUser', username);
          window.location.href = 'dashboard.html';
        } else {
          alert('❌ Invalid credentials');
        }
      }
    });
  </script>
</body>
</html>
```

---

### 4️⃣ Create `dashboard.html`
```html
<!DOCTYPE html>
<html>
<head>
  <title>🎉 Dashboard</title>
</head>
<body>
  <h1>🎉 Hello <span id="user"></span>!</h1>
  <button onclick="logout()">🚪 Logout</button>

  <script>
    const user = localStorage.getItem('authUser');
    if (!user) window.location.href = 'index.html';
    document.getElementById('user').textContent = user;

    function logout() {
      localStorage.removeItem('authUser');
      window.location.href = 'index.html';
    }
  </script>
</body>
</html>
```

---

### 5️⃣ Add GitHub Action: `.github/workflows/update-users.yml`
```yaml
name: 🧠 Update Users JSON

on:
  push:
    branches:
      - main

jobs:
  update:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Commit new users.json
      run: |
        git config user.name github-actions
        git config user.email github-actions@github.com
        git add users.json
        git commit -m "🔄 Update users"
        git push
```

---

### 6️⃣ Add Styling (Optional)
`assets/style.css`
```css
body {
  font-family: sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  background: #eef;
}

form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 200px;
}

input, button {
  padding: 10px;
  font-size: 1rem;
}
```

---

## 🚀 Deploy the App
1. Go to your repo Settings ➜ Pages ➜ Source: `main` ➜ `/root`
2. Visit: `https://your-username.github.io/auth-app-github/`

---

## ⚠️ Important Notes
- This is **NOT SECURE** for real-world use (no encryption, no password hashing)
- It’s educational and fun, NOT production-ready

---

