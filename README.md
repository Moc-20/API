# IPT Connectly Project
**API-Based Middleware for Content Management and User Interaction**

IPT Connectly is a Django and Django REST Framework (DRF) API-based middleware application designed to support user-generated content creation, social interaction (posts, comments, and likes), authentication, and role-based access control. It provides a modular backend foundation suitable for development, testing, and controlled environments.

---

## Documentation, Diagrams & Testing

- **Diagrams:** [View System, CRUD & RBAC Diagrams](PASTE_DIAGRAM_LINK_HERE)
- **API Testing:** [View Postman Collection / Test Suite](PASTE_TESTING_LINK_HERE)

---

## Tech Stack

- **Backend Framework:** Python, Django, Django REST Framework (DRF)
- **Authentication:** Credential-based authentication (hashed passwords), Token/JWT auth, optional Google OAuth
- **Database & Caching:** Relational database (SQLite / PostgreSQL), Redis / Memcached / Django Cache (`DatabaseCache` or locmem)
- **Design Patterns:** Singleton (`Logger`, `ConfigManager`), Factory Pattern (Post creation)
- **API Testing:** Postman / REST Client

---

## Installation & Local Setup

1. **Clone the repository**
   ```bash
   git clone <YOUR_REPO_URL>
   cd <YOUR_PROJECT_FOLDER>
Create and activate a virtual environmentBashpython -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
Install dependenciesBashpip install -r requirements.txt
Configure environment variablesSet required secrets, database settings, OAuth/JWT keys, and cache backend options in your .env or settings.py configuration before running migrations.Apply database migrations and run the serverBashpython manage.py migrate
python manage.py runserver
Architecture & Design PatternsSingleton Pattern (Logger & ConfigManager): Ensures a single shared instance handles application logging and configuration across concurrent requests, preventing conflicting settings and maintaining consistent audit logs.Factory Pattern (Object Creation): Decouples post instantiation from API views by centralizing creation logic and input validation in a dedicated factory, improving modularity and maintainability.RBAC ImplementationRole-Based Access Control (RBAC) is implemented across multiple files in the posts app and Django project to control user permissions and access to resources:permissions.py (posts app)Defines custom Django REST Framework (DRF) permission classes:IsAdminOrReadOnly: Allows only admin users to modify or delete posts/comments while permitting read access for others.IsOwnerOrAdmin: Ensures that only the owner of a post/comment or an admin can edit or delete it.CanViewPost: Controls visibility of posts based on privacy settings (such as public vs. private).views.py (posts app)Contains RBAC logic within API views and viewsets using IsAuthenticated, IsAdminOrReadOnly, IsOwnerOrAdmin, and CanViewPost permissions. Restricts like and unlike endpoints to authenticated users and grants admin users elevated privileges for modifying posts and comments.models.py (posts app)Supports ownership and access boundaries through model relationships, linking Post and Comment records to users via the author field and tracking post likes via a ManyToManyField paired with authenticated access.urls.py (posts app)Connects routes to DRF ViewSets and API views that enforce the configured permission classes.serializers.py (posts app)Controls field serialization and exposure so only permitted fields are returned based on user roles and access levels.Caching Implementation OverviewCaching is structured across configuration, views, serializers, models, and background tasks to reduce redundant database queries and improve response times:Django Settings Configuration (settings.py)Configures the caching backend (such as Redis, Memcached, or DatabaseCache) and cache settings for the project.Serializer-Level Caching (posts/serializers.py)Caches repeated computations and lookups in PostSerializer and CommentSerializer, such as likes_count and liked_by_user.Query Optimization in Models (posts/models.py)Uses caching or optimized queries in model helper methods—such as total_likes() on Post—to avoid repeated database queries.Middleware-Level Caching (settings.py — MIDDLEWARE)Adds FetchFromCacheMiddleware and UpdateCacheMiddleware to optimize eligible request-response cycles.API View Caching (posts/views.py)Applies Django's cache_page decorator on API endpoints serving posts and comments to reduce repeated view execution.Redis Integration for JWT & OAuth (settings.py)Configures token storage/handling under SIMPLE_JWT and OAuth settings using Redis to speed up authentication workflows.Celery Task Caching (If Implemented)Uses Django's caching framework to store results from background tasks (such as notifications or post-processing) for fast retrieval.Database QuerySet Caching (posts/views.py)Uses Django's low-level cache (cache.get and cache.set) when retrieving frequently accessed posts and comments.API Endpoints ReferenceResourceEndpointHTTP MethodRequired PermissionsExpected Status CodesAuth/api/auth/register/POSTPublic (AllowAny)201 Created, 400 Bad RequestAuth/api/auth/login/POSTPublic (AllowAny)200 OK, 400 Bad Request, 401 UnauthorizedAuth/api/auth/google/POSTPublic (AllowAny)200 OK, 400 Bad Request, 401 UnauthorizedAuth/api/auth/token/refresh/POSTValid Refresh Token200 OK, 401 UnauthorizedAuth/api/auth/logout/POSTIsAuthenticated200 OK / 205 Reset Content, 401 UnauthorizedPosts/api/posts/GETCanViewPost200 OK, 401 UnauthorizedPosts/api/posts/POSTIsAuthenticated201 Created, 400 Bad Request, 401 UnauthorizedPosts/api/posts/{id}/GETCanViewPost200 OK, 401 Unauthorized, 403 Forbidden, 404 Not FoundPosts/api/posts/{id}/PUT / PATCHIsAuthenticated, IsOwnerOrAdmin200 OK, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not FoundPosts/api/posts/{id}/DELETEIsAuthenticated, IsOwnerOrAdmin204 No Content, 401 Unauthorized, 403 Forbidden, 404 Not FoundComments/api/posts/{post_id}/comments/GETCanViewPost200 OK, 401 Unauthorized, 404 Not FoundComments/api/posts/{post_id}/comments/POSTIsAuthenticated, CanViewPost201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not FoundComments/api/comments/{id}/GETCanViewPost200 OK, 401 Unauthorized, 403 Forbidden, 404 Not FoundComments/api/comments/{id}/PUT / PATCHIsAuthenticated, IsOwnerOrAdmin200 OK, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not FoundComments/api/comments/{id}/DELETEIsAuthenticated, IsOwnerOrAdmin204 No Content, 401 Unauthorized, 403 Forbidden, 404 Not FoundLikes/api/posts/{id}/like/POSTIsAuthenticated, CanViewPost200 OK / 201 Created, 401 Unauthorized, 403 Forbidden, 404 Not FoundLikes/api/posts/{id}/unlike/DELETE / POSTIsAuthenticated, CanViewPost200 OK / 204 No Content, 401 Unauthorized, 403 Forbidden, 404 Not FoundScope & Known LimitationsBuilt primarily for learning, academic coursework, API testing, and controlled/development environments.Certain production hardening items—such as enforced HTTPS/TLS in local setups, full RBAC coverage across every nested edge case, or extensive audit logging—may be scoped down or left optional depending on the branch or environment configuration.
