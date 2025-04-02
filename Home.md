<style>
/* Tab Menu Styling */
.tabs {
    display: flex;
    border-bottom: 2px solid #ccc;
}

.tab {
    padding: 10px 20px;
    cursor: pointer;
    border: 1px solid #ccc;
    border-bottom: none;
    background-color: #f1f1f1;
    font-weight: bold;
}

.tab.active {
    background-color: white;
    border-top: 2px solid #0078D7;
}

.tab-content {
    display: none;
    padding: 15px;
    border: 1px solid #ccc;
}

.tab-content.active {
    display: block;
}
</style>

<!-- Tab Menu -->
<div class="tabs">
    <div class="tab active" onclick="showTab(event, 'tab1')">CI/CD Setup</div>
    <div class="tab" onclick="showTab(event, 'tab2')">GitHub Actions</div>
    <div class="tab" onclick="showTab(event, 'tab3')">C++ Workflow</div>
</div>

<!-- Tab Content -->
<div id="tab1" class="tab-content active">
    <h2>CI/CD with GitHub Actions</h2>
    <p>Learn how to set up a self-hosted runner for a C# WPF project.</p>
    <a href="/your-repo/wiki/CI-CD-Setup">Read More</a>
</div>

<div id="tab2" class="tab-content">
    <h2>GitHub Actions Workflow</h2>
    <p>Automate your deployment process with GitHub Actions.</p>
    <a href="/your-repo/wiki/GitHub-Actions">Read More</a>
</div>

<div id="tab3" class="tab-content">
    <h2>Fixing C++ Workflow Issues</h2>
    <p>How to resolve Visual Studio C++ build component errors.</p>
    <a href="/your-repo/wiki/C++-Workflow-Issues">Read More</a>
</div>

<script>
function showTab(event, tabId) {
    var tabs = document.querySelectorAll('.tab');
    var contents = document.querySelectorAll('.tab-content');

    tabs.forEach(tab => tab.classList.remove('active'));
    contents.forEach(content => content.classList.remove('active'));

    event.currentTarget.classList.add('active');
    document.getElementById(tabId).classList.add('active');
}
</script>


