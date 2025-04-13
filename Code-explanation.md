<h1>Google Cloud Vision API Setup & Deployment</h1>

  <h2>1. Enable Vision API</h2>
  <ol>
    <li>Go to <a href="https://console.cloud.google.com" target="_blank">Google Cloud Console</a></li>
    <li>Navigate to <strong>APIs & Services > Library</strong></li>
    <li>Search for <strong>Cloud Vision API</strong> and enable it</li>
  </ol>

  <h2>2. Create a Service Account</h2>
  <ol>
    <li>Go to <strong>IAM & Admin > Service Accounts</strong></li>
    <li>Create a new account:
      <ul>
        <li>Name: <code>vision</code></li>
        <li>Role: <code>Cloud Vision API User</code></li>
      </ul>
    </li>
    <li>Go to the <strong>Keys</strong> tab</li>
    <li>Create a new key (choose <strong>JSON</strong>) and download it</li>
    <li>Save it safely (e.g. <code>~/vision-key.json</code>)</li>
  </ol>

  <h2>3. Command Line Deployment</h2>
  <p><strong>Initialize Google Cloud:</strong></p>
  <pre>gcloud init</pre>

  <p><strong>Set credentials:</strong></p>
  <pre>export GOOGLE_APPLICATION_CREDENTIALS="~/vision-key.json"</pre>

  <p><strong>Deploy the app:</strong></p>
  <pre>gcloud app deploy</pre>

  <h2>4. Project Folder Example</h2>
  <pre>
visionexercise/
├── app.yaml
├── main.py
├── templates/
│   └── index.html
└── static/
    └── style.css
  </pre>

  <h2>5. Optional: Clone Wiki Locally</h2>
  <pre>git clone https://github.com/Onipsirc/visionexercise.wiki.git</pre>

  <h2>6. Summary</h2>
  <table>
    <tr><th>Task</th><th>Status</th></tr>
    <tr><td>Enable API</td><td>✅</td></tr>
    <tr><td>Create Service Account</td><td>✅</td></tr>
    <tr><td>Configure Key</td><td>✅</td></tr>
    <tr><td>Deploy Application</td><td>✅</td></tr>
  </table>

</body>
</html>