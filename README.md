#Структура проекта
hotel_flight_api/
├── main.py
├── models.py
├── schemas.py
├── database.py
├── auth.py
├── routes/
│   ├── users.py
│   ├── hotels.py
│   ├── bookings.py
│   └── flights.py
└── utils/
    └── flight_search.py

#Модели базы данных
# models.py
from sqlalchemy import Column, Integer, String, Float, DateTime, Boolean, Enum, ForeignKey
from sqlalchemy.orm import relationship
from database import Base
import enum
from datetime import datetime

class UserRole(str, enum.Enum):
    USER = "user"
    ADMIN = "admin"

class RoomType(str, enum.Enum):
    STANDARD = "standard"
    LARGE = "large"
    PREMIUM = "premium"

class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True)
    username = Column(String, unique=True, index=True)
    password_hash = Column(String)
    role = Column(Enum(UserRole), default=UserRole.USER)
    created_at = Column(DateTime, default=datetime.utcnow)

class Hotel(Base):
    __tablename__ = "hotels"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, index=True)
    city = Column(String, index=True)
    stars = Column(Integer)
    address = Column(String)
    created_by = Column(Integer, ForeignKey("users.id"))
    
    rooms = relationship("Room", back_populates="hotel")

class Room(Base):
    __tablename__ = "rooms"
    
    id = Column(Integer, primary_key=True, index=True)
    hotel_id = Column(Integer, ForeignKey("hotels.id"))
    room_number = Column(String)
    room_type = Column(Enum(RoomType))
    price_per_night = Column(Float)
    capacity = Column(Integer)
    room_count = Column(Integer)
    is_available = Column(Boolean, default=True)
    
    hotel = relationship("Hotel", back_populates="rooms")
    bookings = relationship("Booking", back_populates="room")

class Booking(Base):
    __tablename__ = "bookings"
    
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"))
    room_id = Column(Integer, ForeignKey("rooms.id"))
    check_in = Column(DateTime)
    check_out = Column(DateTime)
    total_price = Column(Float)
    status = Column(String, default="confirmed")
    created_at = Column(DateTime, default=datetime.utcnow)
    
    room = relationship("Room", back_populates="bookings")

class Flight(Base):
    __tablename__ = "flights"
    
    id = Column(Integer, primary_key=True, index=True)
    airline = Column(String)
    departure_city = Column(String, index=True)
    arrival_city = Column(String, index=True)
    departure_time = Column(DateTime)
    arrival_time = Column(DateTime)
    price = Column(Float)
    total_seats = Column(Integer)
    booked_seats = Column(Integer, default=0)
    created_by = Column(Integer, ForeignKey("users.id"))

class FlightBooking(Base):
    __tablename__ = "flight_bookings"
    
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"))
    flight_id = Column(Integer, ForeignKey("flights.id"))
    passenger_count = Column(Integer)
    total_price = Column(Float)
    status = Column(String, default="confirmed")
    created_at = Column(DateTime, default=datetime.utcnow)

#Аутентификация и авторизация
# auth.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import JWTError, jwt
from passlib.context import CryptContext
from datetime import datetime, timedelta
from models import User

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
security = HTTPBearer()

def verify_password(plain_password, hashed_password):
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password):
    return pwd_context.hash(password)

def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials"
    )
    try:
        payload = jwt.decode(credentials.credentials, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: int = payload.get("sub")
        if user_id is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    
    user = await get_user_by_id(user_id)
    if user is None:
        raise credentials_exception
    return user

async def get_current_admin(user: User = Depends(get_current_user)):
    if user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Not enough permissions"
        )
    return user

#API для отелей и бронирований
# routes/hotels.py
from fastapi import APIRouter, Depends, Query
from typing import Optional, List
from models import Hotel, Room, Booking, User, RoomType
from schemas import HotelCreate, HotelResponse, RoomCreate, RoomResponse, BookingCreate
from auth import get_current_user, get_current_admin

router = APIRouter()

# CRUD для отелей (только админ)
@router.post("/hotels/", response_model=HotelResponse)
async def create_hotel(
    hotel: HotelCreate,
    admin: User = Depends(get_current_admin)
):
    db_hotel = Hotel(**hotel.dict(), created_by=admin.id)
    # Сохраняем в БД
    return db_hotel

@router.get("/hotels/", response_model=List[HotelResponse])
async def get_hotels(
    city: Optional[str] = Query(None),
    stars: Optional[int] = Query(None),
    sort_by_stars: bool = Query(False),
    user: User = Depends(get_current_user)
):
    query = Hotel.query
    
    if city:
        query = query.filter(Hotel.city == city)
    if stars:
        query = query.filter(Hotel.stars == stars)
    if sort_by_stars:
        query = query.order_by(Hotel.stars.desc())
    
    return query.all()

