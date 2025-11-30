# API Endpoints for Listings and Bookings

This project provides RESTful API endpoints for managing listings and bookings using Django REST Framework.

## Endpoints
- `/api/listings/` : CRUD for listings
- `/api/bookings/` : CRUD for bookings

## Documentation
Swagger/OpenAPI documentation is available. Install drf-yasg and add it to your project for interactive API docs:

```
pip install drf-yasg
```

Add to your main urls.py:
```python
from drf_yasg.views import get_schema_view
from drf_yasg import openapi
from rest_framework import permissions

schema_view = get_schema_view(
   openapi.Info(
      title="Travel App API",
      default_version='v1',
      description="API documentation for Listings and Bookings",
   ),
   public=True,
   permission_classes=(permissions.AllowAny,),
)

urlpatterns += [
    path('swagger/', schema_view.with_ui('swagger', cache_timeout=0), name='schema-swagger-ui'),
]
```

## Testing
Use Postman or similar tools to test GET, POST, PUT, DELETE on the endpoints.

## Project Structure
- `listings/views.py`: API viewsets
- `listings/urls.py`: API routing

# ...existing content...