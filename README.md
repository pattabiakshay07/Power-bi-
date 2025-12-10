<h1>📘 Power BI – Bar Chart & Map Visualization</h1>

<p>
This project contains my practice work from today’s Power BI class, where I learned how to create and format 
<strong>Bar Charts</strong> and <strong>Map Visualizations</strong> using real-world datasets. 
The focus of the session was understanding how Power BI turns data into visual insights and how different visualization types help tell different stories.
</p>

<hr>

<h2>📊 What I Learned Today</h2>

<h3>1️⃣ Bar Chart — Understanding Category Comparisons</h3>
<ul>
  <li>Imported CSV/Excel data into Power BI</li>
  <li>Created a <strong>Clustered Bar Chart / Stacked Bar Chart</strong></li>
  <li>Mapped fields:
    <ul>
      <li><strong>Category → Axis</strong></li>
      <li><strong>Value → Values</strong></li>
    </ul>
  </li>
  <li>Sorted the bar chart (High → Low)</li>
  <li>Added <strong>Data Labels</strong></li>
  <li>Customized colors, fonts, and layout</li>
  <li>Compared categories such as:
    <ul>
      <li>Sales by Region</li>
      <li>Orders by Category</li>
      <li>Profit by Product</li>
    </ul>
  </li>
</ul>

<p><strong>Skill gained:</strong> Ability to read and interpret comparisons across categories.</p>

<h3>2️⃣ Map Visualization — Understanding Geo Insights</h3>
<ul>
  <li>Created a <strong>Map</strong> / <strong>Filled Map</strong> using location data</li>
  <li>Mapped fields:
    <ul>
      <li><strong>Country / State / City → Location</strong></li>
      <li><strong>Value → Size / Color Saturation</strong></li>
    </ul>
  </li>
  <li>Learned how Power BI converts data into geographic points</li>
  <li>Customized:
    <ul>
      <li>Bubble size</li>
      <li>Zoom level</li>
      <li>Tooltips for extra information</li>
    </ul>
  </li>
</ul>

<p><strong>Skill gained:</strong> Ability to visualize geographical distribution of data.</p>

<hr>

<h2>🧠 Key Concepts Learned</h2>

<table>
  <thead>
    <tr>
      <th>Concept</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Data Import</td>
      <td>Bringing data into Power BI from CSV/Excel</td>
    </tr>
    <tr>
      <td>Fields Pane</td>
      <td>Selecting the right fields for visuals</td>
    </tr>
    <tr>
      <td>Visual Formatting</td>
      <td>Changing labels, colors, text, and style</td>
    </tr>
    <tr>
      <td>Data Model Basics</td>
      <td>Understanding how tables and fields interact</td>
    </tr>
    <tr>
      <td>Interactivity</td>
      <td>How visuals filter and interact with each other</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>🎯 Why This Matters</h2>
<p>
Bar Charts and Maps are foundation visuals in Power BI reports.  
They help you answer questions such as:
</p>
<ul>
  <li>Which category performs better?</li>
  <li>Which region has higher sales?</li>
  <li>Is the data increasing or decreasing?</li>
  <li>How does geography affect performance?</li>
</ul>

<p>This is an important step toward building full interactive dashboards.</p>

<hr>

<h2>📁 Repository Structure</h2>

<pre>
📂 PowerBI-Practice
│── BarChart.pbix          # Bar chart visualization
│── MapVisualization.pbix  # Map visualization
│── README.md              # Documentation (this file)
│── Dataset/               # Input CSV/Excel data
</pre>

<hr>

<h2>🚀 Next Steps in Learning</h2>
<ul>
  <li>Add slicers and filters</li>
  <li>Create calculated columns & DAX measures</li>
  <li>Build a multi-page dashboard</li>
  <li>Publish report to Power BI Service</li>
</ul>

<hr>

