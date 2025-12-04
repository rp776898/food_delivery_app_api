# Step-by-step Guide: Food Delivery App (FastAPI)

This guide explains, in simple steps, how the example Food Delivery App backend is structured and how to run and use it. Follow the steps locally to produce a PDF of this guide using the provided script.

## 1) Project Overview

- Tech stack: FastAPI, SQLAlchemy, SQLite (example), Pydantic, WebSocket for real-time updates.
- Main features implemented:
  - JWT authentication (customers, restaurants, delivery, admin)
  - Restaurants, menu items, searching and geo filtering
  - Orders and order lifecycle
  - Background order assignment (simple in-process worker)
  - WebSocket order notifications
  - Image uploads (file system)
  - Mock payment endpoint

## 2) Prerequisites

- Python 3.10+ (3.11 recommended)
- Git
- Optional: pandoc + LaTeX or wkhtmltopdf to convert Markdown to PDF

## 3) Clone and prepare the project

1. Clone the repository:

   git clone https://github.com/rp776898/food_delivery_app_api.git
   cd food_delivery_app_api

2. Create and activate a virtual environment:

   python -m venv .venv
   source .venv/bin/activate   # macOS / Linux
   .\.venv\Scripts\activate  # Windows (PowerShell)

3. Install dependencies:

   pip install -r requirements.txt

4. Inspect configuration:

   - app/core/config.py contains secret and upload directory settings.
   - For production, set SECRET_KEY as an environment variable and use a production-ready DB.

## 4) Initialize the database and run the server

The example uses SQLAlchemy with an initial create_all call. To start the server:

   uvicorn app.main:app --reload

This will create a SQLite file (food_delivery.db) and start the API at http://127.0.0.1:8000.

Open http://127.0.0.1:8000/docs to use the interactive API docs (Swagger UI).

## 5) Basic workflow and API examples

1. Register a user (customer):
   - POST /api/auth/register with JSON {"email":"a@b.com","password":"secret","name":"Alice"}

2. Obtain a token (login):
   - POST /api/auth/token with form data username=email and password
   - The response contains access_token; add it as Bearer in Authorization header for subsequent calls.

3. Create a restaurant (as restaurant user):
   - Register a user with role="restaurant" or have an admin create one.
   - POST /api/restaurants with JSON {"name":"Tasty","lat":...,"lon":...,"description":"..."}

4. Add menu items (restaurant owner):
   - POST /api/restaurants/{id}/menu with JSON {"name":"Burger","price":599}

5. List restaurants and search by location:
   - GET /api/restaurants?lat=<lat>&lon=<lon>&radius_km=5

6. Create an order (customer):
   - POST /api/orders with JSON body: {"restaurant_id":1,"address":"123 Street","items":[{"menu_item_id":1,"quantity":2}]}
   - The app will create the order and enqueue it for assignment.

7. Background assignment and WebSocket notifications:
   - A background worker thread assigns a rider (if any delivery users exist) and uses in-process WebSocket manager to notify clients subscribed to /ws/orders/{order_id}.

8. Payment (mock):
   - POST /api/payments/pay/{order_id} — this sets the order status to accepted (mock behavior).

9. Upload images:
   - POST /api/restaurants/{id}/upload-image as multipart/form-data (file) to save images locally under uploads/.

## 6) WebSocket usage (quick demo)

- Connect a WebSocket client to ws://127.0.0.1:8000/ws/orders/{order_id}
- After the order is assigned or status updates occur, the server will broadcast simple JSON events such as {"event":"rider_assigned","rider_id":2,...}

## 7) Development and extension tips (next steps)

- Replace SQLite + create_all with Alembic migrations for schema changes.
- Use an async DB driver or a connection pool for production.
- For multi-process WebSocket broadcasting, use Redis Pub/Sub or a message broker.
- Integrate a real payment provider and verify webhooks.
- Add tests (pytest) and CI.

## 8) Convert this guide to PDF (two options)

Option A — Using the included script (recommended):

1. Ensure pandoc is installed. On macOS: brew install pandoc; on Ubuntu: sudo apt install pandoc. For nicer PDFs, install a TeX engine (TeX Live) or use wkhtmltopdf.
2. Run the script from the repo root:

   bash scripts/generate_pdf.sh

This will create docs/step_by_step_guide.pdf.

Option B — Manual pandoc command:

   pandoc docs/step_by_step_guide.md -o docs/step_by_step_guide.pdf --from markdown -V geometry:margin=1in

## 9) Troubleshooting

- If uvicorn fails to start, check Python version and installed packages.
- If file uploads fail, check permissions of the uploads/ directory.
- If background assignment doesn't find riders, register users with role "delivery".

## 10) Where to go from here

- I can produce a ready-to-download PDF and commit it to the repository if you want (I can generate it locally and push the binary file).
- I can also add curl/Postman examples, unit tests, or convert the SQLAlchemy layer to async.

---

Thank you — run the included script to produce a PDF, or tell me if you want me to commit the generated PDF into the repo and I will create it and push it for you.