# Поиск свободных номеров
@router.get("/rooms/available")
async def find_available_rooms(
    check_in: datetime,
    check_out: datetime,
    city: Optional[str] = None,
    room_type: Optional[RoomType] = None,
    max_price: Optional[float] = None,
    min_capacity: Optional[int] = None,
    user: User = Depends(get_current_user)
):
    # Логика поиска свободных номеров с учетом дат
    query = Room.query.join(Hotel).filter(Room.is_available == True)
    
    # Фильтры
    if city:
        query = query.filter(Hotel.city == city)
    if room_type:
        query = query.filter(Room.room_type == room_type)
    if max_price:
        query = query.filter(Room.price_per_night <= max_price)
    if min_capacity:
        query = query.filter(Room.capacity >= min_capacity)
    
    # Проверка на пересечение дат бронирований
    conflicting_bookings = Booking.query.filter(
        Booking.room_id == Room.id,
        Booking.check_in < check_out,
        Booking.check_out > check_in,
        Booking.status == "confirmed"
    )
    
    available_rooms = query.filter(~Room.id.in_(
        [b.room_id for b in conflicting_bookings]
    )).all()
    
    return available_rooms

#Поиск авиабилетов с пересадками
# utils/flight_search.py
from typing import List, Dict, Tuple
from models import Flight
from datetime import datetime, timedelta
import heapq

class FlightSearch:
    def __init__(self):
        self.graph = {}
    
    def build_graph(self, flights: List[Flight]):
        """Строим граф городов для поиска маршрутов"""
        for flight in flights:
            if flight.departure_city not in self.graph:
                self.graph[flight.departure_city] = []
            self.graph[flight.departure_city].append(
                (flight.arrival_city, flight.price, flight.duration, flight)
            )
    
    def find_routes(self, departure: str, arrival: str, departure_date: datetime, 
                   passenger_count: int, max_layover_hours: int = 24) -> List[Dict]:
        """Поиск маршрутов с учетом пересадок"""
        
        # Прямые рейсы
        direct_flights = self._find_direct_flights(departure, arrival, departure_date, passenger_count)
        
        # Рейсы с пересадками
        connecting_flights = self._find_connecting_flights(
            departure, arrival, departure_date, passenger_count, max_layover_hours
        )
        
        all_routes = direct_flights + connecting_flights
        
        # Помечаем самый быстрый и самый дешевый
        if all_routes:
            cheapest = min(all_routes, key=lambda x: x['total_price'])
            fastest = min(all_routes, key=lambda x: x['total_duration'])
            
            for route in all_routes:
                route['is_cheapest'] = (route['id'] == cheapest['id'])
                route['is_fastest'] = (route['id'] == fastest['id'])
        
        return sorted(all_routes, key=lambda x: (not x['is_cheapest'], not x['is_fastest'], x['total_price']))
    
    def _find_direct_flights(self, departure: str, arrival: str, 
                           departure_date: datetime, passenger_count: int) -> List[Dict]:
        """Поиск прямых рейсов"""
        flights = Flight.query.filter(
            Flight.departure_city == departure,
            Flight.arrival_city == arrival,
            Flight.departure_time >= departure_date,
            Flight.total_seats - Flight.booked_seats >= passenger_count
        ).all()
        
        return [{
            'id': f.id,
            'type': 'direct',
            'flights': [f],
            'total_price': f.price * passenger_count,
            'total_duration': (f.arrival_time - f.departure_time).total_seconds() / 3600
        } for f in flights]
    
    def _find_connecting_flights(self, departure: str, arrival: str, 
                               departure_date: datetime, passenger_count: int,
                               max_layover_hours: int) -> List[Dict]:
        """Поиск рейсов с пересадками используя BFS"""
        # Реализация поиска в ширину с ограничениями по времени пересадки
        routes = []
        visited = set()
        queue = [(departure, [], departure_date, 0)]  # (current_city, path, current_time, total_price)
        
        while queue:
            current_city, path, current_time, total_price = queue.pop(0)
            
            if current_city == arrival and path:
                routes.append({
                    'id': f"route_{len(routes)}",
                    'type': 'connecting',
                    'flights': path,
                    'total_price': total_price * passenger_count,
                    'total_duration': (path[-1].arrival_time - path[0].departure_time).total_seconds() / 3600
                })
                continue
            
            if current_city in visited:
                continue
            visited.add(current_city)
            
            for next_city, price, duration, flight in self.graph.get(current_city, []):
                if (flight.departure_time >= current_time and 
                    flight.total_seats - flight.booked_seats >= passenger_count):
                    
                    layover_time = (flight.departure_time - current_time).total_seconds() / 3600
                    if layover_time <= max_layover_hours:  # Пересадка не более 24 часов
                        new_path = path + [flight]
                        new_time = flight.arrival_time
                        new_price = total_price + price
                        
                        queue.append((next_city, new_path, new_time, new_price))
        
        return routes

# Основное приложение
# main.py
from fastapi import FastAPI
from routes import users, hotels, bookings, flights
from database import engine, Base

# Создаем таблицы
Base.metadata.create_all(bind=engine)

app = FastAPI(title="Hotel & Flight Booking API", version="1.0.0")

# Подключаем роуты
app.include_router(users.router, prefix="/api/v1", tags=["users"])
app.include_router(hotels.router, prefix="/api/v1", tags=["hotels"])
app.include_router(bookings.router, prefix="/api/v1", tags=["bookings"])
app.include_router(flights.router, prefix="/api/v1", tags=["flights"])

@app.get("/")
async def root():
    return {"message": "Hotel & Flight Booking API"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