<h2>👤 Author</h2>
<p><strong>Mike</strong><br>
Power BI & Data Science with Gen AI Student</p>
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Power BI — Scatter Plot & Line Area | Project</title>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial; line-height:1.6; color:#222; padding:24px; max-width:980px; margin:0 auto; }
    header { border-bottom:1px solid #eee; padding-bottom:12px; margin-bottom:20px; }
    h1 { margin:0 0 6px 0; font-size:28px; }
    h2 { margin-top:20px; }
    p.lead { color:#444; margin-top:4px; }
    pre { background:#f6f8fa; padding:12px; overflow:auto; border-radius:6px; }
    .meta { font-size:14px; color:#666; margin-top:6px; }
    .files li { margin:6px 0; }
    .card { border:1px solid #eee; padding:14px; border-radius:8px; background:#fff; box-shadow:0 1px 2px rgba(0,0,0,0.02); }
    img.preview { max-width:100%; height:auto; border-radius:6px; border:1px solid #ddd; }
    .note { background:#fffbea; border-left:4px solid #ffd54f; padding:10px; margin:12px 0; border-radius:6px; }
    .footer { margin-top:28px; padding-top:12px; border-top:1px solid #eee; color:#666; font-size:13px; }
    a.button { display:inline-block; background:#0366d6; color:white; padding:8px 12px; border-radius:6px; text-decoration:none; }
    code.inline { background:#f6f8fa; padding:2px 6px; border-radius:4px; font-size:0.95em; }
  </style>
</head>
<body>
  <header>
    <h1>Power BI Visualizations — Scatter Plot & Line Area</h1>
    <p class="lead">Repository for the Power BI exercise covering Scatter Plot and Line Area visuals, exported assets, and reproducible steps.</p>
    <div class="meta">Author: <strong>Pattabi Akshay</strong> • Created for: Power BI learning session • Topics: Scatter Plot, Line Area</div>
  </header>

  <section class="card">
    <h2>Overview</h2>
    <p>This project demonstrates two core visual techniques in Power BI:</p>
    <ul>
      <li><strong>Scatter Plot</strong> — used to analyze relationships between two numeric variables and show distribution and clustering.</li>
      <li><strong>Line Area (Line + Area)</strong> — used to display trends over time or ordered categories with emphasis on magnitude (area) plus trendline (line).</li>
    </ul>
    <p>Included are the Power BI project file, exported images of visuals, the dataset sample, and step-by-step instructions to reproduce the visuals in Power BI Desktop or Power BI Service.</p>
  </section>

  <section>
    <h2>Files in this repo</h2>
    <ul class="files">
      <li><code>/files/PowerBI_Project.pbix</code> — Power BI Desktop project file (open with Power BI Desktop).</li>
      <li><code>/data/dataset.csv</code> — sample dataset used for building visuals.</li>
      <li><code>/images/scatter_plot.png</code> — exported screenshot of Scatter Plot visual.</li>
      <li><code>/images/line_area.png</code> — exported screenshot of Line Area visual.</li>
      <li><code>README.html</code> — this file.</li>
    </ul>

    <p>
      Quick links:
      <a class="button" href="./files/PowerBI_Project.pbix" target="_blank" rel="noopener">Download .pbix</a>
      &nbsp;
      <a class="button" href="./data/dataset.csv" target="_blank" rel="noopener">Download dataset</a>
    </p>
  </section>

  <section class="card">
    <h2>Preview</h2>
    <p>Scatter Plot (example):</p>
    <img src="images/scatter_plot.png" alt="Scatter Plot preview" class="preview" />
    <p style="margin-top:12px;">Line Area (example):</p>
    <img src="images/line_area.png" alt="Line Area preview" class="preview" />
  </section>

  <section>
    <h2>How to open the project</h2>
    <ol>
      <li>Download the <code>PowerBI_Project.pbix</code> file from the <code>/files</code> folder.</li>
      <li>Open it using <strong>Power BI Desktop</strong> (recommended) or upload to <strong>Power BI Service</strong> if you have an account.</li>
      <li>If opening locally, ensure the CSV dataset path points to the included <code>/data/dataset.csv</code>. If Power BI prompts to re-locate data, choose the <code>data</code> folder from this repo.</li>
    </ol>
    <div class="note">
      <strong>Note:</strong> GitHub will store the .pbix file as a binary artifact. It won't render interactive visuals on GitHub — use Power BI Desktop or Service for interactivity.
    </div>
  </section>

  <section class="card">
    <h2>Visual: Scatter Plot — details & configuration</h2>
    <p><strong>Purpose:</strong> Explore correlation between two continuous variables, identify clusters and outliers, and visualize a third measure via point size or color.</p>
    <h3>Fields used (example)</h3>
    <ul>
      <li><code>X axis:</code> <em>SalesAmount</em></li>
      <li><code>Y axis:</code> <em>Profit</em></li>
      <li><code>Details / Legend:</code> <em>Region</em> or <em>ProductCategory</em></li>
      <li><code>Size:</code> <em>Quantity</em> (optional)</li>
      <li><code>Tooltips:</code> add <em>OrderDate, CustomerName, UnitPrice</em></li>
    </ul>
    <h3>Formatting tips</h3>
    <ul>
      <li>Enable <strong>Data labels</strong> only for highlighted points or on hover (too many labels clutter).</li>
      <li>Use <strong>Log scale</strong> on axes if values span orders of magnitude.</li>
      <li>Set point transparency to reveal overlaps.</li>
      <li>Add a <strong>reference line</strong> (zero or average) to help interpretation.</li>
    </ul>
  </section>

  <section class="card">
    <h2>Visual: Line Area — details & configuration</h2>
    <p><strong>Purpose:</strong> Show trend over time (or ordered categories) while emphasizing magnitude via the filled area beneath the line.</p>
    <h3>Fields used (example)</h3>
    <ul>
      <li><code>Axis:</code> <em>OrderDate (Year/Month)</em></li>
      <li><code>Values:</code> <em>SalesAmount</em></li>
      <li><code>Legend:</code> <em>ProductCategory</em> (optional, for stacked/segmented view)</li>
    </ul>
    <h3>Formatting tips</h3>
    <ul>
      <li>Use <strong>continuous date axis</strong> for time series.</li>
      <li>Adjust opacity of the area so the line remains visible.</li>
      <li>Consider stacking areas only when categories are mutually exclusive.</li>
      <li>Add markers for key dates or events to improve storytelling.</li>
    </ul>
  </section>

  <section>
    <h2>Reproduce steps (short)</h2>
    <ol>
      <li>Open Power BI Desktop → Get Data → CSV → select <code>/data/dataset.csv</code>.</li>
      <li>Transform data in Power Query if needed (parse dates, change types).</li>
      <li>Create a new page for <strong>Scatter Plot</strong>: choose Scatter chart visual, add fields as listed above, format axes and tooltips.</li>
      <li>Create another page for <strong>Line Area</strong>: use Area chart (or combination of Line + Area), set continuous date axis and format area opacity.</li>
      <li>Export images: File → Export → Export current visual as image (or take screenshots) and save to <code>/images</code>.</li>
      <li>Save the .pbix into <code>/files</code> and commit to the repo.</li>
    </ol>
  </section>

  <section class="card">
    <h2>Tips & best practices</h2>
    <ul>
      <li>Keep dataset column names clear and consistent (no spaces or ambiguous names).</li>
      <li>Use color palettes accessible to color-blind users — prefer contrast and single-hue variations for categorical split.</li>
      <li>Document any calculated columns/measures in the report (add a Documentation page inside the PBIX).</li>
      <li>When sharing via GitHub, include exported screenshots because the interactive PBIX won’t render on GitHub itself.</li>
    </ul>
  </section>

  <section>
    <h2>Contributing</h2>
    <p>To contribute, open a PR with small, focused changes. If you update the dataset, include a data dictionary in <code>/data/README.md</code> explaining columns and units.</p>
  </section>

  <footer class="footer">
    <div>Author: <strong>Pattabi Akshay</strong></div>
    <div style="margin-top:6px;">If you want, I can also generate a Markdown version (`README.md`) or add badges and automated screenshots to the repo. — <em>Prepared like a GitHub project profile</em>.</div>
  </footer>
</body>
</html>


