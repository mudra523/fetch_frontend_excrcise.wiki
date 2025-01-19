<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Fetch Frontend Take-Home Exercise - Wiki</title>
</head>
<body style="font-family: Arial, sans-serif; line-height: 1.6; max-width: 800px; margin: 0 auto; padding: 20px;">

  <!-- BANNER / INTRO -->
  <div style="background-color: #f4f9ff; border: 1px solid #d3e3ff; padding: 10px; margin-bottom: 20px; border-radius: 6px;">
    <h1 style="margin: 1em 0 0.5em;">Fetch Frontend Take-Home Exercise</h1>
    <p style="margin-bottom: 1em;">
      Welcome! This project showcases how to build a frontend application to search through a database of shelter dogs. 
      Users can log in, filter by breed, sort, paginate through results, and select favorites to generate a match.
    </p>
  </div>

  <!-- TABLE OF CONTENTS -->
  <div style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">Table of Contents</h2>
    <ul style="margin-bottom: 1em; padding-left: 20px;">
      <li style="margin-bottom: 0.3em;"><a href="#project-overview">Project Overview</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#general-requirements">General Requirements</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#additional-requirements">Additional Requirements</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#how-to-submit">How to Submit</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#evaluation-criteria">Evaluation Criteria</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#api-reference">API Reference</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#screenshots">Screenshots</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#live-demo">Live Demo</a></li>
      <li style="margin-bottom: 0.3em;"><a href="#local-setup">Local Setup</a></li>
    </ul>
  </div>

  <!-- PROJECT OVERVIEW -->
  <div id="project-overview" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">Project Overview</h2>
    <p style="margin-bottom: 1em;">
      This repository contains a Next.js application that uses <strong>Ant Design (Antd)</strong> for UI components 
      and <strong>Axios</strong> for making HTTP requests. It demonstrates:
    </p>
    <ul style="margin-bottom: 1em; padding-left: 20px;">
      <li style="margin-bottom: 0.3em;">A login screen (collects name &amp; email)</li>
      <li style="margin-bottom: 0.3em;">Authentication using the Fetch API (<code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">/auth/login</code>)</li>
      <li style="margin-bottom: 0.3em;">A searchable list of dogs with filtering, sorting, and pagination</li>
      <li style="margin-bottom: 0.3em;">A “favorites” feature that generates a single matched dog from the selected favorites</li>
    </ul>
  </div>

  <!-- GENERAL REQUIREMENTS -->
  <div id="general-requirements" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">General Requirements</h2>
    <ol style="margin-bottom: 1em; padding-left: 20px;">
      <li style="margin-bottom: 0.8em;">
        <strong>Login Screen:</strong>
        <ul style="margin-bottom: 1em; padding-left: 20px;">
          <li>Collect name and email</li>
          <li>Authenticate via <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">POST /auth/login</code></li>
        </ul>
      </li>
      <li style="margin-bottom: 0.8em;">
        <strong>Search Page:</strong>
        <ul style="margin-bottom: 1em; padding-left: 20px;">
          <li>Filter by <strong>breed</strong></li>
          <li>Paginate the results</li>
          <li>Sort alphabetically by breed (asc or desc); default is ascending</li>
          <li>Display all fields from each dog object (except <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">id</code>)</li>
          <li>Favorite dogs and then generate a single match with <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">POST /dogs/match</code></li>
        </ul>
      </li>
      <li>Feel free to use libraries and get creative!</li>
    </ol>
  </div>

  <!-- ADDITIONAL REQUIREMENTS -->
  <div id="additional-requirements" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">Additional Requirements</h2>
    <ul style="margin-bottom: 1em; padding-left: 20px;">
      <li style="margin-bottom: 0.3em;">Host the application publicly</li>
      <li style="margin-bottom: 0.3em;">Publish the code in a public Git repository</li>
      <li style="margin-bottom: 0.3em;">Include documentation to run the site locally</li>
    </ul>
  </div>

  <!-- HOW TO SUBMIT -->
  <div id="how-to-submit" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">How to Submit</h2>
    <p style="margin-bottom: 1em;">
      Please provide your deployed site link and the public repository link via Greenhouse.
    </p>
  </div>

  <!-- EVALUATION CRITERIA -->
  <div id="evaluation-criteria" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">Evaluation Criteria</h2>
    <p style="margin-bottom: 1em;">
      We will review your:
    </p>
    <ul style="margin-bottom: 1em; padding-left: 20px;">
      <li style="margin-bottom: 0.3em;">Code quality</li>
      <li style="margin-bottom: 0.3em;">Best practices</li>
      <li style="margin-bottom: 0.3em;">Fulfillment of minimum requirements</li>
      <li style="margin-bottom: 0.3em;">Site usability/UX</li>
    </ul>
  </div>

  <!-- API REFERENCE -->
  <div id="api-reference" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">API Reference</h2>
    <p style="margin-bottom: 1em;">
      Base URL:
      <a href="https://frontend-take-home-service.fetch.com" target="_blank" rel="noopener noreferrer">https://frontend-take-home-service.fetch.com</a>
    </p>

    <!-- DATA MODEL -->
    <h3 style="margin: 1em 0 0.5em;">Data Model</h3>
    <pre style="background-color: #f5f5f5; padding: 10px; border-radius: 4px; overflow-x: auto;">
interface Dog {
  id: string;
  img: string;
  name: string;
  age: number;
  zip_code: string;
  breed: string;
}

interface Location {
  zip_code: string;
  latitude: number;
  longitude: number;
  city: string;
  state: string;
  county: string;
}

interface Coordinates {
  lat: number;
  lon: number;
}
    </pre>

    <!-- AUTHENTICATION -->
    <h3 style="margin: 1em 0 0.5em;">Authentication</h3>
    <p style="margin-bottom: 1em;">
      You must call <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">POST /auth/login</code> with 
      <strong>name</strong> and <strong>email</strong>. A successful login returns an <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">fetch-access-token</code>
      cookie. Include this cookie with all subsequent calls.
    </p>

    <h4 style="margin: 1em 0 0.5em;">POST /auth/login</h4>
    <pre style="background-color: #f5f5f5; padding: 10px; border-radius: 4px; overflow-x: auto;">
fetch('https://frontend-take-home-service.fetch.com/auth/login', {
  method: 'POST',
  credentials: 'include',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    name: "User Name",
    email: "user@example.com"
  })
});
    </pre>

    <h4 style="margin: 1em 0 0.5em;">POST /auth/logout</h4>
    <p style="margin-bottom: 1em;">
      Ends the user session, invalidating the cookie.
    </p>

    <!-- DOGS ENDPOINTS -->
    <h3 style="margin: 1em 0 0.5em;">Dogs Endpoints</h3>

    <h4 style="margin: 1em 0 0.5em;">GET /dogs/breeds</h4>
    <p style="margin-bottom: 1em;">
      Returns an array of possible breed names.
    </p>

    <h4 style="margin: 1em 0 0.5em;">GET /dogs/search</h4>
    <p style="margin-bottom: 1em;">
      Query parameters: 
      <strong>breeds</strong>, <strong>zipCodes</strong>, <strong>ageMin</strong>, <strong>ageMax</strong>, 
      <strong>size</strong>, <strong>from</strong>, <strong>sort</strong> (<code>breed</code>, <code>name</code>, <code>age</code>)
    </p>

    <p style="margin-bottom: 1em;">
      Example sort: <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">sort=breed:asc</code>
    </p>

    <h4 style="margin: 1em 0 0.5em;">Response</h4>
    <pre style="background-color: #f5f5f5; padding: 10px; border-radius: 4px; overflow-x: auto;">
{
  "resultIds": string[],
  "total": number,
  "next": string,
  "prev": string
}
    </pre>

    <h4 style="margin: 1em 0 0.5em;">POST /dogs</h4>
    <p style="margin-bottom: 1em;">
      Body: array of dog IDs (up to 100). Returns an array of dog objects.
    </p>

    <h4 style="margin: 1em 0 0.5em;">POST /dogs/match</h4>
    <p style="margin-bottom: 1em;">
      Body: array of dog IDs. Returns a single matched dog ID.
    </p>
    <pre style="background-color: #f5f5f5; padding: 10px; border-radius: 4px; overflow-x: auto;">
{
  "match": string
}
    </pre>

    <!-- LOCATIONS ENDPOINTS -->
    <h3 style="margin: 1em 0 0.5em;">Locations Endpoints</h3>

    <h4 style="margin: 1em 0 0.5em;">POST /locations</h4>
    <p style="margin-bottom: 1em;">
      Body: array of ZIP codes (up to 100). Returns location objects.
    </p>

    <h4 style="margin: 1em 0 0.5em;">POST /locations/search</h4>
    <p style="margin-bottom: 1em;">
      Can filter by <strong>city</strong>, <strong>states</strong>, or a geographic bounding box. 
      Returns an object with <code>results</code> and <code>total</code>.
    </p>
    <pre style="background-color: #f5f5f5; padding: 10px; border-radius: 4px; overflow-x: auto;">
{
  "results": Location[],
  "total": number
}
    </pre>
  </div>

  <!-- SCREENSHOTS -->
  <div id="screenshots" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">Screenshots</h2>
    <p style="margin-bottom: 1em;">
      Below are some example screenshots of the application.
    </p>
    <div style="max-width: 100%; margin: 10px 0;">
      <strong>Welcome Page</strong><br/>
      <img src="welcome-page-screenshot.png" alt="Welcome Page Screenshot" 
           style="max-width: 100%; margin: 10px 0; border: 1px solid #ccc; border-radius: 4px;" />
    </div>
    <div style="max-width: 100%; margin: 10px 0;">
      <strong>Login Page</strong><br/>
      <img src="login-page-screenshot.png" alt="Login Page Screenshot" 
           style="max-width: 100%; margin: 10px 0; border: 1px solid #ccc; border-radius: 4px;" />
    </div>
    <div style="max-width: 100%; margin: 10px 0;">
      <strong>Home Page (Dog Search)</strong><br/>
      <img src="home-page-screenshot.png" alt="Home Page Screenshot" 
           style="max-width: 100%; margin: 10px 0; border: 1px solid #ccc; border-radius: 4px;" />
    </div>
  </div>

  <!-- LIVE DEMO -->
  <div id="live-demo" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">Live Demo</h2>
    <p style="margin-bottom: 1em;">
      Check out the live demo here: 
      <span style="font-weight: bold;">[Your Deployed Project Link]</span>
    </p>
  </div>

  <!-- LOCAL SETUP -->
  <div id="local-setup" style="margin-bottom: 2em;">
    <h2 style="margin: 1em 0 0.5em;">Local Setup</h2>
    <ol style="margin-bottom: 1em; padding-left: 20px;">
      <li style="margin-bottom: 0.8em;">
        <strong>Clone the repository:</strong><br/>
        <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">git clone [Your Repository URL]</code>
      </li>
      <li style="margin-bottom: 0.8em;">
        Navigate into the project folder:<br/>
        <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">cd [project-folder]</code>
      </li>
      <li style="margin-bottom: 0.8em;">
        Install dependencies:<br/>
        <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">npm install</code><br/>
        or<br/>
        <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">yarn install</code>
      </li>
      <li style="margin-bottom: 0.8em;">
        Start the local development server:<br/>
        <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">npm run dev</code><br/>
        or<br/>
        <code style="background-color: #f5f5f5; padding: 2px 4px; border-radius: 4px;">yarn dev</code>
      </li>
      <li style="margin-bottom: 0.8em;">
        Open <strong>http://localhost:3000</strong> in your browser.
      </li>
      <li>
        Log in with any name and email to authenticate.
      </li>
    </ol>
  </div>

  <hr style="margin: 2em 0;" />

  <p style="margin-bottom: 1em;">
    Source for this exercise can be found at 
    <a href="https://frontend-take-home.fetch.com/" target="_blank" rel="noopener noreferrer">
      https://frontend-take-home.fetch.com/
    </a>
  </p>
  <p style="margin-bottom: 1em; font-weight: bold;">
    GitHub Repository: [Your Public Repo Link]
  </p>

</body>
</html>
