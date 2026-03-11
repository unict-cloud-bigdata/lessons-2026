# The "New" Big Data & Literate Programming

**Course**: Cloud Computing and Big Data - 2025/2026  
**Instructor**: Prof. Salvo Nicotra  
**Lesson 1**: Introduction to the course, Notebooks (Colab), Reproducible methodology

---

## Introduction: We Live in a Data World

The modern world is characterized by an unprecedented generation and consumption of data. Every minute of every day, billions of data points are created, shared, and processed across the globe.

### Internet Minute Statistics

The "Internet Minute" visualization demonstrates the massive scale of data generation in today's connected world. In just 60 seconds:
- Millions of messages are sent
- Thousands of hours of video are uploaded
- Billions of searches are performed
- Terabytes of data flow through networks

This exponential growth in data generation forms the foundation of what we now call "Big Data."

---

## The Data Revolution: From Industry 3.0 to 5.0

The evolution of data's role in society can be traced through the industrial revolutions, each marking a significant transformation in how we create, process, and leverage information.

### The Information Age (Industry 3.0)

**Historical Context** (Manuel Castells, 1996):

> "Although the scientific and industrial predecessors of electronics-based information technologies can be found decades before the 1940s (not the least being the invention of the telephone by Bell in 1876, of the radio by Marconi in 1898, and of the vacuum tube by De Forest in 1906), it was during the Second World War, and in its aftermath, that major technological breakthroughs in electronics took place: the first programmable computer, and the transistor, source of microelectronics, the true core of the information technology revolution in the twentieth century."

**Information Age Data Pillars:**

1. **Digital transformation**: Data became the foundation of the digital economy, driving decision-making across industries
2. **Exponential growth**: Data generation exploded with the proliferation of computers, internet, and connected devices
3. **Knowledge economy**: Information and data processing capabilities became key economic assets, replacing traditional manufacturing as primary value creators

### The Intelligent Age (Industry 4.0)

**The Fourth Industrial Revolution** (World Economic Forum, 2016):

> "We stand on the brink of a technological revolution that will fundamentally alter the way we live, work, and relate to one another. In its scale, scope, and complexity, the transformation will be unlike anything humankind has experienced before. We do not yet know just how it will unfold, but one thing is clear: the response to it must be integrated and comprehensive, involving all stakeholders of the global polity, from the public and private sectors to academia and civil society."

**Intelligent Age Data Pillars:**

1. **AI and Machine Learning**: Data fuels intelligent systems that can learn, predict, and make autonomous decisions at scale
2. **Big Data Analytics**: Massive volumes of structured and unstructured data from IoT devices, sensors, and digital platforms enable real-time insights and optimization
3. **Data-driven automation**: Smart factories, autonomous vehicles, and intelligent systems leverage data to transform industries through cyber-physical integration

### Towards the Cognitive Age (Industry 5.0)

Industry 5.0 represents a paradigm shift from pure automation to human-machine collaboration, emphasizing sustainability, resilience, and human-centricity.

#### The "Human" Issue (Michael Rada, 2015)

Michael Rada, who coined the term "INDUSTRY 5.0" in 2015, highlighted a critical gap:

> "There are many trials to clone animals. First flowers get 'electronics support' already. Growing is the number of human cloning trials (of course with the aim to help in medicine), but in my whole life I have not noticed trials to find a way how to feed people and animals and nature with digits '1' and '0' which are behind all virtual worlds.

> Due to this issue I have decided myself that INDUSTRY 4.0 has to be outrun by INDUSTRY 5.0 and because there is none, I have to build it from scratch. I name it INDUSTRIAL UPCYCLING and the tools and environment of this industry is not virtual but PHYSICAL.

> The tools are the hands, hammers, cutters, saws, as well as computers, 3D scanners and printers and much more, but with one significant difference - we use these tools as tools, do not give them the function and brain to WORK FOR US, but WORK WITH US."

#### From Mass Production to Mass Personalization

**Esben H. Østergaard** (Founder and CTO, Universal Robots, 2018):

> "Industry 5.0 is a return to pre-industrial production, but one that is enabled by the most advanced technologies out there."

#### The European Vision (2021)

The European Commission's perspective on Industry 5.0:

> "The Industry of the Future approach brings benefits for industry, for workers and for society. It empowers workers, as well as addresses the evolving skills and training needs of employees. It increases the competitiveness of industry and helps attract the best talents."

