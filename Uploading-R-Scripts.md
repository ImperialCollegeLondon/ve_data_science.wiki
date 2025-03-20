<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Notes: Uploading an R Script to a GitHub Repository</h1>

(This text was written by @arne-exe and is copied directly from https://github.com/ImperialCollegeLondon/ve_data_science/issues/22#issuecomment-2740835471)

<p>These notes should help guide you through uploading an R script to a GitHub repository using Git, Visual Studio Code (VSC), and best practices for version control, branch management, and code formatting.</p>
<hr>
<h2>✅ Prerequisites</h2> 
<p>Before you start, make sure you have the following in place:</p>
<ul>
<li>Git is installed and configured</li>
<li>You have access to the ve_data_science GitHub repository</li>
<li>R (at least version 4.4.2) is installed and added to your system PATH</li>
<li>Visual Studio Code (VSC) is installed, with Git integration enabled</li>
<li>Pre-commit hooks are installed</li>
</ul>
<hr>
<h2>1️⃣ Create a GitHub Issue</h2>
<ul>
<li>In your GitHub repository, create a new <strong>Issue</strong> describing your task, e.g., <em>"Uploading script X"</em>.</li>
<li>This helps track your work and adds context for collaborators.</li>
</ul>
<hr>
<h2>2️⃣ Prepare Your Local Repository</h2>
<ul>
<li>Clone the repository (if not done already).</li>
<li>Navigate into the cloned folder and open it in <strong>Visual Studio Code</strong>.</li>
</ul>
<h3>Check Status and Sync with Remote</h3>
<pre><code class="language-bash">git status
git fetch
git pull
</code></pre>
<ul>
<li>These ensure your local <code inline="">main</code> branch is up to date.</li>
</ul>
<hr>
<h2>3️⃣ Create a New Branch</h2>
<p>Create a new branch for your changes:</p>
<pre><code class="language-bash">git checkout -b meaningful-branch-name
</code></pre>
<p><em>(Use a descriptive name like <code inline="">uploading_t_model_parameters_script</code>, not generic ones like <code inline="">my_feature_branch</code>.)</em></p>
<hr>
<h2>4️⃣ Make Your Changes</h2>
<ul>
<li>Create any new folders under <code inline="">data/</code> or <code inline="">analysis/</code> (currently misspelled as <code inline="">analaysis/</code>.</li>
<li>Use the <strong>template scripts</strong> provided in the repository.</li>
<li>Move your R script into the appropriate folder.</li>
<li>Ensure local datasets are placed in correct subfolders within <code inline="">data/</code>.</li>
</ul>
<hr>
<h2>5️⃣ Stage and Commit Changes</h2>
<p>Check what’s changed:</p>
<pre><code class="language-bash">git status
</code></pre>
<p>Stage your files:</p>
<pre><code class="language-bash">git add path/to/script.R
</code></pre>
<p>Commit your changes:</p>
<pre><code class="language-bash">git commit -m "Uploading script X"
</code></pre>
<hr>
<h2>6️⃣ Handle Pre-commit Checks</h2>
<p>If the commit fails due to pre-commit hook issues:</p>
<h3>Common Problems and Fixes:</h3>

Error | Solution
-- | --
Rscript not found | Add R to system environment PATH
Lintr style issues | Follow suggested fixes or use # nolint where appropriate
Variable/function names too long | Rename using snake_case, max 30 characters
Lines > 88 characters | Reformat or split lines carefully


<blockquote>
<p>💡 Use <strong>VS Code's syntax highlighting</strong> and <strong>Ctrl + Click</strong> to quickly navigate and fix code issues.</p>
</blockquote>
<hr>
<h2>7️⃣ Push Your Branch</h2>
<p>Once your commit passes:</p>
<pre><code class="language-bash">git push -u origin your-branch-name
</code></pre>
<hr>
<h2>8️⃣ Create a Pull Request (PR)</h2>
<ul>
<li>Go to your GitHub repo</li>
<li>Click <strong>"Compare &amp; pull request"</strong></li>
<li>Add a title and description</li>
<li>Assign reviewers and submit</li>
</ul>
<blockquote>
<p>🔄 Any new commits pushed to this branch automatically update the same PR — no need to create a new one.</p>
</blockquote>
<hr>
<h2>9️⃣ Address Review Feedback</h2>
<p>If your reviewer suggests changes:</p>
<ul>
<li>Edit your script locally (while still being on the same branch)</li>
<li>Commit and push again:</li>
</ul>
<h3>On Relative Paths:</h3>
<p>Avoid hardcoded system paths like <code inline="">C:/Users/...</code>. Use relative paths:</p>
<pre><code class="language-r">readxl::read_excel("../../../data/primary/plant/tree_census/tree_census_11_20.xlsx")
</code></pre>
<ul>
<li><code inline="">"../"</code> moves one directory up.</li>
<li>Always ensure you're working in the correct working directory (e.g., by opening the script directly or by setting the working directory manually).</li>
</ul>
<hr>
<h2>🔐 Final Merge &amp; Cleanup</h2>
<p>Once the PR is approved:</p>
<ol>
<li>Merge it via GitHub</li>
<li>Update your local <code inline="">main</code>:</li>
</ol>
<pre><code class="language-bash">git checkout main
git pull origin main
</code></pre>
<ol start="3">
<li>Clean up your feature branch (optional):</li>
</ol>
<pre><code class="language-bash">git branch -d your-branch-name
</code></pre>
<hr>
<h2>🤝 Collaboration Best Practices</h2>
<ul>
<li>Always pull latest changes before starting new work</li>
<li>Keep commits clear and descriptive</li>
<li>Never push directly to <code inline="">main</code></li>
<li>Communicate clearly in PRs and commit messages</li>
<li>Ask for help if <code inline="">lintr</code> feedback is confusing — even paste the code into ChatGPT for help!</li>
</ul></body></html><!--EndFragment-->



</body>
</html>