# Food Delivery App API

A starter FastAPI backend for a food delivery app including common daily-app features:
- JWT authentication (customers, restaurants, delivery, admin)
- Restaurants, menus, searching, geo-distance filtering
- Orders, order items, real-time updates via WebSocket
- Background order assignment (simple logic)
- Coupons, reviews
- Image uploads (local), pagination, filtering
- Payment gateway mock

Run:

1. pip install -r requirements.txt
2. uvicorn app.main:app --reload