#### The Cognitive Era (IBM & Beyond)

- **Ginni Rometty** (CEO IBM) in 2015 officially declared the dawn of the "Cognitive Era" to describe the business world being changed by IBM Watson
- **John Nosta** took IBM's 2015 concept and updated it for the generative AI boom in 2023:

> "At the core of this revolution is the symbiosis between human intelligence and computational prowess. Unlike previous industrial revolutions that mechanized physical labor or digitalized information processing, the Cognitive Age leverages AI as a cognitive partner, augmenting and enhancing human intellect."

**Cognitive Age Data Pillars:**

1. **Human-centric data**: Data systems designed to augment human creativity, intuition, and decision-making rather than replace it
2. **Sustainable and ethical data**: Focus on responsible data governance, privacy protection, and using data to address societal and environmental challenges
3. **Collaborative intelligence**: Integration of human expertise with AI insights, creating symbiotic systems where data serves both technological and human flourishing

---

## (Big) Data

### What is Data?

> The Latin word data is the plural of datum, "(thing) given", neuter past participle of dare, "to give". 
> The first English use of the word "data" is from the 1640s. 
> The word "data" was first used to mean "transmissible and storable computer information" in 1946. 
> The expression "data processing" was first used in 1954.

[Wikipedia](https://en.wikipedia.org/wiki/Data)

**Cambridge Dictionary definition:**

> **Information**, especially facts or numbers, collected to be examined and considered and used to help decision-making, or **information** in an electronic form that can be stored and used by a computer

[Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/data)

### What is Information?

**information**

> facts about a situation, person, event, etc.:

[Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/information)

### The Key Differences Between Data vs Information

Source: <https://bloomfire.com/blog/data-vs-information/>

**Key distinctions:**

- Data is a collection of facts, while information puts those facts into context.
- While data is raw and unorganized, information is organized.
- Data points are individual and sometimes unrelated. Information maps out that data to provide a big-picture view of how it all fits together.
- Data, on its own, is meaningless. When it's analyzed and interpreted, it becomes meaningful information.
- Data does not depend on information; however, information depends on data.
- Data typically comes in the form of graphs, numbers, figures, or statistics. Information is typically presented through words, language, thoughts, and ideas.
- Data isn't sufficient for decision-making, but you can make decisions based on information.

#### Data → Information

**data** is **information** stored that can be analyzed in a specific context to get the same or new information.

Suppose we have the "data" written on a paper, what does it mean?

We need some context (or metadata) to understand what these data means. It could be:

- Alice has 10 years
- Alice has 10$ in the wallet

### ISO 11404:2007 Information Technology - General Purpose Datatypes

<http://standards.iso.org/ittf/PubliclyAvailableStandards/c039479_ISO_IEC_11404_2007(E).zip>

Three notions of datatype:

- the **conceptual**, or abstract, notion of a datatype, which characterizes the datatype by its nominal values and properties;
- the **structural** notion of a datatype, which characterizes the datatype as a conceptual organization of specific component datatypes with specific functionalities;
- the **implementation** notion of a datatype, which characterizes the datatype by defining the rules for representation of the datatype in a given environment.

---

## Big Data

> "Big data is like teenage sex; everyone talks about it, nobody really knows how to do it, everyone thinks everyone else is doing it, so everyone claims they are doing it." (Dan Ariely, American Professor)

<https://towardsdatascience.com/top-15-famous-data-science-quotes-f2e010b8d214>

### What is Big Data?

#### A Market Perspective: Market Size

The big data market has grown steadily and rapidly, rising from **$35B in 2017** to **$64B in 2021**.  

Forecasts project continued expansion to **$70B (2022)**, **$77B (2023)**, **$84B (2024)**, and **$90B (2025)**, reaching about **$103B by 2027**.  

This sustained growth highlights big data's strategic role in innovation and industry transformation.

[Source](https://scoop.market.us/big-data-statistics/)

#### Big Data is Better Data

Ted Talk by Kenneth Cukier in 2014:

> Big data is important, and big data is new, ..., the only way this planet is going to deal with its global challenges ... is because of the effective use of data.

> One reason why we have so much data in the world today is we are collecting things that we've always collected information on, but another reason why is we're taking things that have always been informational but have never been rendered into a data format and we are putting it into data.

> You have more information. You can do things that you couldn't do before. One of the most impressive areas where this concept is taking place is in the area of machine learning.

[Watch the TED Talk](https://www.youtube.com/watch?v=8pHzROP1D-w&start=113)

#### The Book of Why

The Book of Why: The New Science of Cause and Effect is a 2018 nonfiction book by computer scientist Judea Pearl and writer Dana Mackenzie. The book explores the subject of causality and causal inference from statistical and philosophical points of view for a general audience. [Wikipedia](https://en.wikipedia.org/wiki/The_Book_of_Why)

> Data can tell you that the people who took a medicine recovered faster than those who did not take it, but they can't tell you why. Maybe those who took the medicine did so because they could afford it and would have recovered just as fast without it.

### The V's of Big Data

#### Initial 3Vs

Initially, the 3Vs of Big Data (**Volume, Velocity, and Variety**) were identified by analyst Doug Laney in 2001 in the META Group report *3D Data Management: Controlling Data Volume, Velocity, and Variety*.

#### Volume

From day one, the **Zettabyte** has been a benchmark that analysts have targeted as a major networking milestone.

When will global Internet traffic reach an annual run rate of one Zettabyte? Well, that day has finally come. According to estimates, the world's collective Internet use reached the Zettabyte threshold for calendar year 2016 on September 9, 2016.

<https://blogs.cisco.com/sp/the-zettabyte-era-officially-begins-how-much-is-that>

**Volume over the years:**

Volume of data/information created, captured, copied, and consumed worldwide from 2010 to 2020, with forecasts from 2021 to 2025 (in zettabytes) from [Statista](https://www.statista.com/statistics/871513/worldwide-data-created/) and AI-generated forecasts from 2025 to 2029 based on Worldwide IDC Global DataSphere Forecast, 2025–2029 [IDC](https://my.idc.com/getdoc.jsp?containerId=US53363625).

#### Velocity

Velocity is about **how fast data is generated, transmitted, and processed**—and current trends show clear acceleration.

- As shown in the *Internet Minute* example, data creation is continuously increasing. IDC forecasts that by 2026, about **7 petabytes (PB) of new data per second** will be generated globally ([ref](https://www.ricoh-usa.com/en/insights/articles/data-velocity-improve-customer-experience)).
- Network throughput (**bandwidth**) keeps improving thanks to mobile-network evolution and data-center investments, with infrastructures targeting up to **1.6 Tb/s** ([ref](https://www.hpe.com/emea_africa/en/what-is/ai-data-center-networking.html)).
- Processing capacity is also advancing through stream processing and edge computing, enabling low latency required by emerging applications such as autonomous vehicles, robotic surgery, and cognitive collaboration.

As an example, see how 6G is estimated to achieve up to 1 Tb/s [ref](https://www.highspeedinternet.com/resources/6g-internet).

#### Variety

Variety refers to the diversity and complexity of data formats and sources in big data systems.  

For example, when a telecommunications company (e.g., Telstra) records call-centre activity, it manages:

- **structured data**: fields that follow a predefined schema (e.g., customer ID, call timestamp, service type);
- **unstructured data**: content without a fixed schema (e.g., call audio recordings, free-text operator notes, issue history).

[ref](https://www.futurelearn.com/info/courses/applied-big-data-analytics/0/steps/52404)

#### 4V: Adding Veracity

Oracle added **Veracity**, i.e., the trustworthiness, quality, and reliability of data (noise, uncertainty, bias).

<https://uwex.wisconsin.edu/stories-news/what-is-big-data/>

#### 5V: Adding Value

Oguntimilehin added **Value** as the fifth V of Big Data.

#### 10V

In 2014, Data Science Central's Kirk Borne defined big data in 10 V's.

#### 17V: The Comprehensive Framework

In 2017, researchers **Arockia Panimalar**, **Varnekha Shree**, and **Veneshia Kathrine** published a comprehensive framework in their paper ["The 17 V's Of Big Data"](https://www.irjet.net/archives/V4/i9/IRJET-V4I957.pdf), extending previous models to encompass **17 characteristics** plus **1 C** (Complexity).

This expansion reflects the maturation of Big Data as a field, recognizing that the original 3Vs were insufficient to capture the multifaceted nature of modern data challenges.

**The 17 V's include:**

Volume, Velocity, Variety, Veracity, Value, Variability, Visualization, Viscosity, Virality, Validity, Volatility, Vulnerability, Venue, Vocabulary, Vagueness, Verbosity, and Voluntariness.

**Plus Complexity (C):** The interconnectedness and difficulty of understanding relationships within massive, heterogeneous datasets.

**Why so many V's?**

Each characteristic addresses a specific challenge or dimension:
- **Variability**: Data meaning changes over time (context-dependent)
- **Viscosity**: Resistance to flow and difficulty in accessing data
- **Virality**: Speed at which data spreads through networks
- **Volatility**: How long data remains valid and useful
- **Vulnerability**: Security and privacy risks
- **Voluntariness**: Whether data is provided willingly or passively collected

While some critique this proliferation of V's as excessive, it demonstrates the **growing sophistication** of Big Data discourse and the recognition that managing modern data ecosystems requires attention to numerous technical, ethical, and operational dimensions.

### Big Data Landscape

The Big Data landscape is vast and includes numerous tools and platforms for data processing, storage, analytics, and visualization. The ecosystem continues to evolve rapidly.

### Big Data in the Real World

According to McKinsey research on insights to impact, creating and sustaining data-driven commercial growth requires:

1. Clear business objectives linked to data initiatives
2. Robust data infrastructure and governance
3. Advanced analytics capabilities
4. Organizational change management
5. Continuous measurement and optimization

<https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/insights-to-impact-creating-and-sustaining-data-driven-commercial-growth>

---

## Literate Programming and Notebooks

### Are We Going to Make Computations Using Notebooks?

There are some great historical examples of using physical notebooks for computational and scientific work:

- **Leonardo da Vinci** used notebooks extensively for his engineering and scientific observations (Codex Atlanticus)
- **Albert Einstein** used notebooks for calculations on gravity and other groundbreaking physics

### Use a Real Notebook (Computer)!

Modern computational notebooks combine the best of both worlds: the flexibility and narrative structure of physical notebooks with the power of executable code.

### The Time Challenge

To get value from data, traditionally required lots of time. We need efficient tools to work with data at scale.

### Notebook Interface

**Wikipedia definition:**

> A notebook interface (also called a computational notebook) is a virtual notebook environment. It pairs the functionality of word processing software with both the shell and kernel of that notebook's programming language. Millions of people use notebook interfaces to analyze data for science, journalism, and education.

[Wikipedia](https://en.wikipedia.org/wiki/Notebook_interface)

**Technical definition:**

> A notebook is a shareable document that combines computer code, plain language descriptions, data, rich visualizations like 3D models, charts, graphs and figures, and interactive controls. A notebook, along with an editor (like JupyterLab), provides a fast interactive environment for prototyping and explaining code, exploring and visualizing data, and sharing ideas with others.

<https://docs.jupyter.org/en/latest/>

### Origins

In 1988, the notebook interface was used as [Mathematica](https://www.wolfram.com/mathematica/) frontend.

> It's fun today to launch Mathematica 1.0 on an old computer, and compare it with today.

[Source](https://writings.stephenwolfram.com/2018/06/weve-come-a-long-way-in-30-years-but-you-havent-seen-anything-yet/)

### Literate Programming

**Donald Knuth (1984):**

> Literate programming: Instead of imagining that our main task is to instruct a computer what to do, let us concentrate rather on explaining to human beings what we want a computer to do.

**Literate Computing (Fernando Perez):**

> A literate computing environment is one that allows users not only to execute commands interactively but also to store in a literate document format the results of these commands along with figures and free-form text that can include formatted mathematical expressions.

Millman KJ and Perez F (2014) Implementing Reproducible Research

### Developing Open Source Scientific Practice

Reproducibility in computational research requires:

1. Sharing of scientific software, data, and knowledge necessary for reproducible research
2. Readable, tested, validated, and documented software as the basis for reliable scientific outcomes
3. High standards of computational literacy in the education of mathematicians, scientists, and engineers
4. Open source software developed by collaborative, meritocratic communities of practice

### What is a Notebook Then?

**Mike Bostock** (creator of D3.js, founder of Observable):

> A Notebook is an interactive, editable document defined by code. It's a computer program, but one that's designed to be easier to read and write by humans.

**Michelle Ufford** (Notable.io, formerly Head of Data at Netflix):

> When we look at the future and we try to think what does it look like to work with data, we think it looks an awful lot like a notebook experience.

Note: Notable.io has shutdown ([ref](https://news.ycombinator.com/item?id=38659315))

---

## Use Cases

### Netflix: Data Role

Over the last 10 years, data engineering has become a key component of what makes Netflix successful. There are many different engineering roles who interact with the data infrastructure at Netflix, including:

- Data analysts
- Machine learning scientists
- Analytics engineers
- Software engineers

As data engineering and data science has grown, the tooling has expanded. The people in different data roles at Netflix might use Apache Spark, Presto, Python, Scala, SQL, or many other applications to study data. But in recent years, there is one tool that has stood out for its ability to be distinctly useful: Jupyter Notebooks.

[Interview at Software Engineering Daily](https://softwareengineeringdaily.com/2019/01/15/notebooks-at-netflix-with-matthew-seal/)

### PayPal: Need for a Centralized (and Explanatory) Reference

Key benefits for PayPal:

- **Unified Data Access**: Simplifies querying across Hive, HBase, Kafka, etc. via Gimel Data API
- **Interactive Analysis**: Combines code, visuals, and documentation in one shareable tool
- **Enterprise-Ready**: Secure, scalable, and audit-friendly for PayPal's internal use

<https://medium.com/paypal-engineering/paypal-notebooks-powered-by-jupyter-fd0067bd00b0>

### Adobe: Data for Enterprise

Key benefits for Adobe:

- **Collaborative Workflows**: Real-time sharing and teamwork on notebooks
- **Scalable Infrastructure**: Dynamically handles large-scale data and compute needs
- **Standardized Environment**: Ensures consistency and reproducibility across teams

<https://medium.com/adobetech/reimagining-jupyter-notebooks-for-enterprise-scale-8bc6340d504a>

### O'Reilly: Bring Your Learning to Life

**Don't just learn—do.** Apply the skills you're reading about in real time with interactive Jupyter Notebooks.

<https://www.oreilly.com/online-learning/introducing-jupyter-notebooks.html>

### Interest Over Time

Google Trends shows growing interest in notebook platforms including Jupyter, Colab, RStudio, Kaggle, and Databricks.

<https://trends.google.com/trends/explore?date=2014-01-01%202025-03-27&q=jupyter,colab,Rstudio,kaggle,databricks&hl=en>

---

## Jupyter

### What is Jupyter?

> Free software, open standards, and web services for interactive computing across all programming languages

<https://jupyter.org/>

### List of Jupyter-Compatible Notebooks

- **[JupyterLab](https://jupyter.org/)**: Official next-gen interface for Jupyter; supports notebooks, terminals, code consoles, and more  
- **[Jupyter Notebook (Classic)](https://jupyter.org)**: The original web-based interactive computing interface  
- **[Anaconda](https://www.anaconda.com/)**: Local installation with Jupyter Notebook/Lab included via Navigator or CLI  
- **[Binder](https://mybinder.org/)**: Free, temporary Jupyter environments from GitHub repos—ideal for demos and testing  
- **[CoCalc](https://cocalc.com/)**: Offers standard Jupyter environments with collaboration features  
- **[Kaggle Kernels](https://www.kaggle.com/code)**: While lightly customized, still uses vanilla Jupyter backend and `.ipynb` compatibility  
- **[Saturn Cloud](https://saturncloud.io/)**: Supports launching standard Jupyter Notebooks in scalable cloud environments  
- **[IBM Watson Studio (Lite)](https://www.ibm.com/cloud/watson-studio)**: Offers standard JupyterLab environments in free tier  
- **[JetBrains Datalore (Community Edition)](https://datalore.jetbrains.com/)**: Slightly modified UI but retains `.ipynb` compatibility and Jupyter-like workflows
- **[VS Code](https://code.visualstudio.com/)**: Local IDE with native support for Jupyter Notebooks via the Python extension; runs vanilla `.ipynb` files in a Jupyter-compliant interface

### History

Project Jupyter is a non-profit, open-source project, born out of the IPython Project in 2014 as it evolved to support interactive data science and scientific computing across all programming languages. Jupyter will always be 100% open-source software, free for all to use.

**The name** refers to the first three programming languages supported (Julia, Python, R).

**The logo** represents the Jupiter planet with its main moons, symbolizing the 3 languages. It's a tribute to Galileo Galilei, who discovered Jupiter's moons.

### Impact

In 2021, Nature added IPython as one of the "Ten computer codes that transformed science":

<https://www.nature.com/articles/d41586-021-00075-2>

---

## Jupyter Notebooks

<https://jupyter-notebook.readthedocs.io/>

### Components of Jupyter Notebooks

- **Notebook web application**: An interactive web application for writing and running code interactively and authoring notebook documents.
- **Kernels**: Separate processes started by the notebook web application that runs users' code in a given language and returns output back to the notebook web application.
- **Notebook documents**: Self-contained documents that contain a representation of all content visible in the notebook web application, including inputs and outputs of the computations, narrative text, equations, images, and rich media representations of objects.

### The Notebook Web Application

#### Dashboard

The Dashboard is the initial page and lists the files available in the directory and the running notebooks.

Please note that the scope depends on the path where the application is launched.

#### Notebook Editor

The editor of a notebook is "word" style with a menu on top.

#### Main Features

- Edit code in the browser, with automatic syntax highlighting, indentation, and tab completion/introspection
- Run code from the browser, with the results of computations attached to the code which generated them
- See the results of computations with rich media representations, such as HTML, LaTeX, PNG, SVG, PDF, etc.
- Create and use interactive JavaScript widgets, which bind interactive user interface controls and visualizations to reactive kernel-side computations
- Author narrative text using the Markdown markup language
- Include mathematical equations using LaTeX syntax in Markdown, which are rendered in-browser by MathJax

### Kernels

- Through Jupyter's kernel and messaging architecture, the Notebook allows code to be run in a range of different programming languages
- For each notebook document that a user opens, the web application starts a kernel that runs the code for that notebook
- Each kernel is capable of running code in a single programming language and there are kernels available in many languages

<https://github.com/jupyter/jupyter/wiki/Jupyter-kernels>

### Notebook Documents

Notebook documents contain the inputs and outputs of an interactive session as well as narrative text that accompanies the code but is not meant for execution. Rich output generated by running code, including HTML, images, video, and plots, is embedded in the notebook, which makes it a complete and self-contained record of a computation.

When you run the notebook web application on your computer, notebook documents are just files on your local filesystem with a `.ipynb` extension. This allows you to use familiar workflows for organizing your notebooks into folders and sharing them with others.

### Structure of a Notebook Document

Internally, notebook documents are:

- **JSON** (<https://en.wikipedia.org/wiki/JSON>) data 
- with binary values **base64** (<https://en.wikipedia.org/wiki/Base64>) encoded

This allows them to be read and manipulated programmatically by any programming language. Because JSON is a text format, notebook documents are version control friendly.

### Cells

Notebooks consist of a linear sequence of cells. There are three basic cell types:

- **Code cells**: Input and output of live code that is run in the kernel
- **Markdown cells**: Narrative text with embedded LaTeX equations
- **Raw cells**: Unformatted text that is included, without modification, when notebooks are converted to different formats using nbconvert

#### Markdown Cell

> Markdown is a plain text format for writing structured documents, based on conventions for indicating formatting in email and usenet posts. It was developed by John Gruber (with help from Aaron Swartz) and released in 2004.

As Gruber writes:

> The overriding design goal for Markdown's formatting syntax is to make it as readable as possible. The idea is that a Markdown-formatted document should be publishable as-is, as plain text, without looking like it's been marked up with tags or formatting instructions.

<http://daringfireball.net/projects/markdown/>

**Markdown References:**
- <https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet>
- <https://www.markdownguide.org/>

#### Code Cell

- Cell where it's possible to insert code associated with the kernel of the notebook (i.e., Python)
- Code cells interact with the kernel using a protocol—the code is executed and output (if any) is printed after the cell
- Cells are executed in order; no other cell code is effectively executed until the previous one completes

### REPL

The REPL (Read-Eval-Print Loop) is a fundamental concept in interactive computing:

- The **read** function accepts an expression from the user and parses it into a data structure in memory
- The **eval** function takes this internal data structure and evaluates it
- The **print** function takes the result yielded by eval and prints it out to the user
- The development environment then returns to the read state, creating a **loop**, which terminates when the program is closed

```lisp
(define (REPL env)
  (print (eval env (read)))
  (REPL env))
```

### Edit / Command Mode

Notebooks have two modes:

**Edit Mode (green):**
- It's possible to write in the cell
- Code is not immediately executed
- Some IDE features (but it's not an IDE):
  - Syntax highlighting
  - Code completion

**Command Mode (blue):**
- Navigation mode with special keys to author the notebook
- Basic navigation: enter, shift-enter, up/k, down/j
- Saving the notebook: s
- Change cell types: y, m, 1-6, t
- Cell creation: a, b
- Cell editing: x, c, v, d, z
- Kernel operations: i, 0 (press twice)

### Cell Execution

- Cells can be executed by clicking on the "Play" icon in the toolbar, via Cell → Run in the menu, or Shift-Enter
- Cells are executed in order; output appears asynchronously
- Markdown cells are immediately rendered
- Code cells send the entire cell to the kernel; a `[ ]` box appears at the left with a `*` (waiting) and when completed shows the execution order number

---

## Rendering Notebooks

### Nbviewer

<https://nbviewer.org/>

Any notebook document available from a public URL or on GitHub can be shared via nbviewer. This service loads the notebook document from the URL and renders it as a static web page. The resulting web page may thus be shared with others without their needing to install Jupyter Notebook.

GitHub automatically renders notebooks as well.

### Export Notebook (NB Convert)

Using nbconvert enables:

- Presentation of information in familiar formats, such as PDF
- Publishing of research using LaTeX and opens the door for embedding notebooks in papers
- Collaboration with others who may not use the notebook in their work
- Sharing contents with many people via the web using HTML

**Supported formats:**
- LaTeX 
- PDF
- HTML
- Slides

<https://nbconvert.readthedocs.io>

#### Slides

There are different ways to create presentations from a notebook:

- Each cell is "labeled" as Slide, Subslide, or Fragment
- Typically based on [reveal.js](https://revealjs.com/)
- **[Rise](https://rise.readthedocs.io/en/latest/)**: An extension able to transform notebooks into presentations inside the web application. The great advantage is that it's possible to execute cells "live"
- **[Voilà](https://voila.readthedocs.io/en/stable/)**: Allows you to convert a Jupyter Notebook into an interactive dashboard that allows you to share your work with others
- **[Quarto](https://quarto.org/docs/tools/jupyter-lab.html)**: Can render Jupyter notebooks represented as plain text (.qmd) or as a normal notebook file (.ipynb). One benefit of using .ipynb is that you can use JupyterLab as your editor

### Jupyter Book

<https://jupyterbook.org/en/stable/intro.html>

Jupyter Book is an open source project for building beautiful, publication-quality books and documents from computational material.

Key features:
- Define Table of Contents and Metadata
- Uses MyST Markdown: MyST makes Markdown more _extensible_ & **powerful** to support an ecosystem of tools for computational narratives, technical documentation, and open scientific communication

---

## Criticism of Notebooks

**"I don't like notebooks"**

<https://docs.google.com/presentation/d/1n2RlMdmv1p25Xy5thJUhkKGvjtV-dkAIsUXP-AL4ffI/edit#slide=id.g362da58057_0_1>

Despite their popularity, notebooks have received criticism regarding:
- Hidden state and execution order issues
- Difficulty with version control
- Testing and reproducibility challenges
- Code quality and software engineering best practices

---

## Key Takeaways for This Course

1. **Context Matters**: Understanding Big Data requires understanding its historical and societal context
2. **Evolution of Data's Role**: From simple information storage to cognitive partnership with AI
3. **Human-Centric Approach**: The future of Big Data isn't just about technology - it's about augmenting human capabilities
4. **Ethical Considerations**: As we gain more power through data, we must also embrace greater responsibility

## Learning Objectives

By the end of this course, you will:
- Understand modern Big Data architectures and tools
- Master literate programming techniques using notebooks (Jupyter, Colab)
- Learn to think at scale using distributed computing (PySpark, BigQuery)
- Develop reproducible data science workflows
- Explore the intersection of AI and Big Data
- Apply best practices for data governance and ethical data use

---

## References

- Castells, M. (1996). *The Information Age: Economy, Society, and Culture*
- World Economic Forum (2016). "The Fourth Industrial Revolution: What it means and how to respond"
- Rada, M. (2015). "INDUSTRY 5.0: From Virtual to Physical"
- Østergaard, E. H. (2018). "Welcome to Industry 5.0"
- European Commission (2021). "Industry 5.0"
- Rometty, G. (2015). IBM Cognitive Era announcement
- Nosta, J. (2023). "The Introduction of Cognitive Age"
