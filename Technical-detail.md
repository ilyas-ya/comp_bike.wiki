********🧠 Wiki – Technical Details********

🏗️ ******Tech Architecture******
📦 ****Backend****
Framework: Django (Python)

Language: Python 3.11+

API: Django REST Framework

Scraping / Parsing: requests, BeautifulSoup, PyMuPDF, pdfplumber, pandas

AI Agent: LLM-powered (OpenAI / Claude / HuggingFace + LangChain) 

***

🗄️ ****Database****

DBMS: PostgreSQL

ORM : Django ORM 

Vizualisation: DBeaver or pgAdmin 

***

🔀 ****Async Workers****

Message queue: Redis

Task runner: Celery (for background jobs like scraping or AI enrichment)

***

🌐 ****Frontend****

Framework: Next.js (React)

Language: TypeScript , TailwindCSS
 
UI librairies : shadcn/ui 

UI Features:

Select bike by frame / brand / year / component type

Dynamic filters & sliders (inspired by PC Part Picker)

Compatibility results (✅ / ❌ / ⚠️ with explanations)

Visualizations of mechanical standards (BB types, axles, seatposts...)

Mobile-first, responsive design !!!

***

🔐 ****Authentication ****(Optional)

User login via JWT token stocked in local storage or cookies 



# Scraping data of the components

# Compatibility test between the components

# Interactive front end