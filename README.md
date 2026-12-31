<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="Krish Teckchandani"></picture>

I like software that has to work across unreliable connections: tunnels, peer-to-peer transfers, phones syncing with no internet.

Final-year CSE at IIT Jodhpur. In summer 2026 I interned at **Google**, working on reliability features and telemetry for the Google Home app.

**[Portfolio](https://krish.codes)** · **[Résumé](https://resume.krish.codes/resume_krish_teckchandani.pdf)** · **[Blog](https://blog.krish.codes)** · **[LinkedIn](https://linkedin.com/in/krish-teckchandani)** · **[Live Demos](https://links.krish.codes)** · **[Email](mailto:krish2005tech@gmail.com)**

---

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-projects-dark.svg"><img src="assets/h-projects-light.svg" alt="Selected projects"></picture>

#### Systems and networking

**[burrow](https://github.com/Krish2005tech/burrow)** · Go\
A self-hosted ngrok: gives a port on your laptop a public HTTPS address.\
*Under the hood:* every request gets its own stream, multiplexed over one outbound WebSocket.

**[Baraabar](https://github.com/Krish2005tech/Baraabar-Offline-Expense-Splitting-over-Bluetooth)** · Kotlin · in progress\
Splits group expenses over Bluetooth, with no server and no internet permission.\
*Under the hood:* each change is a signed event that phones relay to each other, and balances are computed from those events.

**[VoidShare](https://github.com/Krish2005tech/VoidShare)** · React, Node.js, WebRTC · team of 5\
Encrypted file sharing between browsers. I worked on the servers, peer discovery and the key exchange.\
*Under the hood:* WebRTC data channels, a fresh ECDHE key per connection, and a safety code both people can compare.

**[go.krish.codes](https://github.com/Krish2005tech/Url-Shortener)** · Go, SQLite, React\
My personal URL shortener, shipped as one binary.\
*Under the hood:* the React pages are embedded in the Go binary, and clicks are queued and written to SQLite in batches.

#### AI and computer vision

**[TendorWorks](https://github.com/Krish2005tech/TendorWorks)** · Python, FastAPI, LangGraph · team of 2\
Turns a government building brief into concept drawings, quantities and a costed estimate. I worked on the document retrieval, evaluation and draft reports.\
*Under the hood:* language models help read and review, but quantities and prices come from deterministic code, with sources attached.

**[Video to PDF](https://github.com/Krish2005tech/Video-to-pdf)** · Python, OpenCV\
Turns a handheld video of document pages into a clean, multi-page PDF.\
*Under the hood:* frames are scored on sharpness, features, motion and alignment, so only the best ones get straightened, deblurred and cleaned of shadows.

**[RAG for BAI](https://github.com/Krish2005tech/Rag_for_BAI)** · Python, Gradio, NVIDIA NIM · [Try It](https://rag.krish.codes)\
A chatbot that answers questions about academic regulations for IITJ.\
*Under the hood:* it retrieves the four closest passages, answers only from those, and is told to say "I don't know" otherwise.

**[Skribix](https://github.com/Krish2005tech/Skribix)** · Python, scikit-learn, Flask, React · team of 5 · [Try It](https://sketch.krish.codes)\
Recognises hand-drawn sketches. I worked on the drawing tool, the prediction API and the KNN models.\
*Under the hood:* classical image features and a range of models, from KNN and SVM to CNNs, compared on the same problem.

Working on something interesting in systems or networking? [I'd like to hear about it](mailto:krish2005tech@gmail.com).

---

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-stack-dark.svg"><img src="assets/h-stack-light.svg" alt="Tech stack"></picture>

**Languages**

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)

**Backend**

![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)

**App**

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)
![Swift](https://img.shields.io/badge/swift-%23F05138.svg?style=for-the-badge&logo=swift&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/jetpack_compose-%234285F4.svg?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![React Native](https://img.shields.io/badge/react_native-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=for-the-badge&logo=firebase)

**ML and data**

![RAG](https://img.shields.io/badge/rag-%230F766E.svg?style=for-the-badge&logoColor=white)
![AI Agents](https://img.shields.io/badge/ai_agents-%236D28D9.svg?style=for-the-badge&logoColor=white)
![LangChain](https://img.shields.io/badge/langchain-%231C3C3C.svg?style=for-the-badge&logo=langchain&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![NVIDIA NIM](https://img.shields.io/badge/nvidia_nim-%2376B900.svg?style=for-the-badge&logo=nvidia&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![LangGraph](https://img.shields.io/badge/langgraph-%231C3C3C.svg?style=for-the-badge&logo=langgraph&logoColor=white)
![Anaconda](https://img.shields.io/badge/Anaconda-%2344A833.svg?style=for-the-badge&logo=anaconda&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/postgresql-%234169E1.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![ChromaDB](https://img.shields.io/badge/chromadb-%23FF6446.svg?style=for-the-badge&logoColor=white)
![Pinecone](https://img.shields.io/badge/pinecone-%231C17FF.svg?style=for-the-badge&logoColor=white)

**Cloud and DevOps**

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white)

**Web**

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white&style=for-the-badge)
![OpenGL](https://img.shields.io/badge/OpenGL-%23FFFFFF.svg?style=for-the-badge&logo=opengl)

**Blockchain**

![Solidity](https://img.shields.io/badge/Solidity-%23363636.svg?style=for-the-badge&logo=solidity&logoColor=white)
![Web3.js](https://img.shields.io/badge/web3.js-F16822?style=for-the-badge&logo=web3.js&logoColor=white)

**Hardware and networking**

![Arduino](https://img.shields.io/badge/-Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/-Raspberry_Pi-C51A4A?style=for-the-badge&logo=Raspberry-Pi)
![Cisco](https://img.shields.io/badge/cisco-%23049fd9.svg?style=for-the-badge&logo=cisco&logoColor=black)

**Design**

![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white)
![Adobe Photoshop](https://img.shields.io/badge/adobe%20photoshop-%2331A8FF.svg?style=for-the-badge&logo=adobe%20photoshop&logoColor=white)
![Adobe Premiere Pro](https://img.shields.io/badge/Adobe%20Premiere%20Pro-9999FF.svg?style=for-the-badge&logo=Adobe%20Premiere%20Pro&logoColor=white)

---

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-contributions-dark.svg"><img src="assets/h-contributions-light.svg" alt="Contributions"></picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Krish2005tech/Krish2005tech/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Krish2005tech/Krish2005tech/output/github-snake.svg" width="100%" alt="A snake eating my GitHub contribution graph">
</picture>

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-quote-dark.svg"><img src="assets/h-quote-light.svg" alt="Random dev quote"></picture>

![Random dev quote](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)
