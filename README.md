# Hi, I'm Hayden 👋

I'm a student at UCLA just trying to learn more stuff and build somethings.

## Some of the stuff that I have worked on

**Software Engineering Consultant @ Tixr** — I worked on a team designing an automated feedback pipeline that routes Intercom support tickets per day through the Claude API into a structured Supabase and Notion database. The two-stage design classifies most tickets through a deterministic keyword taxonomy and escalates only low-confidence cases to a Claude fallback, keeping token cost down at high volume. It was pretty cool project and the team we worked were super nice so 10 out of 10 stars.

**Director of Technology @ The Bruin Group** - I built the entire Applicant Tracking System (ATS) that TBG uses to recruit new members. Prospective members apply through the system, and their whole candidacy, from application to final decision, is managed there. The platform runs on Cloudflare Workers (serving both the frontend and the backend), Supabase (data storage and auth), and Resend (email). The full stack is React, TypeScript, PostgreSQL (through Supabase), Vite (bundling), and Python (load testing and synthetic resume generation). It's probably the most ambitious project I've taken on, and it took a great deal of effort and careful design. It has supported 30+ reviewers and about 360 applications. There's still more to do, such as moving applicant intake fully onto the website, capping how many resumes each reviewer is assigned, and improving speed.

**Working at Bound** — I am currently working with some of my friends to build a long-distance rideshare iOS app. I am proud to say that we are in the process of forming our LLC! The idea behind it is that a lot of people have planned out trips, but are only carrying themselves and their stuff. This leaves all the extra car seats and space as waste. Bound attempts to utilize this space by allowing riders to essentially book seats on these car rides, allowing the driver to reduce the travel cost by charging the rider for gas and the rider to make the trip and save gas as well. We currently have a [waitlist website](https://www.boundrideshare.com/) up and running, so feel free to join if you are in either Colorado or California! 

**[NFL Analytics Pipeline](https://github.com/hsamala688/NFL_Projects)** | **Stack:** XGBoost, Google ADK, FastAPI, React, DuckDB, dbt

I love football and I love Bo Nix so I started with a simple project attempting to figure out how well he was performing. Since then this project has expanded to two repositories and into a full data engineering and ML project. The pipeline ingests NFL play-by-play data via `nflreadpy`, stores it as Parquet, loads it into DuckDB, runs dbt transformations across three model layers, and orchestrates the whole thing with Prefect on a weekly schedule. On top sits a Streamlit dashboard and an XGBoost model that predicts pass completion probability from pre-snap features, then ranks every QB by how far they beat or trail that predicted baseline. Finally, there is a React App setup using FastAPI as the backend being hosted on both Vercel and Render allowing access to an SQL-agent which was setup using Google ADK. With the upcoming season starting soon I am really excited to see what it does and how it performs. Based on it I will try and release the agent to public use but I am poor and credits are expensive so we shall see.

**[Ionocast](https://github.com/hsamala688/ionocast) -- [Website](https://www.ionocast.com/)** | **Stack:** Python, React, TypeScript, Three.js, PyIRI PyIRI, Cloudflare R2 Storage

I am working with some of my friends on a S2-CNN-based prediction model for the Earth’s TEC (Total Electron Content). I was responsible for the data engineering + the web development part. Here I made plenty of mistakes ranging from setting up a bunch of random scripts and naming poorly so after a day I forgot what the purpose of them were, to failing to use utc as the date standard and rather defaulted to using MST causing our data to be incorrectly shifted by 6 to 7 😉 hours. Also if I were to describe the shear amount of hand holding that was needed to finally make the website deploy on Cloudflare would almost be impossible. We are still working on the paper and some information on the website is incomplete, but feel free to check it out!

These are all the projects that I feel good about sharing. Over this past year I have definitely built some stuff (or at least its one way to put it). Some other stuff that I am working on unfortunately cannot have the source code shared for, but I think I might do something to at least share what they are. Anywho feel free to reach out or connect with using any of the means below. 

- [Personal Website](https://haydensamala.com/)
- [LinkedIn](https://linkedin.com/in/hayden-samala)
- [GitHub](https://github.com/hsamala688)
- [Email](mailto:hsamala998@gmail.com)
