<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Fetch Frontend Take-Home Exercise - Wiki</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      max-width: 800px;
      margin: 0 auto;
      padding: 20px;
    }
    h1, h2, h3 {
      margin: 1em 0 0.5em;
    }
    p {
      margin-bottom: 1em;
    }
    ul {
      margin-bottom: 1em;
    }
    code {
      background-color: #f5f5f5;
      padding: 2px 4px;
      border-radius: 4px;
    }
    .banner {
      background-color: #f4f9ff;
      border: 1px solid #d3e3ff;
      padding: 10px;
      margin-bottom: 20px;
      border-radius: 6px;
    }
    .section {
      margin-bottom: 2em;
    }
    .screenshots img {
      max-width: 100%;
      margin: 10px 0;
      border: 1px solid #ccc;
      border-radius: 4px;
    }
    .links {
      font-weight: bold;
    }
  </style>
</head>
<body>

<h1>Fetch Frontend Take-Home Exercise</h1>
<div class="banner">
  <p><strong>Project:</strong> A Next.js web application that helps dog-lovers explore adoptable dogs by filtering, sorting, and searching through a shelter database.</p>
  <p><strong>Stack Used:</strong> Next.js, Ant Design (Antd), and Axios.</p>
</div>

<div class="section">
  <h2>1. How It Was Made</h2>
  <p>
    This project was built using the Next.js framework for React, enabling server-side rendering and a smoother developer experience. 
    <strong>Ant Design</strong> (Antd) was chosen as the UI library to expedite building a consistent, elegant interface. 
    <strong>Axios</strong> is used for HTTP requests to communicate with the provided Fetch.com endpoints.
  </p>
  <p>
    After creating the project with <code>create-next-app</code>, essential pages were implemented:
  </p>
  <ul>
    <li><strong>Welcome Page</strong> – Brief introduction and link to the login form.</li>
    <li><strong>Login Page</strong> – Collects user name and email, uses <code>/auth/login</code> to authenticate.</li>
    <li><strong>Home Page</strong> – Displays dog search results, allowing filtering by breed, sorting by breed, pagination, and a favorites list. The user can also generate a match from favorites.</li>
  </ul>
</div>

<div class="section">
  <h2>2. How It Works</h2>
  <ul>
    <li><strong>User Authentication:</strong> The user provides their name and email, which is sent to the <code>/auth/login</code> endpoint. A session cookie is returned and automatically included in subsequent requests.</li>
    <li><strong>Dog Search:</strong> Once authenticated, the app fetches dog data from <code>/dogs/search</code>, applying filters (breed, pagination) and sorting (alphabetical by breed). This data is rendered using Antd components for tables/cards.</li>
    <li><strong>Favorites & Match:</strong> Users can add dogs to their favorites. When they’re ready, the app sends those favorites’ IDs to <code>/dogs/match</code>, which returns a single matched dog ID.</li>
  </ul>
  <p>
    The design is intended to be both user-friendly and flexible for extension. All critical requirements (login, filter by breed, sort, pagination, showing dog fields, favorites list, and a match generator) are covered.
  </p>
</div>

<div class="section">
  <h2>3. Screenshots</h2>
  <div class="screenshots">
    <p><strong>Welcome Page</strong></p>
    <img src="welcome-page-screenshot.png" alt="Welcome Page Screenshot" />

    <p><strong>Login Page</strong></p>
    <img src="login-page-screenshot.png" alt="Login Page Screenshot" />

    <p><strong>Home Page</strong></p>
    <img src="home-page-screenshot.png" alt="Home Page Screenshot" />
  </div>
</div>

<div class="section">
  <h2>4. Live Link</h2>
  <p>
    You can explore the deployed site here: 
    <span class="links">[Your Deployed Project URL]</span>
  </p>
</div>

<div class="section">
  <h2>5. Local Setup</h2>
  <ol>
    <li><strong>Clone the Repo:</strong> <code>git clone [Your Repository URL]</code></li>
    <li><strong>Install Dependencies:</strong> <code>npm install</code> (or <code>yarn install</code>)</li>
    <li><strong>Run Development Server:</strong> <code>npm run dev</code> (or <code>yarn dev</code>)</li>
    <li>Open <code>http://localhost:3000</code> in your browser to view the app.</li>
    <li>Log in with any valid name and email to begin searching.</li>
  </ol>
</div>

<div class="section">
  <h2>6. Source & Documentation</h2>
  <p>
    For more information about the API endpoints and usage guidelines, see: 
    <a href="https://frontend-take-home.fetch.com/" target="_blank" rel="noopener noreferrer">
      https://frontend-take-home.fetch.com/
    </a>.
  </p>
  <p>
    <strong>GitHub Repository:</strong> 
    <span class="links">[Your Public Repository Link]</span>
  </p>
</div>

</body>
</html>
